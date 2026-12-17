# sandbox 的使用

同一个用户会话保存 `SandboxID` 和 `ThreadID`。首轮创建沙箱、上传并解压 Skill，后续轮次通过 `SandboxID` 连回同一个沙箱，再用 `codex exec resume <ThreadID>` 续聊。沙箱到期后，业务会话 ID 保持原样，用数据库里已保存的案件状态创建新的 Codex 线程。

下面用阿里云 `e2b-go-sdk` 写一个可接到 `ai-service` worker 的示例。`skillTGZ` 是服务端发布的可信压缩包，解压后的目录结构是 `.agents/skills/xxx/SKILL.md`。`configTOML` 由服务端生成，指向 CrossHub 内部 Responses 接口。

```go
package appeal

import (
	"bytes"
	"context"
	"encoding/json"
	"errors"
	"fmt"
	"strings"
	"time"

	e2b "github.com/aliyun-fc/e2b-go-sdk"
)

const workDir = "/tmp/xxx"

// 每个业务会话保存一份。示例要求同一会话的轮次串行执行。
type RuntimeState struct {
	SandboxID string
	ThreadID  string
}

func RunTurn(
	ctx context.Context,
	client *e2b.Client,
	templateID string,
	state *RuntimeState,
	skillTGZ []byte,
	configTOML, taskToken, message, recoveryContext string,
) (string, error) {
	var sb *e2b.Sandbox
	if state.SandboxID != "" {
		connected, err := client.ConnectSandbox(ctx, state.SandboxID, 300)
		if err != nil {
			var notFound *e2b.NotFoundError
			var sandboxNotFound *e2b.SandboxNotFoundError
			if !errors.As(err, &notFound) && !errors.As(err, &sandboxNotFound) {
				return "", fmt.Errorf("connect sandbox: %w", err)
			}
			// 只有确定实例已不存在时才重建。网络错误交给调用方处理。
			*state = RuntimeState{}
		} else {
			sb = connected
		}
	}

	if sb == nil {
		created, err := client.CreateSandbox(ctx,
			e2b.WithTemplate(templateID),
			e2b.WithTimeout(300),
		)
		if err != nil {
			return "", fmt.Errorf("create sandbox: %w", err)
		}
		sb = created

		if err := provision(ctx, sb, skillTGZ, configTOML); err != nil {
			cleanup, cancel := context.WithTimeout(context.Background(), 10*time.Second)
			defer cancel()
			_, _ = sb.Kill(cleanup)
			return "", err
		}
		state.SandboxID = sb.SandboxID()
	}

	// 用户消息通过文件交给 CLI，不拼进 shell 命令。
	prompt := message
	if state.ThreadID == "" {
		prompt = "请使用 $xxx 处理本轮。\n" +
			"已保存的案件上下文：\n" + recoveryContext +
			"\n本轮用户消息：\n" + message
	}
	if _, err := sb.Files.Write(ctx, workDir+"/turn.txt", strings.NewReader(prompt)); err != nil {
		return "", fmt.Errorf("upload turn: %w", err)
	}

	cmd := "rm -f reply.txt && codex exec --json --skip-git-repo-check -o reply.txt"
	if state.ThreadID != "" {
		cmd += " resume " + shellQuote(state.ThreadID)
	}
	cmd += " - < turn.txt"

	result, err := sb.Commands.Run(ctx, cmd,
		e2b.WithCommandCwd(workDir),
		e2b.WithCommandEnvs(map[string]string{
			"CODEX_HOME":           workDir + "/codex-home",
			"CROSSHUB_TASK_TOKEN": taskToken,
		}),
		e2b.WithCommandTimeout(2*time.Minute),
		e2b.WithCommandRequestTimeout(2*time.Minute+15*time.Second),
	)
	if err != nil {
		return "", fmt.Errorf("run codex: %w", err)
	}
	if result.ExitCode != 0 {
		return "", fmt.Errorf("codex exited with code %d", result.ExitCode)
	}

	// 首轮从 JSONL 事件提取线程 ID。续聊沿用已保存的 ID。
	if state.ThreadID == "" {
		for _, line := range strings.Split(result.Stdout, "\n") {
			var event struct {
				Type     string `json:"type"`
				ThreadID string `json:"thread_id"`
			}
			if json.Unmarshal([]byte(line), &event) == nil &&
				event.Type == "thread.started" && event.ThreadID != "" {
				state.ThreadID = event.ThreadID
				break
			}
		}
		if state.ThreadID == "" {
			return "", errors.New("codex did not return a thread ID")
		}
	}
	return sb.Files.Read(ctx, workDir+"/reply.txt")
}

func provision(ctx context.Context, sb *e2b.Sandbox, skillTGZ []byte, configTOML string) error {
	result, err := sb.Commands.Run(ctx, "mkdir -p "+workDir+"/codex-home")
	if err != nil {
		return err
	}
	if result.ExitCode != 0 {
		return fmt.Errorf("create workspace: exit %d", result.ExitCode)
	}
	if _, err := sb.Files.Write(ctx, workDir+"/skill.tgz", bytes.NewReader(skillTGZ)); err != nil {
		return err
	}
	if _, err := sb.Files.Write(ctx, workDir+"/codex-home/config.toml", strings.NewReader(configTOML)); err != nil {
		return err
	}
	result, err = sb.Commands.Run(ctx, "tar -xzf skill.tgz", e2b.WithCommandCwd(workDir))
	if err != nil {
		return err
	}
	if result.ExitCode != 0 {
		return fmt.Errorf("extract skill: exit %d", result.ExitCode)
	}
	return nil
}

func shellQuote(s string) string {
	return "'" + strings.ReplaceAll(s, "'", "'\"'\"'") + "'"
}
```

`configTOML` 最小示例。`base_url` 填你们的内部 Responses 端点前缀，`model` 用内部接口接受的模型标识。每轮只给 CLI 注入这轮有效的任务令牌。

```toml
model = "deepseek-flash"
model_provider = "deepseek"
approval_policy = "never"
sandbox_mode = "read-only"

[model_providers.crosshub]
name = "testagent"
base_url = "https://ai-service.internal.example/v1"
wire_api = "responses"
env_key = "CROSSHUB_TASK_TOKEN"
```

接入 worker 时，同一个 `conversation_id` 每轮都走下面的流程。

1. **首轮通知分析。** 从数据库加载空的 `RuntimeState`，传入卖家的首条消息。保存返回的回复、`SandboxID` 和 `ThreadID`。
2. **第二轮补件。** 从同一个 `conversation_id` 加载状态，传入这轮新消息。真实接入时，在启动 CLI 之前把本轮获准的附件同步到沙箱，并在消息里附上证据 ID 和路径。沙箱仍存活时会沿用上一轮线程和已解压的 Skill。
3. **过期后回聊。** 从数据库用已确认的路线、事实和证据引用构造 `recoveryContext`。示例发现旧实例已不存在后会重建沙箱，重新安装相同版本的 Skill，并把这份上下文带入新线程。

**接到申诉 V2 时**，按 `tenant_id + conversation_id` 加租约，用 `turn_id` 去重，回复和更新后的运行状态一起持久化。发生调用超时且执行结果未知时，先核对原轮次再重试。示例覆盖通知分析和补件的连续对话，获准写作由独立线程承接。已核对 Go SDK 调用签名和本机 Codex CLI 的 `resume` 参数，尚未在阿里云沙箱实跑。

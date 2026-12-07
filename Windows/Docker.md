# 用 Docker Desktop 部署 Windows 11 家庭版

2026 年 12 月 7 日，本机使用 Docker Desktop 的 WSL 2 后端，在 `dockurr/windows` 容器内通过 QEMU/KVM 运行 Windows 11 家庭版 x64。

本机已有虚拟机，继续使用时可从第 3 节开始。现有虚拟机的 noVNC 端口是 `18006`，新建示例使用 `18007`。

## Docker 命令速查

在宿主机 PowerShell 中进入 `compose.yaml` 所在目录再执行。也可以给 `docker compose` 加上 `-f` 和配置文件的绝对路径。

| 命令 | 用途 |
| --- | --- |
| `docker pull <image>` | 下载指定镜像 |
| `docker compose config --quiet` | 校验 Compose 配置 |
| `docker compose up -d` | 创建并在后台启动容器 |
| `docker compose ps` | 查看运行状态和端口映射 |
| `docker compose logs -f --tail 35 windows` | 持续跟踪 Windows 容器日志 |
| `docker cp <本地文件> <容器>:<目标路径>` | 把文件复制到容器 |
| `docker compose exec -T windows <命令>` | 在 Linux 容器内执行命令 |
| `docker compose stop windows` | 停止虚拟机容器 |
| `docker compose start windows` | 启动已创建的容器 |

## 1. 检查宿主机并准备 ISO

在宿主机运行 PowerShell，确认 Docker 服务端是 `linux`，WSL 2 已启用嵌套虚拟化，容器能访问 `/dev/kvm` 和 `/dev/net/tun`。[Dockur 环境要求](https://github.com/dockur/windows)

```powershell
docker version --format '{{.Server.Os}} {{.Server.Version}}'
docker compose version
wsl --list --verbose

$vmImage = 'docker.io/dockurr/windows@sha256:16fd7c39a3e48bb946d29c59dc6015942e5b900a1fa5d7e5552053bfc48ee2ea'
docker pull $vmImage
docker run --rm --device /dev/kvm --device /dev/net/tun --entrypoint sh $vmImage -ec 'test -c /dev/kvm && test -c /dev/net/tun && ls -l /dev/kvm /dev/net/tun'

$vmDir = 'D:\work\windows-home-lab'
New-Item -ItemType Directory -Path $vmDir -Force | Out-Null
Set-Location -LiteralPath $vmDir
```

从微软下载包含 Home 的 **Windows 11 x64 多版本 ISO**，保存为 `D:\work\windows-home-lab\windows11-x64.iso`。ISO 占用部署目录所在盘的空间，虚拟磁盘占用 Docker Desktop 数据盘的空间，并随写入增长。[Microsoft Windows 11 下载](https://www.microsoft.com/software-download/windows11)

## 2. 创建并启动 Windows 虚拟机

把下方配置保存为 `D:\work\windows-home-lab\compose.yaml`。它使用本次部署的 Dockur v6.06 镜像，分配 4 vCPU 和 4 GB 内存，创建 64 GB 的按需增长虚拟磁盘。新建示例使用单独的 Compose 项目和本机端口 `18007`。

```yaml
name: windows11-home
services:
  windows:
    image: docker.io/dockurr/windows@sha256:16fd7c39a3e48bb946d29c59dc6015942e5b900a1fa5d7e5552053bfc48ee2ea
    platform: linux/amd64
    environment:
      VERSION: "11"
      EDITION: "Home"
      CPU_CORES: "4"
      RAM_SIZE: "4G"
      DISK_SIZE: "64G"
      DISK_FMT: "qcow2"
      ALLOCATE: "N"
      USERNAME: "WinLab"
      PASSWORD: ${WINDOWS_VM_PASSWORD:?Set WINDOWS_VM_PASSWORD in .env}
    devices:
      - /dev/kvm:/dev/kvm
      - /dev/net/tun:/dev/net/tun
    cap_add:
      - NET_ADMIN
    ports:
      - "127.0.0.1:18007:8006"
    volumes:
      - windows_disk:/storage
      - type: bind
        source: ./windows11-x64.iso
        target: /custom.iso
        read_only: true
        bind:
          create_host_path: false
    stop_grace_period: 2m
volumes:
  windows_disk:
```

用自定义 ISO 触发版本检测。此前走 `VERSION: "11"` 的自动下载路径时，本机使用了 Pro 应答模板。现有虚拟机复用了下载好的 ISO，将它放在卷内的 `/storage/custom.iso`，日志确认 `Detected: Windows 11 Home`。上面的 `/custom.iso` 走相同的版本检测流程。[Dockur 自定义 ISO 用法](https://github.com/dockur/windows#how-do-i-install-a-custom-image)

在部署目录运行以下 PowerShell 命令。`.env` 保存虚拟机本地账户密码。

```powershell
Set-Location -LiteralPath 'D:\work\windows-home-lab'
if (-not (Test-Path -LiteralPath '.\windows11-x64.iso' -PathType Leaf)) {
    throw '请先把 ISO 放到部署目录。'
}
if (-not (Test-Path -LiteralPath '.\.env' -PathType Leaf)) {
    $vmPassword = [Guid]::NewGuid().ToString('N') + 'Ab7!'
    "WINDOWS_VM_PASSWORD=$vmPassword" | Set-Content -LiteralPath '.\.env' -Encoding ascii
    Remove-Variable vmPassword
}

docker compose config --quiet
if ($LASTEXITCODE -ne 0) { throw 'Compose 配置验证失败。' }
docker compose up -d
if ($LASTEXITCODE -ne 0) { throw '虚拟机启动失败。' }
docker compose ps
docker compose logs -f --tail 35 windows
```

1. 确认日志出现 `Detected: Windows 11 Home`。按 `Ctrl+C` 退出日志跟踪，虚拟机继续运行。
2. 打开 [新建虚拟机的 noVNC 控制台](http://127.0.0.1:18007/)。看到 **Product key** 时，可以点 **I don’t have a product key** 继续安装。如果出现版本列表，选 **Windows 11 Home**。
3. 等 Windows 安装并重启到桌面。进入虚拟机后，可在 PowerShell 运行下列命令核对版本。标准家庭版的 `EditionID` 为 `Core`。

```powershell
Get-ItemProperty 'HKLM:\SOFTWARE\Microsoft\Windows NT\CurrentVersion' |
    Select-Object EditionID, DisplayVersion, CurrentBuildNumber, UBR
```

## 3. 用 Docker 把安装包传给虚拟机

以下用 `example-setup.exe` 代表需要安装的程序。把 `$installer` 改成安装包在宿主机上的实际绝对路径，然后在 `compose.yaml` 所在目录运行。

```powershell
$installer = 'D:\installers\example-setup.exe'
if (-not (Test-Path -LiteralPath $installer -PathType Leaf)) {
    throw "找不到安装包 $installer"
}

$container = docker compose ps --status running -q windows
if ($LASTEXITCODE -ne 0 -or -not $container) { throw 'Windows 容器未运行。' }

$shareFile = '/tmp/smb/example-setup.exe'
docker cp $installer "${container}:$shareFile"
if ($LASTEXITCODE -ne 0) { throw '拷贝到共享目录失败。' }
docker compose exec -T windows ls -lh $shareFile
```

`docker cp` 将文件传到 Dockur 容器的共享目录 `/tmp/smb`。在 Windows 虚拟机的资源管理器中打开桌面上的 **Shared**，或在地址栏输入 `\\host.lan\Data`，即可看到 `example-setup.exe`。[Docker cp 文档](https://docs.docker.com/reference/cli/docker/container/cp/)

如需核对文件，比较下面两条命令输出的 SHA-256。`Get-FileHash` 读取宿主机文件，`docker compose exec` 在容器内执行 `sha256sum`。

```powershell
Get-FileHash -LiteralPath $installer -Algorithm SHA256
docker compose exec -T windows sha256sum $shareFile
```

## 4. 在 Windows 虚拟机内安装 example

在虚拟机里的 PowerShell 运行。命令将文件从共享目录复制到虚拟机的下载文件夹，再打开安装向导。

```powershell
$downloads = Join-Path $env:USERPROFILE 'Downloads'
New-Item -ItemType Directory -Path $downloads -Force | Out-Null
$localInstaller = Join-Path $downloads 'example-setup.exe'
Copy-Item -LiteralPath '\\host.lan\Data\example-setup.exe' -Destination $localInstaller -ErrorAction Stop
Start-Process -FilePath $localInstaller
```

如果实际使用的是 NSIS 安装包，可以将最后一行换成 `Start-Process -FilePath $localInstaller -ArgumentList '/S' -Wait` 进行静默安装。其他安装包的参数以各自文档为准。[NSIS 安装器命令行](https://nsis.sourceforge.io/Docs/Chapter3.html#installerusage)

## 5. 停止和恢复虚拟机

在宿主机的 Compose 配置目录运行对应命令。`stop` 会保留 Docker 数据卷及其虚拟磁盘。

```powershell
docker compose stop windows
docker compose start windows
docker compose ps
```

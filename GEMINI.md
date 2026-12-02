# PXE 项目上下文

更新日期：2026-12-02。

## 项目定位与证据边界

- 仓库：https://github.com/ncvtxb-gif/PXE.git
- 本仓库用于记录现有 PXE 虚拟机从 VMware ESXi 向 KVM 的迁移；首次拉取时远程为空，没有应用源码、部署脚本或依赖清单。
- 下述虚拟机信息来自本会话此前通过 ESXi SSH 执行的只读检查，属于历史检查结果；本次整理未重新连接生产宿主机，不代表当前运行状态。
- Windows 来宾内部的 PXE 软件、DHCP/TFTP/WDS 等组件、IP、镜像目录和外部存储依赖均未检查，不能据此认定整套服务只依赖该虚拟磁盘。

## 已知架构

- 源宿主机：ESXi 7.0.3，地址 192.168.1.242。
- 虚拟机：PXE，VM ID 87；检查时处于开机状态。
- 配置标记的来宾类型为 Windows Server；挂载的安装 ISO 为 Windows Server 2019，但尚未在来宾内核验实际版本。
- 资源：4 vCPU、8 GiB 内存，UEFI，Secure Boot 已启用。
- 磁盘：单块 500 GiB，LSI Logic SAS 控制器；检查时无快照。
- 网卡：e1000e，端口组 VM Network；MAC 地址为 00:50:56:9b:68:0b。
- 虚拟机目录：`/vmfs/volumes/sanxingSSD1/PXE/`。
- 数据存储 UUID 路径：`/vmfs/volumes/692f02db-a0beb276-ae90-3ce1a1872364/PXE/`。
- `PXE.vmx` 引用 `PXE.vmdk`；后者引用 `PXE-flat.vmdk`，未发现磁盘父链。
- 光驱引用目录外的 Windows 安装 ISO；迁移时需核对并断开或重新指定。

## 进度

已完成：定位源虚拟机、读取配置与磁盘描述、检查快照、明确目标为 KVM，以及建立本仓库文档。

尚未执行：源机停机、文件复制、磁盘转换、VirtIO 驱动适配、目标虚拟机创建、网络切换、生产功能验收。目标 KVM 的管理平台、地址、存储和网络尚未提供。

## 迁移步骤与注意事项

1. 先核对来宾中的服务、镜像存放位置、共享盘、固定 IP、网络绑定、加密状态及恢复材料，确认目标环境和停机窗口。
2. 在 Windows 中正常关机，再确认 ESXi 显示 Powered off；手动文件复制不可使用正在写入的源磁盘。
3. 将同一目录下的 `PXE.vmdk` 和 `PXE-flat.vmdk` 一起复制到目标暂存目录。另存 `PXE.vmx`、`PXE.nvram` 作为配置及回退备份。复制前重新核对快照和磁盘引用，不能将历史的无快照结果当作当前保证。
4. 按目标平台选择 virt-v2v 系统适配，或使用 qemu-img 转换；单纯转换格式不安装 Windows VirtIO 驱动。命令示例（在离线副本上执行）：

   ```bash
   qemu-img info PXE.vmdk
   qemu-img convert -p -f vmdk -O qcow2 PXE.vmdk PXE.qcow2
   qemu-img compare -f vmdk -F qcow2 PXE.vmdk PXE.qcow2
   ```

   输入是描述文件 `PXE.vmdk`，其引用的 flat 文件必须同时存在。预留源文件和目标镜像所需空间，qcow2 实际大小不能提前保证。
5. 目标使用 UEFI/OVMF，明确 Secure Boot 和密钥配置；VMware 的 nvram 不能当作 KVM 固件配置直接使用。按 Windows 驱动情况选择磁盘和网卡型号，未经适配不可直接假定 VirtIO 能启动。
6. 先隔离网络验证系统启动，再在旧机关闭的条件下连接业务网络。核对桥接、VLAN、IP、Windows 防火墙及 PXE 服务网卡绑定，避免源目标同时提供冲突服务。
7. 验收必须包含真实客户端网络启动、引导文件下载、镜像读取与实际部署验证；仅虚拟机启动成功不算迁移完成。保留源文件用于回退。

此文档不授权生产停机、切换、删除源文件或重新部署。执行前按用户当次授权范围推进。

参考：[QEMU qemu-img](https://www.qemu.org/docs/master/tools/qemu-img.html)、[virt-v2v](https://libguestfs.org/virt-v2v.1.html)。

## 环境变量、MCP 与 Skills：迁移到 Mac

### 项目自身

- 当前仓库没有 `.env`、应用源码、依赖清单，也没有发现必须设置的项目环境变量。
- 这只反映本仓库现状，不代表 Windows PXE 来宾内部没有服务配置或外部依赖。
- 原 Windows 工作目录 `D:\codex\vmware迁移` 中的 `SSH.txt` 含宿主机登录凭据，不纳入仓库。迁移时使用密码管理器或单独配置 SSH 认证，不把凭据写入此文档、命令参数或提交。
- 本次检查工具使用了本地 Python 和 paramiko；它们是检查工具，不是已确认的 PXE 服务依赖。
- 磁盘转换需要目标 Linux/KVM 环境上的 QEMU 工具；不要求在 Mac 上执行转换。

### 本机全局工具配置（可选，非已确认的项目依赖）

| Windows 入口 | 用途 / Mac 迁移处理 |
| --- | --- |
| `C:\Users\Jun\.codex\config.toml` | 已发现 MCP 条目 openaiDeveloperDocs、node_repl；仅按需要迁移配置，检查路径和认证，勿整份提交 |
| `C:\Users\Jun\.codex\AGENTS.md` | 全局工作规则；按目标工具支持情况放入 Mac 用户目录对应配置位置 |
| `C:\Users\Jun\.codex\skills\` | 自定义技能目录；按需迁移并检查 Windows 路径及依赖 |
| `C:\Users\Jun\.agents\skills\` | 其他技能目录，包含 lark、团队及审计技能；本项目尚无必需技能 |

本次未发现 `C:\Users\Jun\.gemini\settings.json` 或全局 `GEMINI.md`；不能据此推断其他位置没有 Gemini 配置。

`node_repl` 配置引用的环境变量名：`BROWSER_USE_ACCESS_EXECUTOR_ID`、`BROWSER_USE_ACCESS_PIPE_PATH`、`BROWSER_USE_ACCESS_VERIFYING_IDENTITY`、`CODEX_WINDOWS_REGISTERED_CORE`。配置还包含 Windows 原生管道、CLI 和模块路径；它们属于本机运行时集成信息，不是可直接复制到 Mac 的项目 `.env`。应在目标 Mac 的工具安装及配置流程中重建适用项，不复制旧管道地址或 Windows 注册信息。

Mac 最小交接内容：克隆本仓库、取得目标 KVM 入口、单独配置源/目标 SSH 认证、准备离线磁盘副本、确认网络和停机窗口。凭据、虚拟磁盘和本机运行时配置不进入 Git。

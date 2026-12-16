# pi-presets

把本仓库中的 Pi preset 目录注册为简短名称，通过 `pi -ps` 一次加载一个或多个 preset。本工具只管理 shell function，不修改 Pi 的全局 package 配置。

## 环境要求

- 已安装 Pi 和 Node.js 22.19 或更新版本，并可运行 npm。
- Linux/macOS：使用 fish 3.1+、bash 或 zsh；Windows：使用 PowerShell 7 或 Windows PowerShell 5.1。
- 安装 `coding` preset 时需要 Git 和 GitHub HTTPS 访问，因为它包含 git 依赖。

## 安装

```sh
git clone https://github.com/yandy/pi-presets.git /path/to/somewhere
cd /path/to/somewhere
npm install
npm run setup
exec "$SHELL"
```

`npm install` 会依次安装各 preset 自己的依赖。`npm run setup` 根据 `$SHELL` 选择 shell，也可以显式指定：

```sh
npm run setup -- --shell fish # 或 bash、zsh
```

重复执行 `setup` 不会重复写入配置。安装结束后，按终端提示重新加载 shell 即可。

### Windows（PowerShell）

在 PowerShell 中执行同样的克隆、进入目录、`npm install` 和 `npm run setup` 命令。

`setup` 默认安装 PowerShell 集成，依次检测 `pwsh.exe` 和 `powershell.exe`，读取找到的每个宿主的 `$PROFILE` 并写入配置。也可以显式指定：

```powershell
npm run setup -- --shell powershell
```

`--shell powershell` 只在 Windows 上有效；在其他平台使用会以用法错误退出（退出码 2）。找不到受支持宿主，或无法读取已发现宿主的 `$PROFILE` 时，安装会在写入前中止，不会只配置一部分。安装完成后重启 PowerShell，或执行：

```powershell
. $PROFILE
```

## 使用

在任意工作目录中传入一个或多个 preset：

```sh
pi -ps coding
pi -ps coding,office
pi -ps coding,office,design

# 非交互模式，其余 Pi 参数照常传递
pi -ps coding -p "List all .ts files in src/"
```

每个 preset 都会展开为一次 `-e` 加载。例如：

```sh
pi -ps coding,office
```

等价于：

```sh
pi -e /path/to/somewhere/coding -e /path/to/somewhere/office
```

也支持 `--preset coding`、`--preset=coding,office` 和重复使用 `--preset`。除 preset 参数外，其他参数、stdin/stdout、当前工作目录和 Pi 退出码均保持不变；未知 preset 会在启动 Pi 前报错并列出可用名称。

当前 `coding` 提供编程相关的 skills 和扩展；`office`、`design` 是占位 preset。独立脚本或未加载 shell function 的环境仍可直接使用完整的 `pi -e /path/to/preset` 形式。

### 可选：设置常用简写

`setup` 结束时会给出当前 shell 的示例。也可以手动添加：

```fish
# fish：abbr（输入时展开，可用 abbr -e picode 删除）
abbr --add picode 'pi -ps coding'
abbr --add piwork 'pi -ps office,design'
```

```sh
# bash / zsh：alias
alias picode='pi -ps coding'
alias piwork='pi -ps office,design'
```

```powershell
# PowerShell：function
function picode { pi -ps coding @args }
function piwork { pi -ps office,design @args }
```

### 只在当前 shell 生效

不想修改 shell 配置时，可以只在当前会话加载 function。关闭 shell 后即失效，不会写入磁盘。

```sh
# bash / zsh
eval "$(npm run --silent setup -- --dry-run)"
```

```fish
# fish
eval (npm run --silent setup -- --dry-run | string collect)
```

```powershell
# PowerShell
[Console]::OutputEncoding = [Text.Encoding]::UTF8
$OutputEncoding = [Text.Encoding]::UTF8
Invoke-Expression (& npm.cmd run --silent setup -- --dry-run --shell powershell | Out-String)
```

`--silent` 不能省略；fish 还需要 `string collect`，PowerShell 则需要两行编码设置和 `Out-String`。`--dry-run` 的提示走 stderr，标准输出只有 function 定义。

## 移动仓库目录

shell function 记录的是仓库的绝对路径。移动仓库后，在新位置重新执行一次 `setup`：

```sh
cd /new/path/to/pi-presets
npm run setup
exec "$SHELL"
```

## 卸载

```sh
npm run teardown                    # 清理全部注册
npm run teardown -- --shell bash    # 只清理 bash
npm run teardown -- --dry-run       # 只打印将删除的内容
```

卸载只移除 `setup` 写入的标记块和不再使用的共享 function 文件，不改动标记块之外的配置。重复执行是幂等操作；如果受管标记块被手工改坏，命令会中止，而不是继续修改 profile。

Windows 上会剥离 PowerShell 7 和 Windows PowerShell 5.1 profile 中的受管块。除宿主报告的 `$PROFILE` 外，卸载还会扫描 `%USERPROFILE%\Documents\…` 和 `%OneDrive%\Documents\…` 下的默认位置；某个宿主无法报告路径时不会阻断其他清理。`--shell powershell` 同样只在 Windows 上有效。

## 已知限制

### Windows 参数传递

- **`%VAR%` 和 `!` 可能被 cmd 改写。** npm 安装的 `pi` 是 `pi.cmd`，Node 需要经 `cmd.exe` 启动；cmd 会展开 `%VAR%`，启用延迟展开时还会吞掉 `!`。这两个字符没有通用且可靠的转义方式。
- **包含双引号的参数会被拒绝。** Windows 的 cmd 解析和参数拼接无法安全保留这类参数；直接拒绝是为了避免命令注入。直接启动 `pi.exe` 不受此限制。

### PowerShell profile 与参数

- **UTF-16 profile 不受支持。** 卸载和安装遇到 UTF-16 编码的 `$PROFILE` 会报错，并且不修改文件；请先另存为 UTF-8。
- **非 UTF-8 的无 BOM profile 可能被写坏。** 新建 profile 使用 UTF-8 BOM，已有 BOM 会保留；没有 BOM 的文件按 UTF-8 处理。如果文件实际是含非 ASCII 内容的 ANSI 编码，请先转换为 UTF-8。
- **可能留下 3 字节 BOM。** 仓库路径含非 ASCII 字符且原 profile 没有 BOM 时，`setup` 会写入 UTF-8 BOM，避免 Windows PowerShell 5.1 按 ANSI 解码。之后执行 `teardown` 只会移除受管块，不会移除这个 BOM。
- **Windows PowerShell 5.1 与 PowerShell 7 的参数规则不同。** 5.1 使用 `Legacy` 规则，PowerShell 7.3+ 默认使用 `Standard`；含内嵌引号或以 `\` 结尾的参数可能表现不同。包装 function 不会修改这项宿主设置。
- **`Set-Alias pi` 会遮蔽包装 function。** 如果 `pi -ps` 没有展开，先执行 `Remove-Item Alias:pi` 检查是否存在同名别名。
- **自定义 profile 位置可能扫描不到。** 安装只写宿主报告的 `$PROFILE`，不会额外写 `profile.ps1`（AllHosts）；卸载还会扫描上述默认位置，无法发现用户自行配置到其他位置的 profile。

### 其他

- `setup` 只支持上面列出的 shell；使用其他 shell 时，仍可通过完整的 `pi -e` 路径加载 preset。
- 各 preset 的具体内容见 [`coding/README.md`](coding/README.md)，依赖和清单变更见 [`coding/CHANGELOG.md`](coding/CHANGELOG.md)。

维护、测试和依赖升级说明见 [`docs/development.md`](docs/development.md)。

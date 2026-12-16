# 维护与开发

本文面向修改启动器、shell 集成、测试或 preset 清单的维护者。使用者的安装和日常说明见根目录 [README.md](../README.md)。

## 环境要求

- Node.js 22.19 或更新版本
- npm
- Git（安装 `coding` 的 git 依赖时需要）

项目直接运行可擦除的 TypeScript，不需要构建步骤。相对导入使用显式 `.ts` 后缀；类型检查由根目录的 TypeScript 开发依赖提供。

## 代码结构

| 路径 | 职责 |
| --- | --- |
| `src/presets.ts` | 发现 preset，展开 `-ps` / `--preset` 参数 |
| `src/cli.ts` | 启动 Pi、传递参数和进程信号 |
| `src/install-presets.ts` | 根目录安装后，为各 preset 安装自己的依赖 |
| `src/setup.ts`、`src/teardown.ts` | 安装和卸载入口、参数解析 |
| `src/shell-integration.ts` | bash、zsh、fish 的受管配置块和 function |
| `src/powershell-*.ts` | PowerShell 宿主发现、profile 读写和编码处理 |
| `src/windows-command.ts`、`src/platform.ts` | Windows 命令行与平台差异处理 |
| `test/` | Node.js 测试运行器下的单元测试和 Windows 真机 smoke 测试 |

各 preset 是仓库下的独立目录，通过 `pi -e /path/to/preset` 加载。当前 `coding` 有运行时依赖；`office`、`design` 是空占位包。各包目前均为 private，没有 npm 发布流程。

## 安装脚本的行为

根目录 `package.json` 的 `postinstall` 会执行 `node src/install-presets.ts`。脚本按目录名排序扫描一级子目录，跳过没有 `package.json` 或没有依赖的 preset，并在每个 preset 目录中执行：

- 存在 `package-lock.json`：`npm ci`
- 不存在 `package-lock.json`：`npm install`

因此，**修改 preset 的 `package.json` 后，必须同步更新它自己的 `package-lock.json`**。只改版本范围就回到根目录执行 `npm install`，会在 postinstall 的 `npm ci` 阶段报 lockfile 不同步。

## 常用验证

```sh
# 按根目录 lockfile 做干净安装，同时验证 postinstall
npm ci

npm run typecheck
npm test
```

日常修改后也可以在根目录执行 `npm install`，它会再次运行各 preset 的安装流程。

测试使用 `node --test test/*.test.ts`。非 Windows 环境会跳过 `test/windows-smoke.test.ts` 中依赖真实 PowerShell 宿主的用例；需要覆盖平台分支时，测试可通过 `PI_PRESETS_PLATFORM=win32` 模拟 Windows。真实 smoke 测试只在 Windows 上运行，会备份并恢复本机 PowerShell profile，不应把它当作无副作用的普通单元测试。

## 更新 preset 依赖

以 `coding/superpowers` 为例：

1. 修改 `coding/package.json` 中的依赖版本或 tag。
2. 在 `coding/` 内更新 `package-lock.json`：

   ```sh
   cd coding
   npm install
   ```

3. 用锁定安装验证：

   ```sh
   npm ci
   ```

4. 回到仓库根目录，验证完整安装：

   ```sh
   cd ..
   npm install
   # 模拟 CI 的干净安装：
   npm ci
   ```

5. 按 `coding/CHANGELOG.md` 的既有约定记录第三方依赖升降级或清单路径变化。若同时修改 preset 自身版本，确认 lockfile 中根包的 `version` 也已同步。

提交前检查 `package.json` 与 `package-lock.json` 的变更是否成对出现，并确认 git 依赖的 `resolved` 仍使用 `git+https://`，避免安装时要求使用者提供 GitHub SSH key。

### `allow-git=root` 与 `EALLOWGIT`

`coding/.npmrc` 使用 `allow-git=root`，只允许该包直接声明的 git 依赖。npm 12 默认的 `allow-git=none` 会直接拒绝 git 依赖。

在 npm 12.2.3 等版本中，已有 lockfile 且修改根 git 依赖的 tag/branch 时，即使依赖直接声明在 `package.json` 中，也可能误报：

```text
npm error code EALLOWGIT
npm error Fetching non-root packages of type "git" have been disabled
```

这是 npm 的已知问题：[npm/cli#10373](https://github.com/npm/cli/issues/10373)。官方临时处理方式是只在本次更新时放宽一次 git 来源策略：

```sh
cd coding
npm install --allow-git=all
npm ci
```

lockfile 更新后，`npm ci` 和后续安装可继续使用 `.npmrc` 中的 `allow-git=root`。不要把项目配置永久改成 `all`；临时执行前，应确认没有即将引入的未知 git 传递依赖。

## CI

`.github/workflows/ci.yml` 先判断变更是否涉及 `src/`、`test/`、工作流、根清单或 preset 清单。涉及代码或清单时，在 Ubuntu 和 Windows 上使用 Node.js 22.19 执行 `npm ci`、`npm run typecheck` 和 `npm test`；仅修改 preset 内容或文档时跳过测试矩阵，但保留状态检查。

## 设计资料

历史设计、行为契约和实施计划位于：

- [`docs/superpowers/specs/`](superpowers/specs/)
- [`docs/superpowers/plans/`](superpowers/plans/)

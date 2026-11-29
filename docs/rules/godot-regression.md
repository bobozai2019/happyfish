# Windows 无界面回归

在 PowerShell 中进入干净工作树的项目根目录（包含 `project.godot`）。下载并解压 GitHub CI 使用的 [Godot 4.7.1 Windows 64 位官方发布包](https://github.com/godotengine/godot-builds/releases/download/4.7.1-stable/Godot_v4.7.1-stable_win64.exe.zip)，将 `$godot` 改为解压后的 console 可执行文件的绝对路径。

## 导入、启动与回归

按顺序执行以下脚本。它先确认 Godot 版本，再依次导入资源、启动项目一帧和运行 `tests/run_all.gd`。导入会为新工作树生成 `.godot/` 缓存。

```powershell
$godot = 'C:\path\to\Godot_v4.7.1-stable_win64_console.exe'
$version = & $godot --version
if ($LASTEXITCODE -ne 0 -or $version -notmatch '^4\.7\.1\.stable\.') {
    throw "需要 Godot 4.7.1 stable，当前版本为 $version"
}

$logDir = Join-Path $PWD 'tmp/godot-headless'
New-Item -ItemType Directory -Path $logDir -Force | Out-Null

function Invoke-GodotCheck {
    param([string] $CheckName, [string[]] $GodotArguments)

    $log = Join-Path $logDir "godot-$CheckName.log"
    & $godot --headless --path . --log-file $log @GodotArguments
    if ($LASTEXITCODE -ne 0) {
        throw "$CheckName 退出码为 $LASTEXITCODE，请查看 $log"
    }
    if (Select-String -LiteralPath $log -Pattern '^(SCRIPT ERROR|ERROR):' -Quiet -ErrorAction Stop) {
        throw "$CheckName 日志中有错误，请查看 $log"
    }
}

Invoke-GodotCheck -CheckName import -GodotArguments @('--editor', '--import')
Invoke-GodotCheck -CheckName startup -GodotArguments @('--quit-after', '1')
Invoke-GodotCheck -CheckName regression -GodotArguments @('--script', 'res://tests/run_all.gd')

$regressionLog = Join-Path $logDir 'godot-regression.log'
if (-not (Select-String -LiteralPath $regressionLog -Pattern '^PASS:' -Quiet -ErrorAction Stop)) {
    throw "回归日志缺少 PASS:，请查看 $regressionLog"
}
```

## 通过判定与日志

- 三项检查均须返回 `0`，各自的日志中均须没有以 `ERROR:` 或 `SCRIPT ERROR:` 开头的行。Godot 记录错误后仍可能返回 `0`。
- 回归日志还须出现以 `PASS:` 开头的行。
- 本地失败时先打开 `tmp/godot-headless/` 下对应的 `godot-import.log`、`godot-startup.log` 或 `godot-regression.log`。根目录 `.gitignore` 会忽略此目录，日志可留在本地排查。
- 导入也可能更新已跟踪的 `logs/editor.log`。提交前用 `git status --short` 和 `git diff -- logs/editor.log` 核对改动。若该文件在验收前干净，并且只有本次导入产生的未暂存变更，可用 `git restore --worktree -- logs/editor.log` 恢复。
- GitHub 上打开 PR 的 **Checks**，进入 **Godot headless checks**，展开 **Import, start and test the project** 查看失败阶段的输出。CI 命令见 [Godot CI 工作流](../../.github/workflows/godot-ci.yml)。

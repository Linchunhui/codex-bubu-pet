# Codex Bubu Pet / Codex 卜卜桌面宠物

卜卜是一只橙色毛绒胡萝卜 Codex 桌面宠物。这个仓库包含可直接迁移的 v2 宠物运行包、预览与 QA 报告，以及生成/升级 Codex v2 宠物所用的 `hatch-pet-v2` skill。

![卜卜 11 行动画预览](previews/contact-sheet.png)

## 规格

- `spriteVersionNumber: 2`
- 无损 RGBA WebP：`1536 × 2288`
- 单格：`192 × 208`
- 8 列 × 11 行
- 原有 9 行动画保留在 rows 0–8
- rows 9–10：从 000° 开始、每 22.5° 顺时针排列的 16 个观察方向
- v2 中性观察锚点：row 0 / column 6

机器验证结果在 [`qa/validation-v2.json`](qa/validation-v2.json)，当前结果为无错误、无警告。方向连贯性指标保存在 [`qa/look-continuity.json`](qa/look-continuity.json)，便于之后继续微调。

## 安装卜卜

运行时只需要 `pet/` 内的两个文件，并且它们必须保持同级：

```text
pet/
  pet.json
  spritesheet.webp
```

### macOS / Linux

```bash
mkdir -p "${CODEX_HOME:-$HOME/.codex}/pets/bubu"
cp pet/pet.json pet/spritesheet.webp "${CODEX_HOME:-$HOME/.codex}/pets/bubu/"
```

### Windows PowerShell

```powershell
$dest = "$env:USERPROFILE\.codex\pets\bubu"
New-Item -ItemType Directory -Force -Path $dest | Out-Null
Copy-Item pet\pet.json, pet\spritesheet.webp -Destination $dest
```

复制后重启或刷新 Codex Pets；如果没有自动出现，请选择 `custom:bubu`。

## 预览

- [16 个观察方向 GIF](previews/look-directions.gif)
- [完整 11 行 contact sheet](previews/contact-sheet.png)

## 安装生成宠物的 skill

仓库中的 [`skills/hatch-pet-v2`](skills/hatch-pet-v2) 是完整的 v2 生成、升级、确定性组装与验证工作流。它会生成 9 行标准动画和 16 个顺时针观察方向，并输出 `spriteVersionNumber: 2` 的 8×11 atlas。

```bash
mkdir -p "${CODEX_HOME:-$HOME/.codex}/skills"
cp -R skills/hatch-pet-v2 "${CODEX_HOME:-$HOME/.codex}/skills/hatch-pet-v2"
```

安装后可在 Codex 中这样调用：

```text
Use $hatch-pet-v2 to upgrade my existing classic pet to v2.
Preserve rows 0–8 exactly, then add 16 clockwise look directions.
```

该 skill 使用系统 `$imagegen` 生成视觉素材，并通过随附 Python 脚本完成抽帧、组装、去色边、预览和 v2 验证。运行前请确保 Codex 的系统 `imagegen` skill 可用，并按 `skills/hatch-pet-v2/SKILL.md` 中的依赖说明执行。

## 仓库结构

```text
assets/                    卜卜身份参考图
pet/                       可迁移的运行包
previews/                  GIF 与 contact sheet
qa/                        v2、连贯性与原 9 行保留报告
skills/hatch-pet-v2/       生成/升级 v2 宠物的 skill、脚本与测试
```

## 当前状态

此版本已通过 v2 机器验证，且原 9 行的透明轮廓、位置和帧序未被重绘或重采样。观察方向的主方向与顺时针顺序已可用；浅对角方向和部分相邻帧的重心仍保留在 QA 报告中，后续可以继续精修而不影响当前安装使用。


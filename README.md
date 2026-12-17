# 仁德里 3D：杭州仁德里 9 号

把杭州仁德里 9 号，外婆家，复原成 3D 模型。

*Restoring Rendeli in 3D: No. 9 Rendeli, Hangzhou, my grandmother's house, rebuilt from photographs.*

**现状（2026-12-17）**：照片已收齐（本地），按手绘草图、口述和老照片画好一楼、二楼平面图（`design/仁德里9号平面图.html`）。尺寸是估的。下一步按平面图建 3D 模型。

## 目录

| 路径 | 内容 |
|------|------|
| `仁德里照片/` | 原始照片，只在本地，不进 GitHub（`.gitignore`） |
| `design/仁德里9号平面图.html` | 一楼、二楼平面图（上南下北，40px = 1m），建模的依据 |
| `pictures/` | 要放进仓库的照片（挑选、裁剪、标注过的），文件名见下面的编号规则 |
| `CHANGELOG.md` | 改动记录 |
| `CLAUDE.md` | 给 Claude Code 的说明 |

## 照片编号

放进 `pictures/` 的照片按 `NN_拍的是什么.jpg` 命名，比如 `01_正门外立面.jpg`、`02_天井朝北.jpg`。原图不改、不压缩，要裁剪或标注就另存一份，文件名后面加 `_标注`。

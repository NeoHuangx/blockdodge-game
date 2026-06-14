# BlockDodge 🎮

一个用 **Godot 4.6** 做的竖屏霍虹街机风小游戏：青色玩家方块在屏幕底部**自动**左右移动，智能躲避从上方落下的彩色旋转方块，有分数和动效。做成「自动演示」，无需操作。

由 **Claude（架构师）+ codex（执行手）** 在一个夜晚协作完成，并接入飞书机器人「瓦塔诺」实现远程指挥改游戏。

## 本地运行

```bash
"/path/to/Godot.app/Contents/MacOS/Godot" --path .
```
按 F5 即可看它自己玩。

## 录制演示视频（Movie Maker 模式）

```bash
"/path/to/Godot" --path . --write-movie movie.avi --fixed-fps 60 --quit-after 480
```

## 文件

- `Main.gd` — 全部游戏逻辑（玩家自动 AI 躲避、方块生成、碰撞计分、动效、程序化绘制）
- `Main.tscn` — 主场景
- `project.godot` — 竖屏 720×1280 配置

所有视觉均程序化生成，无外部美术/音频素材。

---
🤖 Generated with [Claude Code](https://claude.com/claude-code)

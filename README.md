# Dice Board

[简体中文](#中文介绍) | [English](#english)

A cute pastel-pink, single-file dice-and-board adventure game.

## 游戏截图 / Screenshots

| 主界面 Main Board | 掷骰挑战 Roll Result |
| :---: | :---: |
| ![Dice Board 主界面](gameplay-board.png) | ![掷骰挑战弹窗](gameplay-roll.png) |

## 中文介绍

粉色可爱风的单文件骰子走格大冒险游戏（骰子格子游戏）。点击骰子或按空格掷骰前进，落到格子后完成对应挑战。

### 玩法与功能

- 点击骰子或按空格掷骰前进，落到格子后完成对应挑战
- 支持 6 / 18 / 36 格转盘（默认 18 格）
- 支持编辑格子内容、实时保存、JSON 导入导出与随机打乱
- 支持 中文 / English / 日本語 / 한국어 / Español 五种语言切换，界面与默认玩法内容同步翻译
- 支持手机端摇一摇掷骰
- 支持多人联机：房主开启房间，朋友搜索并加入同一局
- 玩家从终点回到起点完成一圈时触发玩法内容打乱，每轮仅第一位完成一圈的玩家触发

### 本地运行

下载 `index.html` 后直接用现代浏览器打开即可，无需安装依赖或构建。

### 在线试玩

- **v2.0（最新版）**：https://kiyono123.github.io/Dice-Board/
- **v1.0（经典版）**：https://kiyono123.github.io/Dice-Board/v1/

版本区别：v2.0 升级了 3D 骰子与棋子表现，并优化了玩法内容；v1.0 保留早期 2D 画面与经典体验，供随时切换游玩。

### 说明

- 游戏进度、格子内容与设置保存在浏览器本地存储（localStorage）
- 联机功能需要联网，使用 WebRTC P2P 传输游戏数据，公共 MQTT 服务用于房间发现与信令
- 3D 骰子与棋子依赖 jsDelivr 加载的 Three.js；加载失败时会自动降级为 2D 骰子

## English

Dice Board is a cute, pastel-pink, single-file dice-and-board adventure game. Roll the dice by clicking it or pressing Space, move forward, and complete the challenge on the space you land on.

### Features

- Click the die or press Space to roll, move forward, and complete the challenge on the landing space
- Supports 6 / 18 / 36 board spaces (18 by default)
- Edit space contents with real-time saving, import/export JSON, and random shuffling
- Switch between Chinese, English, Japanese, Korean, and Spanish with one click; UI and default challenges update together
- Shake-to-roll support on mobile devices
- Multiplayer support: the host opens a room and friends can search for and join the same game
- When a player completes a lap (from the finish back to the start), the board contents are shuffled; only the first player to complete a lap triggers this once per round

### Run Locally

Download `index.html` and open it directly in a modern browser. No installation or build step is required.

### Play Online

- **v2.0 (Latest)**: https://kiyono123.github.io/Dice-Board/
- **v1.0 (Classic)**: https://kiyono123.github.io/Dice-Board/v1/

Difference: v2.0 upgrades the 3D dice and player pieces and refines board content; v1.0 keeps the earlier 2D visuals and classic feel, available anytime for comparison.

### Notes

- Game progress, board contents, and settings are saved in browser localStorage
- Multiplayer requires an internet connection; game data is transferred via WebRTC P2P, with a public MQTT service used for room discovery and signaling
- The 3D dice and pieces use Three.js loaded from jsDelivr; if loading fails, the game automatically falls back to 2D dice
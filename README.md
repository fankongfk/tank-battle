# 坦克大战 - Battle City

一个用 HTML5 Canvas 实现的经典坦克大战（Battle City）浏览器游戏。

## 🎮 游戏介绍

经典 FC 红白机坦克大战的网页复刻版，包含完整的游戏机制：

- **多关卡**：3 种不同的地图布局，随关卡循环并增加难度
- **敌人 AI**：敌人会随机移动并有概率追踪玩家
- **道具系统**：星星（射速提升）、坦克（加命）、时钟（冻结敌人）、护盾、炸弹
- **砖墙/钢墙**：砖墙可被子弹摧毁，钢墙不可摧毁
- **基地保护**：保护底部基地不被敌人摧毁
- **特效系统**：爆炸粒子、火花特效

## 🕹️ 操作方式

| 按键 | 操作 |
|------|------|
| `↑ ↓ ← →` 或 `W A S D` | 移动坦克 |
| `空格` | 发射炮弹 |
| `P` | 暂停/继续 |

## 🚀 运行方式

直接在浏览器中打开 `index.html` 即可游玩，无需任何构建工具或服务器。

```bash
# 克隆仓库
git clone https://github.com/YOUR_USERNAME/tank-battle.git
cd tank-battle

# 直接用浏览器打开
open index.html  # macOS
start index.html # Windows
xdg-open index.html # Linux
```

或者使用任意 HTTP 服务器：

```bash
npx serve .
# 或
python -m http.server 8000
```

## 🎨 技术栈

- HTML5 Canvas
- 原生 JavaScript（无框架）
- CSS3

## 📝 License

MIT

# 坦克大战 (Tank Battle)

一个使用纯 HTML5 Canvas + JavaScript 制作的经典坦克大战游戏。

## 在线试玩

直接在浏览器中打开 `index.html` 即可开始游戏。

## 游戏特性

- 🎮 经典的坦克大战玩法
- 🧱 随机生成的地图障碍（砖墙、铁墙）
- 🤖 AI 敌人自动巡逻和攻击
- 💥 爆炸特效
- 🏠 保护基地核心玩法
- ⏸️ 暂停功能

## 操作说明

| 按键 | 功能 |
|------|------|
| `W` / `↑` | 向上移动 |
| `S` / `↓` | 向下移动 |
| `A` / `←` | 向左移动 |
| `D` / `→` | 向右移动 |
| `空格键` | 射击 |
| `P` | 暂停/继续 |
| `R` | 游戏结束后重新开始 |

## 游戏目标

- 消灭所有敌方坦克
- 保护你的基地（粉色方块）不被摧毁
- 基地被毁或生命值归零则游戏结束

## 技术栈

- HTML5 Canvas
- Vanilla JavaScript (ES6+)
- 无外部依赖

## 本地运行

```bash
# 克隆仓库
git clone https://github.com/你的用户名/tank-battle.git

# 进入目录
cd tank-battle

# 用浏览器打开
open index.html
```

或者使用本地服务器：

```bash
npx serve .
# 或
python -m http.server 8080
```

## 许可证

MIT License
在线试玩：https://1214654524.github.io/tank-battle/

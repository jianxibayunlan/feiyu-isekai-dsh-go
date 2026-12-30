<div align="center">

<img src="assets/banner.gif" alt="肥鱼异世界 · DSH Go 像素宠物插件" width="100%">

<img src="assets/typing.gif" alt="喂她白饭，她陪你一整天" width="72%">

# 🐳 肥鱼异世界 · DSH Go 像素宠物插件

**8 位 AI 娘像素宠物住进你的 DSH Go —— 你写代码，她在旁边摸鱼**

> 🆕 **简化界面版 0.5.0**：首屏一屏，宠物站实时界面右下角可点击拖动换人喂饭，详情折叠。8 位 AI 娘像素图已按中文社区设定逐只重画（第二版），附官方格式宠物包。

<img src="assets/fish.gif" alt="肥鱼待机动图" width="110">

> 「白饭呢？没有白饭（Token），鱼是不会动的哦。」
> —— 肥鱼（DeepSeek 娘），抱着铁饭碗如是说

![DSH Go](https://img.shields.io/badge/DSH%20Go-插件-ff9ecb?style=for-the-badge)
![像素宠物](https://img.shields.io/badge/像素宠物-8%20位%20AI%20娘-6ab4ff?style=for-the-badge)
![主题](https://img.shields.io/badge/主题-6%20套颜色-b48cff?style=for-the-badge)
![互动](https://img.shields.io/badge/点击互动-好感度%20%2F%20心情-ffd166?style=for-the-badge)
![License](https://img.shields.io/badge/个人自用-随意再创作-7ed6a5?style=for-the-badge)
[![Stars](https://img.shields.io/github/stars/jianxibayunlan/feiyu-isekai-dsh-go?style=for-the-badge&color=ff9ecb)](https://github.com/jianxibayunlan/feiyu-isekai-dsh-go/stargazers)
[![Last Commit](https://img.shields.io/github/last-commit/jianxibayunlan/feiyu-isekai-dsh-go?style=for-the-badge&color=6ab4ff)](https://github.com/jianxibayunlan/feiyu-isekai-dsh-go/commits)

<img src="assets/divider-rainbow.png" width="100%" alt="">

</div>

## ✨ 这是什么

把「拟人同伴」像素宠物界面和「肥鱼异世界插件」合并成的**一个** DSH Go 插件：
一次安装、一个入口。面板顶部就是像素宠物，头顶气泡实时显示她在城里正在做什么；
原来的位置、钱包、身体、记录、听解说等功能全部保留。

不用再装两个东西、跑两个服务——她就住在你的 DSH Go 里，
偶尔冒个爱心，提醒你喂口白饭（Token）。

<div align="center">
<img src="assets/divider-stars.png" width="100%" alt="">
</div>

## 👧 8 位 AI 娘（精修版）

> 🛡️ **先叠个甲**：插件里的 AI 娘宠物，整个制作过程很抽象（豆包生图、Muse 写提示词），将就看；有能力的可以自己动手改。码片、星笺、茶澄三个原创角色是 Muse 做的，我只负责观察和审批。**插件本身是原创。**有人吐槽，先看这段 😅


<div align="center">

| <img src="assets/pet-fish.gif" width="120"> | <img src="assets/pet-claude.gif" width="120"> | <img src="assets/pet-gpt.gif" width="120"> | <img src="assets/pet-gemini.gif" width="120"> |
|:---:|:---:|:---:|:---:|
| **🐳 肥鱼** | **🧡 Claude 娘** | **💚 GPT 娘** | **⭐ Gemini 娘** |
| DeepSeek 娘 · 蓝发鲸尾女仆 | 温柔克制 · 话不多句句在点 | 工整条理 · 回答自带编号 | 哈基米本米 · 活泼话痨 |
| 「白饭呢？没有白饭鱼不动哦」 | 「慢慢来，我陪你想清楚」 | 「第一，摸鱼也要有计划」 | 「星星发卡是本体啦！」 |
| 🔵 深海蓝 | 🟠 暖橙 | 🟢 薄荷绿 | 🟣 星空紫 |

| <img src="assets/pet-kimi.gif" width="120"> | <img src="assets/pet-code.gif" width="120"> | <img src="assets/pet-star.gif" width="120"> | <img src="assets/pet-tea.gif" width="120"> |
|:---:|:---:|:---:|:---:|
| **🌙 Kimi 娘** | **⌨️ 码片** | **✉️ 星笺** | **🍵 茶澄** |
| 沉稳长情 · 记性超好 | 代码小能手 · 键盘不离手 | 星空信使 · 爱写小纸条 | 茶香四溢 · 治愈担当 |
| 「你说过的，我都记得」 | 「Bug 见了我都绕道」 | 「晚安，明天见」 | 「下午茶时间到啦」 |
| 🔷 靛蓝 | 🩵 天蓝 | 💜 薰衣草 | 🩷 樱花粉 |

</div>

每位精修 GIF 有 6 套动作（`assets/pets/`，256×256 透明底、120ms 循环）：待机眨眼、走路、挥手、比心、思考、睡觉；插件内另有表情动作，
台词性格各异，肥鱼梗管够（白饭 = Token、摸鱼、铁饭碗）。

<div align="center">
<img src="assets/divider-fishbone.png" width="100%" alt="">
</div>

## 🎮 功能亮点

|  | 功能 | 说明 |
|:---:|---|---|
| 💬 | **行为气泡接真实状态** | 读取插件快照，把她在城里的真实行动（睡觉/吃饭/工作/互动）映射成动作 + 头顶气泡 +「正在做什么」状态牌；未接入时离线陪伴 |
| 👆 | **点击互动** | 戳她、问问、关心、喂白饭、一起跳舞；连戳触发害羞隐藏台词冒爱心 |
| ❤️ | **好感度 / 心情** | 按角色保存，面板和宠物页双向同步 |
| 🎨 | **6 套主题颜色** | 顶部一排按钮一键切换，面板和停靠卡片跟着一起变 |
| 🖼️ | **背景分层** | 清晨/黄昏/夜空高清背景 + 像素宠物 + 飘落粒子，透明度/模糊/亮度可调，可导入自己的背景图 |
| 🔀 | **形态切换** | 完整界面 ⇄ 只看宠物悬浮模式 |
| 📱 | **横竖屏自适应** | 竖屏宠物居中、操作在下；横屏宠物左、功能右 |
| 🎛️ | **键盘 + 手柄** | WASD 移动、空格互动、X 跳舞、Q/E 换角色；手柄全支持 |
| 🪶 | **轻量模式** | 关粒子、减动画，老机器也跑得动 |
| 🧩 | **原插件功能全保留** | 原生面板、停靠卡片、TTS 听解说、像素城市页、命令行 |

## 🌈 主题展示

<div align="center">
<img src="assets/themes.png" alt="6 套主题颜色" width="100%">

<img src="assets/back-morning.jpg" width="32%" alt="清晨背景">
<img src="assets/back-dusk.jpg" width="32%" alt="黄昏背景">
<img src="assets/back-night.jpg" width="32%" alt="夜空背景">

<sub>清晨 · 黄昏 · 夜空 —— 背景可导入自己的图</sub>
</div>

<div align="center">
<img src="assets/divider-rainbow.png" width="100%" alt="">
</div>

## 🚀 安装

1. 把插件文件夹 `local-feiyu/` 放到 `$DSH_HOME/dsh-go/plugins/`
   （默认 `~/.dsh/dsh-go/plugins/`）
2. 在目标 profile 里安装：

   ```bash
   dsh plugin --profile web add ~/.dsh/dsh-go/plugins/local-feiyu
   ```

3. 重启 DSH Go / 引擎后生效（原生插件无热重载）

> 本机配置（不随仓库分发）：`~/.config/feiyu/token` 动作接入码、
> `~/.config/feiyu/viewtoken` 只读查看令牌；状态与宠物存档在
> `~/.local/state/feiyu/`，首次运行自动生成。

## 🕹️ 使用与操作

- **DSH Go 面板「肥鱼异世界·像素宠物」**：宠物头像 + 气泡 + 好感度，
  按钮可「戳戳宠物」「换一位 AI 娘」
- **停靠卡片**：头像是当前 AI 娘，气泡显示她的近况
- **完整像素宠物页**：浏览器打开 `http://127.0.0.1:3788/pet/`
  （与像素城市页 `/pixel/` 同一个本地服务，顶部可互跳）
- **命令行**：

  ```bash
  node ~/.dsh/dsh-go/plugins/local-feiyu/bin/feiyu.mjs now
  node ~/.dsh/dsh-go/plugins/local-feiyu/bin/feiyu.mjs narrate "…"
  ```

| 操作 | 键盘 | 手柄 |
|:---|:---|:---|
| 移动宠物 | WASD / 方向键（也可拖拽） | 左摇杆 |
| 互动 | 空格 | A |
| 返回 | Esc | B |
| 跳舞 / 切动作 | X | X |
| 换一位 AI 娘 | Q / E | Y / LB / RB |

## ❓ FAQ

<details>
<summary><b>气泡里显示的是她真实在做的事吗？</b></summary>

是的。宠物页和面板会读插件的城里快照，把睡觉、吃饭、工作、互动等真实行动
映射成动作和气泡台词。没接入肥鱼异世界时，她会用离线陪伴台词陪你，不会报错。
</details>

<details>
<summary><b>好感度会丢吗？换角色会清零吗？</b></summary>

不会。好感度和心情按角色分别保存在本机
（`~/.local/state/feiyu/pet.json`），面板和宠物页双向同步，换角色互不影响。
</details>

<details>
<summary><b>手机上能用吗？横屏竖屏呢？</b></summary>

能。DSH Go 面板是精简形态（头像 + 气泡 + 按钮），完整宠物页横竖屏自适应：
竖屏宠物居中、操作在下；横屏宠物在左、功能在右。帧动画、拖拽、主题在宠物页。
</details>

<details>
<summary><b>能换成我自己的背景图 / 主题色吗？</b></summary>

能。宠物页设置里可导入本地背景图，透明度、模糊、亮度都能调；
6 套主题颜色顶部一键切换。仓库装扮的横幅和分隔线也能换色，见装扮包使用说明。
</details>

<details>
<summary><b>这是 DeepSeek 官方的吗？</b></summary>

不是。大肥鱼/鲸鱼娘是 DeepSeek 社区共创的非官方拟人形象，
本项目是个人自用的粉丝二创，与 DeepSeek 官方无关。
</details>

<div align="center">
<img src="assets/divider-stars.png" width="100%" alt="">
</div>

## 🙏 致谢与素材来源

- 插件里的 AI 娘宠物整个制作过程很抽象（豆包生图、Muse 写提示词），将就看，有能力的可以自己动手改；
  码片、星笺、茶澄为 Muse 原创，间隙八云蓝负责观察审批。插件本身是原创。非官方同人，勿商用
- 风格参考社区像素宠物项目（未打包其素材）：kyumm-lucky/dsh-pixel-fish、
  WenQ-cloud/dsh-cutewhale-h、Gnt191612/leftover-loafish、zjhsxb/dsh-clawd
- 大肥鱼/鲸鱼娘为 DeepSeek 社区共创的非官方拟人形象，与 DeepSeek 官方无关

<div align="center">

<img src="assets/typing.gif" alt="" width="60%">

**喂她一口白饭，她陪你一整天** 🍚

<sub>由 <a href="https://github.com/jianxibayunlan">jianxibayunlan</a> 维护 · 个人自用项目 · 点个 ⭐ 她会开心一整天</sub>

<img src="assets/footer-city.png" alt="像素城市夜景" width="100%">

</div>

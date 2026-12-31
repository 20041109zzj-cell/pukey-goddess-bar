# 酒鬼女神的酒诡 · Antigravity Theme Plugin

以 **《酒鬼女神的酒诡》（PUKEY GODDESS SHOT TRICK）** 为灵感打造的 Antigravity 深色哥特酒吧主题插件，内置**两套可自由切换的主题预设**：

## 内置主题预设

1. **酒鬼女神的酒诡 · 桌面俯视**（`pukey-goddess-dark`）
   - **主页**：4K 动态铁笼粉光酒柜 + 梵·醺儿摇摆舞动画（`home-bar.webp`）
   - **聊天背景**：原生 2K 整板深红木吧台俯视图，全官方素材还原（恶魔酒、紫方酒瓶、八芒星金钥匙、白玫瑰十字钥匙、俯视恶魔兔娃娃、正反双面筹码、官方卡背、冰锥、打火机、白色融蜡蜡烛）
   - **对话栏**：官方绒布桌垫质感 + 输入框上方蠕动梵动画

2. **酒鬼女神的酒诡 · 吧台视角**（`pukey-goddess-barview-dark`）
   - **主页**：4K 动态铁笼粉光酒柜 + 梵·醺儿摇摆舞动画（`home-bar.webp`）
   - **聊天背景**：原生 2K 正面哥特吧台视角（左侧梵·醺儿立绘、主页同款吧台摆饰、右侧官方醉酒计分板 `FEMME 64/108 | YOU 20/44` 与 3 杯粉酒）
   - **对话栏**：官方撕裂缺口半透明烟雾对话框 + 输入框上方蠕动梵动画

## 安装方式（直接装进 Antigravity）

1. 下载本仓库（或 Release 中的 `pukey-goddess-bar-v1.0.0.zip` 解压），得到 `pukey-goddess-bar` 文件夹。
2. 将整个 `pukey-goddess-bar` 文件夹放到 Antigravity 全局插件目录：
   - **Windows**：`%USERPROFILE%\.gemini\config\plugins\pukey-goddess-bar`
   - **macOS / Linux**：`~/.gemini/config/plugins/pukey-goddess-bar`
3. 重启或刷新 Antigravity，在 **Plugins / Customizations** 中启用 **酒鬼女神的酒诡**，即可在主题列表的深色主题中自由切换 **桌面俯视** 与 **吧台视角**！

## 目录结构

```text
pukey-goddess-bar/
├── plugin.json
├── README.md
├── themes/
│   ├── pukey-goddess-dark.json
│   └── pukey-goddess-barview-dark.json
└── assets/
    ├── logo.png
    ├── home-bar.webp
    ├── chat-bar-topdown.webp
    ├── chat-bar-frontview.webp
    ├── chat-bar-column.svg
    └── chat-bar-column-dialogue.svg
```
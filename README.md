# Everforest for Mira

把 [Everforest](https://github.com/sainnhe/everforest) 配色复刻成 Mira 界面主题，浅色和深色各一套，使用官方默认的 medium 对比度档。

| 文件 | 主题名 | 类型 |
| --- | --- | --- |
| `pro.mira/themes/everforest-dark.json` | Everforest Dark | dark |
| `pro.mira/themes/everforest-light.json` | Everforest Light | light |

## 安装（Mira 插件市场）

1. 把 Mira 更新到 **0.0.928** 或更高版本。
2. 打开「设置 › 插件 › Mira 插件」，切到「主题」分类，搜索 **Everforest** 并安装。
3. 在插件列表里确认该插件已开启「启用」，然后到窗口右上角的主题面板（或「设置 › 外观与语言」）里选择 **Everforest Dark** 或 **Everforest Light**。

> 主题插件安装在**本机空间（local space）**才会作用到当前桌面窗口；装在云空间里的主题不会同步到本机桌面。

## 不经过市场的安装方式

在「设置 › 插件 › Mira 插件 › 添加你自己的」里：

- **从 Git 添加**：填 `itsntl/everforest-theme`。
- **从本地目录添加**：把本仓库克隆到本地后选择仓库根目录（或运行 `mirasim-publish plugin pack .` 后选择生成的 `dist-plugin` 目录）。

## 本地开发与预览

```powershell
$P = "$HOME\.mirasim\bin\mirasim-publish.cmd"
& $P plugin check .
& $P plugin dev .
# 调试结束后卸载：
& $P plugin dev --off
```

## 与上游不同的地方

1. **浅色主题的链接和强调文字**：官方绿 `#8da101` 在浅色底上只有 2.69:1，这里压暗成 `#647201`（4.93:1）。品牌色本身、按钮和状态点仍是 `#8da101`。
2. **浅色主题的文字阶梯**：官方浅色的灰偏淡，前四级文字只比正文略浅，才能守住 4.5:1。
3. **浅色主题按钮上的文字**：绿底上用深色 `#232a2e`，没有用米白。
4. **深色主题的分段控件轨道**：用了 hard 档的 `#1e2326`，medium 档里没有比 `bg_dim` 更深的颜色。
5. **语法高亮和终端 16 色**：沿用官方 VS Code 端口的映射，所以字符串是黄色、函数是绿色。

## 对比度

主题经 Mira 加载后，颜色对比度检查结果会记录在本机主题目录的 `_status.json` 中，两套主题均为 `contrast: []`、`errors: []`。八组颜色对比度实测如下：

| 颜色对 | 下限 | 深色 | 浅色 |
| --- | --- | --- | --- |
| 正文 / 页面 | 4.5 | 7.38 | 5.18 |
| 正文 / 侧栏 | 4.5 | 8.62 | 4.66 |
| 四级文字 / 页面 | 4.5 | 5.12 | 4.56 |
| 五级文字 / 页面 | 3 | 3.84 | 3.55 |
| 强调文字 / 页面 | 4.5 | 6.23 | 4.93 |
| 强调底上的文字 / 强调色 | 4.5 | 7.28 | 5.01 |
| 按钮文字 / 按钮 | 4.5 | 7.28 | 5.01 |
| 终端文字 / 终端底 | 4.5 | 7.38 | 5.18 |

## 来源与许可

- 调色板：[sainnhe/everforest 的 palette.md](https://github.com/sainnhe/everforest/blob/master/palette.md)，medium 档。
- 语法与终端配色：[sainnhe/everforest-vscode](https://github.com/sainnhe/everforest-vscode)。
- 本项目以 MIT 许可发布（见 `LICENSE`），上游项目的版权声明见 `NOTICE`。
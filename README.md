# Everforest for Mira

把 [Everforest](https://github.com/sainnhe/everforest) 配色复刻成 Mira 主题，浅色和深色各一套，用的是官方默认的 medium 对比度档。

| 文件 | 主题名 | 家族 |
| --- | --- | --- |
| `everforest-dark.json` | Everforest Dark | dark |
| `everforest-light.json` | Everforest Light | light |

## 安装

1. 把两个 JSON 文件放进 Mira 的主题目录。本仓库在 Windows 上验证，目录是 `C:\Users\<用户名>\.mirasim\themes`。
2. 文件保存后，所有打开的 Mira 窗口会立即加载它们，不需要重启。
3. 点窗口右上角的滑块按钮，在主题面板里选 **Everforest Dark** 或 **Everforest Light**。

主题目录最多放 12 套主题。文件名就是主题 id，只能用小写字母、数字和 `-`。

## 调整

直接改 JSON 就能看到效果。颜色写在 `tokens` 里，每个值是一个 CSS 颜色（`#rrggbb`、`rgba(...)` 或 `var(--另一个-token)`）。完整的 token 说明在 Mira 主题目录的 `README.md` 里，Mira 每次启动都会重写它。

主题没写的 token，Mira 会用 `colors` 里的四个基础色推出来。实测：主题里写了 Mira 不认识的 token 不会报错，只会被忽略。

## 配色对照

| 角色 | 深色 | 浅色 |
| --- | --- | --- |
| 页面 | `bg0` #2d353b | `bg0` #fdf6e3 |
| 标题栏、侧栏 | `bg_dim` #232a2e | `bg_dim` #efebd4 |
| 卡片 | `bg1` #343f44 | `bg1` #f4f0d9 |
| 悬停卡片、菜单 | `bg2` #3d484d | `bg2` #efebd4 |
| 正文 | `fg` #d3c6aa | `fg` #5c6a72 |
| 品牌色 | `green` #a7c080 | `green` #8da101 |
| 选中行 | `bg_visual` #543a48 | `bg_visual` #eaedc8 |
| 状态：成功、警告、错误、信息、运行中 | green、yellow、red、blue、aqua | 同左 |
| 语法：关键字、字符串、数字、注释、函数、类型、元信息 | red、yellow、purple、grey1、green、blue、aqua | 同左 |

圆角在 `style` 里设为 `round`（`corners` 和 `bubble`），`depth` 是 `standard`。

## 与上游不同的地方

1. **浅色主题的链接和强调文字**：官方绿 `#8da101` 在浅色底上只有 2.69:1，这里压暗成 `#647201`（4.93:1）。品牌色本身、按钮和状态点仍是 `#8da101`。
2. **浅色主题的文字阶梯**：官方浅色的灰偏淡，前四级文字只比正文略浅，才能守住 4.5:1。
3. **浅色主题按钮上的文字**：绿底上用深色 `#232a2e`，没有用米白。
4. **深色主题的分段控件轨道**：用了 hard 档的 `#1e2326`，medium 档里没有比 `bg_dim` 更深的颜色。
5. **语法高亮和终端 16 色**：沿用官方 VS Code 端口的映射，所以字符串是黄色、函数是绿色。

## 对比度

Mira 把不达标的颜色对记在主题目录的 `_status.json` 里。这两套主题在该文件里都是 `contrast: []`、`errors: []`。Mira 主题说明里要求的八组下限，实测值如下：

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

浅色主题的正文和四级文字只是刚过线。

## 来源

- 调色板：[sainnhe/everforest 的 palette.md](https://github.com/sainnhe/everforest/blob/master/palette.md)，medium 档。
- 语法与终端配色：[sainnhe/everforest-vscode](https://github.com/sainnhe/everforest-vscode)。
- Everforest 上游是 MIT 许可。

## 许可

本仓库以 MIT 许可发布，见 [LICENSE](LICENSE)；上游项目的版权声明见 [NOTICE](NOTICE)。

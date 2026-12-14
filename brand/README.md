# brand/ — 站点图标源文件

本站点（**墨筹斋 · The Ink & Coin Study**）图标为 **墨水与硬币（Ink & Coin Studio）** 同系列姊妹标：
延续工作室 `inkandcoin.com` 的 200 单位画布、普鲁士墨蓝底、棉纸白圆环与黄铜金圆点，将工作室主标中的钢笔尖替换为 **「斋檐 · 墨册 · 金筹」**——上方书斋屋脊（斋）、下方摊开书页（墨）、居中黄铜圆点（筹），呼应工作室“前店后斋”的定位。

| 文件 | 用途 |
|---|---|
| `icon-tile.svg` | 墨蓝圆角方 + 币环、斋檐、墨册与金筹，生成 `favicon.svg`、`favicon-32x32.png`、`favicon-96x96.png` |
| `icon-tile-mini.svg` | 同一枚方标的极简档（书页简化为水平案几线，线宽加粗至 `13.5`），用于 `16px` 及小尺寸 `.ico` |
| `icon-disc.svg` | 满版墨蓝圆章 + 棉纸白细描边，生成 `logo.png`（页眉 64px 圆形及社交卡片回退图）与安装图标 |

## 标准色

- **普鲁士墨蓝（Prussian Ink）**：`#1C3B57` — 主背景色
- **棉纸白（Cotton Paper）**：`#F6F3EC` — 币环、斋檐、墨册线条与安装图标衬底
- **黄铜金（Brass Gold）**：`#D9A443` — 居中金筹圆点，仅作点睛，不做正文文字色

## 重新生成图标

改完源文件后重新生成 `static/` 下的全部位图与 `.ico`：

```sh
python3 brand/make-icons.py
```

需要本机装有 Google Chrome（无头渲染）和 Pillow（拼装 `.ico`）。

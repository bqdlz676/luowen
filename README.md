# 落文 3.0

从头重写的阅读器。旧阅读工程只迁入排版引擎的纯算法源码，其余全部在新仓库里重建。

## 仓库结构

- `engine/` — 纯 JVM（Kotlin）排版引擎，零 Android 依赖。包含：
  - `typeset/` — 行盒、行首行尾避头尾修正、标点挤压、中西文间距
  - `kinsoku/` — 禁则候选扫描与调整
  - `text/layout/linebreak/` — 断行（含悬挂标点策略与字宽度量接口）
  - `text/layout/justify/` — 两端对齐、缩进、混排间距
  - `text/layout/paginate/` — 按行高分页（含跨页绑定行、超页行处理）
  - `text/layout/vertical/` — 竖排布局
  - `verticaltext/` — 竖排分栏、列宽与标点旋转
  - `paginate/` — 块级分页、流式分页、文本测量、翻页
  - `textmetrics/` — 字数统计、适配估计、阅读速度与剩余时间
  - `pageflip/`、`pagefold/` — 翻页曲线、折叠几何、落定居中与弹簧参数
- `docs/architecture.md` — 架构边界与下一步重建次序
- `.github/workflows/ci.yml` — 云端只跑引擎单测

## 构建

本仓库不在本地跑 Gradle；单元测试由 GitHub Actions 的 `CI` 工作流执行。

## 许可

GPL-3.0，见 `LICENSE` 与 `NOTICE.md`。

# 架构建档

## 现状

新仓库从零开始，只承接旧阅读工程的排版引擎源码，落地为 `engine/` 这一个纯 JVM 模块。旧工程的界面、数据层、书源、脚本、机制文档、美术资源和历史分支一律不带过来。

## 边界

- `engine/` 只做纯计算：断行、避头尾、标点挤压、两端对齐、竖排、分页、字数统计、翻页曲线与折叠几何。
- `engine/` 不引用 `android.*`、`androidx.*`，不碰文件系统与全局状态；输入输出全部由参数传入。
- 后续的新 Android 应用作为独立模块（`app/`）出现，只依赖 `engine/` 的公开 API，重新设计阅读界面与交互，不沿用旧 UI。

## 引擎包职责

- `io.legado.app.core.typeset`：行盒模型、行首行尾修正、标点预算与挤压、中西文间距。
- `io.legado.app.core.kinsoku`：禁则规则、断行探针、悬挂标点、调整记录。
- `io.legado.app.core.text.layout.linebreak`：断行候选、断行规则、行宽与字形度量输入。
- `io.legado.app.core.text.layout.justify`：对齐、缩进、混排间距。
- `io.legado.app.core.text.layout.paginate`：行级分页、绑定行、超页行、页映射。
- `io.legado.app.core.text.layout.vertical`：竖排布局、注音定位、竖排度量。
- `io.legado.app.core.verticaltext`：竖排分栏、列流、字形转向与竖排标点。
- `io.legado.app.core.paginate`：块级分页、流式分页、测量与翻页计划。
- `io.legado.app.core.textmetrics`：计数、适配规划、阅读速度与 ETA。
- `io.legado.app.core.pageflip`：翻页缓动、折叠拓扑、落定。
- `io.legado.app.core.pagefold`：折痕着色、背光、弹簧停留。

## 下一步

1. 在新仓库里搭 `app/` 骨架与阅读器主链路（解析 → 分章 → 断行 → 对齐 → 分页 → 绘制 → 翻页），界面与交互重新设计。
2. 引擎各包按新主链路需要细化公开入口，但不把旧工程的数据模型搬进来。
3. 所有模块的验证统一走云端 CI；本地不跑编译。

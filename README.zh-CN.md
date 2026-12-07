# CodeViz Agent — 编程教学与算法可视化

[English](README.md) · 中文

三人团队竞赛项目，面向编程课程教师，探索将代码理解、算法动画和教学资源复用整合到同一工作流中。当前提交为前端演示原型。

## 当前功能

- 工作台、代码分析、算法演示库与 AI 备课演示页面。
- 上传或粘贴代码，通过本地关键词规则识别冒泡排序、二分查找和 BFS。
- 三种预置算法的交互式动画：播放、暂停、前后单步、重置与变速；配合代码、变量状态和步骤解释。
- 将算法保存到演示库，使用浏览器 localStorage 保留记录。
- 选择课件文件后展示预置备课结果，用于演示交互流程。

## 实现边界

当前没有后端或大模型接口，不执行用户上传的程序。算法动画由预置算法实现生成，不是任意代码的执行追踪。算法识别未匹配时会回退到冒泡排序，页面中的置信度是固定演示值。课件上传不解析文件内容；没有实现任意题目的场景动画生成或云端教学资源数据库。

`docs/作品介绍.txt` 和 `docs/方案说明.pdf` 是原始竞赛材料，描述项目方案与愿景；实际实现以本 README 和源码为准。

## 技术栈与运行

Vue 3、TypeScript、Vite、Vue Router、Pinia、Element Plus。

安装 Node.js 22.12+（或兼容的较新版本）与 npm，在项目根目录运行：

```bash
cd web
npm ci
npm run dev
```

访问终端输出的本地地址。生产构建与本地预览：

```bash
npm run build
npm run preview
```

构建输出为 `web/dist/`。路由采用 HTML5 History 模式，部署时需要将前端路由回退到 `index.html`；部署到子路径时还需配置 Vite base 和路由基础路径。

## 目录

```text
web/                  前端源码、依赖清单及锁文件
  src/algorithms/     三种算法的演示步骤生成逻辑
  src/components/     动画、播放器及代码面板
  src/views/          页面
  src/stores/         状态与本地资源库
  src/mock/           演示数据
docs/方案说明.pdf     原始方案说明
docs/作品介绍.txt     原始作品介绍
demo/demo.mp4         竞赛演示视频
```

[方案说明](docs/方案说明.pdf) · [作品介绍](docs/作品介绍.txt) · [演示视频](demo/demo.mp4)

## 团队与竞赛

本项目由三人团队参与完成。竞赛名称、三位成员的姓名或 GitHub 用户名，以及各自分工待团队补充，当前不代填或推断。

## 来源与授权

提交内容整理自团队提供的 `algrithm-drawer` 源码文件夹及 `demo` 竞赛材料文件夹。原源码目录关联远程仓库：

https://github.com/ThreeCircles666/algrithm-drawer

此整理包不包含原 `.git` 目录，未修改业务逻辑。尚未添加开源许可证；如需开放授权，请由团队确定许可证后补充。

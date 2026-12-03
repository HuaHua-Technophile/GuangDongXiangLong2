<a name="广东香龙香料网站--新版前端"></a>

# 香龙香料新版前端

[![广东香龙香料新版前端横幅，右侧为已发布首页的截图](docs/showcase/banner.jpg)](https://huahua-technophile.github.io/GuangDongXiangLong2/project-intro/)

**广东香龙香料新版网站从首页通往产品图集和媒体中心。** 首页纵向切换内容。产品页每组有自己的横向图片，媒体中心把站内文章和来源报道放进两个栏目。

[🏠 浏览首页](https://huahua-technophile.github.io/GuangDongXiangLong2/) · [🧭 栏目导览](#从哪一页开始)

[🛠️ 本地运行](#在本机运行) · [项目介绍](https://huahua-technophile.github.io/GuangDongXiangLong2/project-intro/) · [早期源码](https://github.com/HuaHua-Technophile/GuangdongXiangLong)

## 从哪一页开始

- **[首页](https://huahua-technophile.github.io/GuangDongXiangLong2/)**　逐屏读企业概览、产业与技术、新闻等内容。[Home.vue](src/views/Home.vue)
- **[产品列表](https://huahua-technophile.github.io/GuangDongXiangLong2/ProductList/)**　按产品类别浏览，在同组内切换图片。[ProductList.vue](src/views/ProductList.vue)
- **[研发创新](https://huahua-technophile.github.io/GuangDongXiangLong2/RDInnovation/)**　查看研发专题的配图和各屏内容。[RDInnovation.vue](src/views/RDInnovation.vue)
- **[媒体中心](https://huahua-technophile.github.io/GuangDongXiangLong2/MediaCenter/)**　先选企业新闻或行业动态，再从列表打开条目。[MediaCenter.vue](src/views/MediaCenter.vue) · [NewsCard.vue](src/components/NewsCard.vue)

## 选一个产品再回到媒体中心

1. 在[产品列表](https://huahua-technophile.github.io/GuangDongXiangLong2/ProductList/)向下浏览一个类别。点开一张产品图，试着切换详情图片，关闭浮层，再回到列表。
2. 进入[媒体中心](https://huahua-technophile.github.io/GuangDongXiangLong2/MediaCenter/)，用页面底部的入口切换栏目。打开一条站内新闻，再返回列表点开一条带来源地址的报道，观察两个入口分别去往哪里。
3. 用一个新标签打开[首条站内详情](https://huahua-technophile.github.io/GuangDongXiangLong2/MediaCenter/1/)，再刷新一次。这条详情有专门生成的静态入口。

[![媒体中心实拍，底部可见「企业新闻」与「行业动态」两个入口](docs/showcase/media-center.webp)](https://huahua-technophile.github.io/GuangDongXiangLong2/MediaCenter/)

📰 图片来自已部署的媒体中心，可点图访问。新闻从列表打开，当前 Pages 部署只为 `/MediaCenter/1/` 生成了可以直达和刷新的新闻详情入口。

改产品内容时查 [ProductList.vue](src/views/ProductList.vue)。改媒体条目时，先从 [MediaCenter.vue](src/views/MediaCenter.vue) 查看列表读取的位置，再去 [NewsCard.vue](src/components/NewsCard.vue) 核对站内路由和外链判断。新增可直达的详情前，检查部署清单是否已有对应入口。

## 在本机运行

准备 Git、Node.js 和 pnpm。现有 Pages 工作流使用 Node.js 20 和 pnpm 9。

~~~bash
git clone https://github.com/HuaHua-Technophile/GuangDongXiangLong2.git
cd GuangDongXiangLong2
pnpm install --no-frozen-lockfile
pnpm dev
~~~

浏览器打开 Vite 输出的本地地址。`pnpm build` 会先运行 `vue-tsc -b`，再生成站点。现有 Pages 工作流另外以 `pnpm exec vite build --base=/GuangDongXiangLong2/` 生成发布产物，再处理资源路径和选定路由的直接入口。

## 源码导航

- [路由定义](src/router/router.ts) 使用 Vite 的 `BASE_URL`，并按需导入各页面。
- [逐屏浏览组件](src/components/VerticalParallaxSwiper.vue) 提供纵向浏览容器。
- [静态数据](src/data/) 包含企业内容和新闻。[关于我们菜单](src/data/AboutUs.json) 列出企业概况与企业荣誉两个入口。
- [图像素材](public/images/) 存放页面所用原图。
- [部署工作流](.github/workflows/deploy-pages.yml) 定义当前 GitHub Pages 的构建和路由入口生成。

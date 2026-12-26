<p align="center">
  <a href="#从哪一页开始">
    <img src="https://cdn.jsdelivr.net/gh/HuaHua-Technophile/GuangDongXiangLong2@main/docs/showcase/readme-overview-v3.jpg" alt="广东香龙香料新版截图：左为首页首屏与顶部导航，右为媒体中心首屏。" width="960">
  </a>
</p>

<h1 align="center"><a name="广东香龙香料网站--新版前端"></a><a name="香龙香料新版前端"></a><a name="-香龙新版站"></a>🍃 香龙新版站</h1>

<div align="center">
  <a href="#guide-3"><img alt="Vue" src="https://img.shields.io/badge/Vue-6252ac?style=flat-square"></a>
  <a href="#guide-1"><img alt="产品图集" src="https://img.shields.io/badge/%E4%BA%A7%E5%93%81%E5%9B%BE%E9%9B%86-087c90?style=flat-square"></a>
  <a href="#guide-2"><img alt="媒体中心" src="https://img.shields.io/badge/%E5%AA%92%E4%BD%93%E4%B8%AD%E5%BF%83-7250bd?style=flat-square"></a>
</div>

<div align="center">

新版用独立路由串起**企业首页、产品图集和媒体中心**。可以直接打开一个产品分类，也可以按企业新闻或行业动态读到站内文章与外部报道。

</div>

<div align="center">

[**打开新版首页**](https://huahua-technophile.github.io/GuangDongXiangLong2/) · [浏览栏目](#从哪一页开始)<br>[项目说明](https://huahua-technophile.github.io/GuangDongXiangLong2/project-intro/) · [本地运行](#在本机运行) · [早期版本](https://github.com/HuaHua-Technophile/GuangdongXiangLong)

</div>

<div align="center">

<sub>首页与媒体中心均截自已部署站点。下面列出每个栏目的实页和对应源码。</sub>

</div>

<a name="从哪一页开始"></a>

<a name="guide-1"></a>

## 🧭 从哪一页开始

- **[首页](https://huahua-technophile.github.io/GuangDongXiangLong2/)**　逐屏读企业概览、产业与技术、新闻等内容。[Home.vue](src/views/Home.vue)
- **[产品列表](https://huahua-technophile.github.io/GuangDongXiangLong2/ProductList/)**　按产品类别浏览，在同组内切换图片。[ProductList.vue](src/views/ProductList.vue)
- **[研发创新](https://huahua-technophile.github.io/GuangDongXiangLong2/RDInnovation/)**　查看研发专题的配图和各屏内容。[RDInnovation.vue](src/views/RDInnovation.vue)
- **[媒体中心](https://huahua-technophile.github.io/GuangDongXiangLong2/MediaCenter/)**　先选企业新闻或行业动态，再从列表打开条目。[MediaCenter.vue](src/views/MediaCenter.vue) · [NewsCard.vue](src/components/NewsCard.vue)

<a name="选一个产品再回到媒体中心"></a>

<a name="guide-2"></a>

## 🗞️ 从产品到媒体中心

**一次浏览检验两种路由。** 产品图集在本页切换图片，媒体新闻则分别走站内详情和外部地址。

1. 在[产品列表](https://huahua-technophile.github.io/GuangDongXiangLong2/ProductList/)向下浏览一个类别。点开一张产品图，试着切换详情图片，关闭浮层，再回到列表。
2. 进入[媒体中心](https://huahua-technophile.github.io/GuangDongXiangLong2/MediaCenter/)，用页面底部的入口切换栏目。打开一条站内新闻，再返回列表点开一条带来源地址的报道，观察两个入口分别去往哪里。
3. 用一个新标签打开[首条站内详情](https://huahua-technophile.github.io/GuangDongXiangLong2/MediaCenter/1/)，再刷新一次。这条详情有专门生成的静态入口。

<div align="center">

[![媒体中心实拍，底部可见「企业新闻」与「行业动态」两个入口](https://cdn.jsdelivr.net/gh/HuaHua-Technophile/GuangDongXiangLong2@main/docs/showcase/media-center.webp)](https://huahua-technophile.github.io/GuangDongXiangLong2/MediaCenter/)

</div>

📰 图片来自已部署的媒体中心，可点图访问。新闻从列表打开，当前 Pages 部署只为 `/MediaCenter/1/` 生成了可以直达和刷新的新闻详情入口。

改产品内容时查 [ProductList.vue](src/views/ProductList.vue)。改媒体条目时，先从 [MediaCenter.vue](src/views/MediaCenter.vue) 查看列表读取的位置，再去 [NewsCard.vue](src/components/NewsCard.vue) 核对站内路由和外链判断。新增可直达的详情前，检查部署清单是否已有对应入口。

<a name="在本机运行"></a>

<a name="guide-3"></a>

## 🛠️ 在本机运行

准备 Git、Node.js 和 pnpm。现有 Pages 工作流使用 Node.js 20 和 pnpm 9。

~~~bash
git clone https://github.com/HuaHua-Technophile/GuangDongXiangLong2.git
cd GuangDongXiangLong2
pnpm install --no-frozen-lockfile
pnpm dev
~~~

浏览器打开 Vite 输出的本地地址。`pnpm build` 会先运行 `vue-tsc -b`，再生成站点。现有 Pages 工作流另外以 `pnpm exec vite build --base=/GuangDongXiangLong2/` 生成发布产物，再处理资源路径和选定路由的直接入口。

<a name="源码导航"></a>

## 🗂️ 源码导航

- [路由定义](src/router/router.ts) 使用 Vite 的 `BASE_URL`，并按需导入各页面。
- [逐屏浏览组件](src/components/VerticalParallaxSwiper.vue) 提供纵向浏览容器。
- [静态数据](src/data/) 包含企业内容和新闻。[关于我们菜单](src/data/AboutUs.json) 列出企业概况与企业荣誉两个入口。
- [图像素材](public/images/) 存放页面所用原图。
- [部署工作流](.github/workflows/deploy-pages.yml) 定义当前 GitHub Pages 的构建和路由入口生成。

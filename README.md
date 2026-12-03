# 广东香龙香料网站 · 新版前端

![广东香龙香料新版网站项目封面，右侧为已部署站点首页实拍](docs/showcase/banner.jpg)

新版前端把公司介绍、产业板块、产品列表和媒体中心整理为独立页面。首页可以逐屏浏览，产品页按类别分屏，每屏内还可以横向切换图片。媒体中心把站内新闻和外部报道放在两个栏目里。

[项目介绍](https://huahua-technophile.github.io/GuangDongXiangLong2/project-intro/) · [原站首页](https://huahua-technophile.github.io/GuangDongXiangLong2/) · [同品牌的另一版源码](https://github.com/HuaHua-Technophile/GuangdongXiangLong)

## 从哪一页开始

| 页面 | 可以看到什么 | 源码 |
| --- | --- | --- |
| [首页](https://huahua-technophile.github.io/GuangDongXiangLong2/) | 逐屏进入企业概览、产业与技术、新闻等内容 | [Home.vue](src/views/Home.vue) |
| [产品列表](https://huahua-technophile.github.io/GuangDongXiangLong2/ProductList/) | 产品类别分屏浏览，每组有独立的横向图集 | [ProductList.vue](src/views/ProductList.vue) |
| [研发创新](https://huahua-technophile.github.io/GuangDongXiangLong2/RDInnovation/) | 研发专题的页面编排与图文呈现 | [RDInnovation.vue](src/views/RDInnovation.vue) |
| [媒体中心](https://huahua-technophile.github.io/GuangDongXiangLong2/MediaCenter/) | 本地数据驱动的新闻列表，有编号的条目进入站内详情，带外链的条目跳至来源 | [MediaCenter.vue](src/views/MediaCenter.vue) · [NewsCard.vue](src/components/NewsCard.vue) |

## 在本机运行

需要 Git、Node.js 和 pnpm。现有 Pages 工作流使用 Node.js 20 和 pnpm 9。

```bash
git clone https://github.com/HuaHua-Technophile/GuangDongXiangLong2.git
cd GuangDongXiangLong2
pnpm install --no-frozen-lockfile
pnpm dev
```

浏览器打开 Vite 输出的本地地址。构建命令有两个用途：

- `pnpm build` 先运行 `vue-tsc -b`，再构建站点。
- 现有 Pages 工作流运行 `pnpm exec vite build --base=/GuangDongXiangLong2/`，随后处理资源路径，并给选定的站内路由生成可直接访问的入口。

 新闻可从媒体中心的列表打开。当前 Pages 工作流只为 `/MediaCenter/1/` 生成独立的新闻详情入口。

## 源码导航

- [路由定义](src/router/router.ts) 将各页面做成按需导入的路由，并使用 Vite 的 `BASE_URL`。
- [逐屏浏览组件](src/components/VerticalParallaxSwiper.vue) 定义纵向浏览容器。
- [静态数据](src/data/) 保存公司内容和新闻。[关于我们菜单](src/data/AboutUs.json) 列出企业概况与企业荣誉两个入口。
- [图像素材](public/images/) 保存页面使用的图像。
- [部署工作流](.github/workflows/deploy-pages.yml) 构建并发布当前 GitHub Pages。

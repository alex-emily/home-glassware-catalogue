# 家用玻璃工艺品样册技术说明 / Home Glassware Catalogue Technical Notes

本文档用于交接和维护家用玻璃工艺品样册项目，覆盖网页设计、产品数据、PDF 样册、发布方式和后续维护流程。

This document is for handoff and maintenance of the home glassware catalogue project. It covers the website design, product data, PDF catalogues, publishing setup, and update workflow.

## 1. 项目目标 / Project Goal

项目有两种交付形式：

- 网页版：用于内部浏览、快速搜索、选款、复制产品编号和导出选款清单。
- PDF 样册：用于发给客户，满足客户更习惯、更信任文档形式的使用场景。

核心业务判断：很多客户为了防范网络诈骗，不愿意打开陌生网站。因此，客户侧主要交付物应是 PDF 分册；网页版作为销售和内部人员的选款工具保留。

The project has two delivery formats:

- Website: for internal browsing, quick search, product selection, copying product codes, opening printable image selection sheets, and exporting selection lists.
- PDF catalogues: for customers who prefer a familiar document format instead of opening an unknown website.

Key business assumption: many customers avoid unknown websites because of fraud risk. Therefore, PDF volumes are the primary customer-facing handoff, while the website remains useful for sales and internal product selection.

## 2. 已发布网站 / Published Website

线上地址 / Live URL:

```text
https://alex-emily.github.io/home-glassware-catalogue/
```

GitHub 仓库 / GitHub repository:

```text
https://github.com/alex-emily/home-glassware-catalogue
```

GitHub Pages 配置：

- 仓库权限：公开
- 默认分支：`main`
- Pages 来源：`main` 分支根目录 `/`
- HTTPS：已强制开启
- 自定义域名：无
- 构建方式：GitHub Pages 静态托管

GitHub Pages configuration:

- Repository visibility: public
- Default branch: `main`
- Pages source: branch `main`, path `/`
- HTTPS: enforced
- Custom domain: none
- Build type: static GitHub Pages hosting

`.nojekyll` 文件需要保留，用来让 GitHub Pages 原样托管静态文件，不经过 Jekyll 处理。

The `.nojekyll` file should remain in place so GitHub Pages serves files exactly as provided without Jekyll processing.

## 3. 文件结构 / File Structure

网页核心文件 / Core website files:

```text
index.html
assets/products.js
assets/products/*.webp
.nojekyll
```

PDF 源文件和导出文件 / PDF source and export files:

```text
generate-pdf-catalogue.ps1
export-pdf-volumes.ps1
catalogue-volume-1.html
catalogue-volume-2.html
catalogue-volume-3.html
catalogue-volume-4.html
Home-Glassware-Catalogue-Vol-1.pdf
Home-Glassware-Catalogue-Vol-2.pdf
Home-Glassware-Catalogue-Vol-3.pdf
Home-Glassware-Catalogue-Vol-4.pdf
assets/pdf-products/*.webp
```

工作文件或参考文件，不是线上网站必需文件 / Working or reference files, not required for the published website:

```text
mqexfi8i-transparent-images.zip
index-brand-story.html
index-before-creative-direction.html
catalogue-print.html
Home-Glassware-Catalogue-2026.pdf
critique.json
*.artifact.json
```

发布到 GitHub Pages 的网站只需要：

```text
index.html
assets/products.js
assets/products/
.nojekyll
```

The GitHub Pages website only needs:

```text
index.html
assets/products.js
assets/products/
.nojekyll
```

## 4. 产品数据模型 / Product Data Model

产品数据文件 / Product data file:

```text
assets/products.js
```

该文件定义一个浏览器全局变量 / It defines one browser global variable:

```js
window.CATALOG_PRODUCTS = [
  {
    id: "M0011906",
    name: "Glassware M0011906",
    category: "All Products",
    image: "assets/products/M0011906.webp"
  }
];
```

当前数据集：

- 592 个产品
- `assets/products/` 中有 592 张 WebP 图片
- 产品编号 `id` 是稳定主键
- 当前所有产品分类均为 `All Products`
- 当前产品名称由编号生成，例如 `Glassware M0011906`
- 没有尺寸、价格、起订量、包装、交期等字段，因为这些资料尚未提供

Current dataset:

- 592 products
- 592 WebP images in `assets/products/`
- Product code `id` is the stable primary key
- Current category is `All Products` for every item
- Current product name is generated from the code, for example `Glassware M0011906`
- No dimensions, price, MOQ, packaging, or lead time are included because those details were not provided

不要根据图片猜测分类、尺寸或价格。只有拿到真实 Excel/CSV 或确认资料后再补充。

Do not infer categories, dimensions, or prices from images. Add them only from a real spreadsheet or confirmed source.

## 5. 网页设计决策 / Website Design Decisions

网页版不是营销官网，而是“快速选款工具”。

设计目标：

- 打开后直接进入产品浏览。
- 优先展示产品图片和产品编号。
- 避免让客户先阅读长篇品牌故事。
- 支持接近 600 款产品的数据规模。
- 避免一次性加载全部图片，降低页面卡顿。
- 让不习惯网站的客户也能快速搜索、看图和报编号。

The website is not a marketing homepage. It is a fast online sample selector.

Design goals:

- Open directly into product browsing.
- Prioritize product images and product codes.
- Avoid long brand storytelling before customers can see products.
- Support a near-600-product catalogue.
- Avoid loading all product images at once.
- Keep searching, previewing, and quoting product codes simple.

视觉系统：

- 冷白和浅中性色背景，适合透明玻璃产品。
- 深色文字，确保产品编号清晰可读。
- 控件和边框克制，避免电商促销感。
- 产品卡片高密度但以图片为主。
- 不使用装饰性渐变、虚构生活方式场景或未经确认的数据指标。

Visual system:

- Cold white and light neutral background for transparent glassware.
- Dark ink text for readable product codes.
- Restrained controls and borders.
- High-density product cards with image-first layout.
- No decorative gradients, fake lifestyle scenes, or unconfirmed metrics.

`index.html` 中的重要交互：

- 搜索产品编号、名称或分类。
- 初始显示 60 个产品。
- `Load more products` 分批加载更多产品。
- `Compact / comfortable` 视图模式保存到 localStorage。
- 已选产品保存到 localStorage。
- 产品预览弹窗支持上一款 / 下一款。
- 已选产品可复制编号、复制询价文本或导出 CSV。
- 已处理空搜索、图片加载、图片失败和未选择产品等状态。

Important interface behavior in `index.html`:

- Search product code, name, or category.
- Initial visible product count is 60.
- `Load more products` increases visible products in batches.
- `Compact / comfortable` view mode is saved in localStorage.
- Selected products are saved in localStorage.
- Product preview dialog supports previous and next browsing.
- 已选产品可打开为图片选款单，方便保存 PDF、截图或转发给客户确认。
- Selected products can be opened as a printable image selection sheet for PDF saving, screenshots, or customer confirmation.
- Selected products can be copied as codes, copied as enquiry text, or downloaded as CSV.
- Empty search, image loading, image failure, and no-selection states are handled.

浏览器存储键 / Browser storage keys:

```text
clearform:selected-products
clearform:view-mode
```

## 6. 网页实现细节 / Website Implementation Details

`index.html` 是一个纯静态前端应用：

- 无构建系统
- 无前端框架
- 无服务器 API
- 无外部 CDN 依赖
- 使用原生 HTML、CSS、JavaScript
- 通过 `<script src="assets/products.js"></script>` 加载产品数据

`index.html` is a self-contained static app:

- No build system
- No framework
- No server API
- No external CDN dependency
- Plain HTML, CSS, and JavaScript
- Product data loaded through `<script src="assets/products.js"></script>`

这让项目可以非常容易地部署到 GitHub Pages，也可以迁移到任何静态托管服务。更新产品时，只需要修改 `assets/products.js` 并添加或替换 `assets/products/` 中的图片。

This makes the site easy to host on GitHub Pages and easy to move to any static hosting provider. Product updates only require editing `assets/products.js` and adding or replacing image files under `assets/products/`.

## 7. 添加或更新产品 / Adding or Updating Products

推荐资料结构：

```text
images/
  M0011906.webp
  M0011929.webp
products.csv or products.xlsx
```

Preferred source structure:

```text
images/
  M0011906.webp
  M0011929.webp
products.csv or products.xlsx
```

最低字段要求：

```text
id,image
```

推荐字段：

```text
id,name,category,image,dimensions,color,material,moq,packaging,notes
```

Minimum required fields:

```text
id,image
```

Recommended fields:

```text
id,name,category,image,dimensions,color,material,moq,packaging,notes
```

当前网页只读取 `id`、`name`、`category` 和 `image`。如果未来加入尺寸、颜色、材料、价格等字段，需要同步修改 `index.html` 的渲染逻辑。

The current website only reads `id`, `name`, `category`, and `image`. If dimensions, color, material, price, or other fields are added later, `index.html` must be updated to render them.

图片建议：

- 使用 WebP 或优化后的 JPG。
- 文件名使用产品编号。
- 背景和裁切风格保持一致。
- 控制文件大小，保证网页加载速度。
- 单主图命名：`M0011906.webp`。
- 多图命名建议：`M0011906-01.webp`、`M0011906-02.webp`，但需要先扩展数据模型。

Image recommendations:

- Use WebP or optimized JPG.
- Use product code as filename.
- Keep background and crop style consistent.
- Keep file size modest for web loading.
- One main image per product: `M0011906.webp`.
- Multiple images per product: use a clear suffix convention such as `M0011906-01.webp`, but update the data model first.

更新后检查图片数量 / After updating, check image count:

```powershell
Get-ChildItem assets\products -File | Measure-Object
```

然后确认 `assets/products.js` 中每个 `image` 路径都存在。

Then confirm every `image` path in `assets/products.js` exists.

## 8. PDF 样册设计 / PDF Catalogue Design

PDF 与网页版是分开的，不是直接把网页截图或打印成 PDF。

PDF 面向客户转发和翻阅：

- 拆成 4 个分册，而不是一个超大总册。
- A4 横向页面。
- 英文文案。
- 每册独立封面。
- 每册包含选款说明页。
- 产品页以图片和编号为主。
- 不展示未经确认的尺寸、价格、起订量或包装信息。

PDFs are separate from the website. They are not screenshots or direct browser prints of `index.html`.

The PDF format is optimized for customer forwarding and browsing:

- Four separate volumes instead of one very large catalogue.
- A4 landscape pages.
- English copy.
- Separate cover page per volume.
- Selection guide page per volume.
- Product pages prioritize image and product code.
- No unconfirmed dimensions, prices, MOQ, or packaging details.

当前 PDF 分册参数：

- 4 个分册
- 每册 148 款
- 总计 592 款
- 每个产品页 8 款
- 每册 19 个产品页
- 每册共 21 页，包括封面和说明页

Current PDF split:

- 4 volumes
- 148 products per volume
- 592 products total
- 8 products per product page
- 19 product pages per volume
- 21 pages per volume including cover and guide

当前 PDF 文件：

```text
Home-Glassware-Catalogue-Vol-1.pdf
Home-Glassware-Catalogue-Vol-2.pdf
Home-Glassware-Catalogue-Vol-3.pdf
Home-Glassware-Catalogue-Vol-4.pdf
```

当前文件大小约为：

- Vol. 1: 10.65 MB
- Vol. 2: 8.75 MB
- Vol. 3: 8.94 MB
- Vol. 4: 11.14 MB

Approximate current sizes:

- Vol. 1: 10.65 MB
- Vol. 2: 8.75 MB
- Vol. 3: 8.94 MB
- Vol. 4: 11.14 MB

总册 `Home-Glassware-Catalogue-2026.pdf` 约 109 MB，不建议用于客户转发。

The combined PDF `Home-Glassware-Catalogue-2026.pdf` is about 109 MB and is not recommended for customer sharing.

## 9. PDF 生成脚本 / PDF Generation Scripts

`generate-pdf-catalogue.ps1` 的作用：

- 读取 `assets/products.js`
- 解析 `window.CATALOG_PRODUCTS`
- 按 `StartIndex` 和 `ProductCount` 选择产品范围
- 生成一个适合打印的 HTML 文件
- 可使用 `assets/pdf-products/` 中的轻量 PDF 图片

`generate-pdf-catalogue.ps1`:

- Reads `assets/products.js`
- Parses `window.CATALOG_PRODUCTS`
- Selects a product range using `StartIndex` and `ProductCount`
- Generates one print-ready HTML file
- Can use optimized PDF images from `assets/pdf-products/`

主要参数示例：

```powershell
.\generate-pdf-catalogue.ps1 `
  -OutputName catalogue-volume-1.html `
  -StartIndex 0 `
  -ProductCount 148 `
  -VolumeLabel "Volume 1 of 4" `
  -ImageDirectory "assets/pdf-products"
```

`export-pdf-volumes.ps1` 的作用：

- 调用 `generate-pdf-catalogue.ps1` 生成 4 个分册 HTML。
- 每册 148 款。
- 使用 Microsoft Edge headless 模式导出 PDF。

`export-pdf-volumes.ps1`:

- Calls `generate-pdf-catalogue.ps1` four times.
- Uses 148 products per volume.
- Exports each generated HTML file to PDF through Microsoft Edge headless mode.

默认浏览器路径 / Default browser path:

```text
C:\Program Files (x86)\Microsoft\Edge\Application\msedge.exe
```

导出命令 / Export command:

```powershell
.\export-pdf-volumes.ps1
```

如果 Edge 安装在其他位置：

```powershell
.\export-pdf-volumes.ps1 -BrowserPath "C:\Path\To\msedge.exe"
```

If Edge is installed elsewhere:

```powershell
.\export-pdf-volumes.ps1 -BrowserPath "C:\Path\To\msedge.exe"
```

脚本使用的重要导出参数：

```text
--headless
--disable-gpu
--no-pdf-header-footer
--run-all-compositor-stages-before-draw
--virtual-time-budget=12000
--print-to-pdf=...
```

Important export flags used by the script:

```text
--headless
--disable-gpu
--no-pdf-header-footer
--run-all-compositor-stages-before-draw
--virtual-time-budget=12000
--print-to-pdf=...
```

PDF 源 HTML 文件：

```text
catalogue-volume-1.html
catalogue-volume-2.html
catalogue-volume-3.html
catalogue-volume-4.html
```

PDF source HTML files:

```text
catalogue-volume-1.html
catalogue-volume-2.html
catalogue-volume-3.html
catalogue-volume-4.html
```

## 10. 发布流程 / Deployment Workflow

当前发布目标是 GitHub Pages。

常规更新流程：

```powershell
git status
git add index.html assets/products.js assets/products .nojekyll
git commit -m "Update catalogue website"
git push origin main
```

Current deployment target is GitHub Pages.

Typical update workflow:

```powershell
git status
git add index.html assets/products.js assets/products .nojekyll
git commit -m "Update catalogue website"
git push origin main
```

GitHub Pages 从 `main` 分支根目录发布。推送后等待 Pages 自动构建，再访问：

```text
https://alex-emily.github.io/home-glassware-catalogue/
```

GitHub Pages publishes from the repository root of `main`. After pushing, wait for GitHub Pages to rebuild, then check:

```text
https://alex-emily.github.io/home-glassware-catalogue/
```

查看仓库和 Pages 配置：

```powershell
gh repo view alex-emily/home-glassware-catalogue --json name,owner,visibility,url,defaultBranchRef
gh api repos/alex-emily/home-glassware-catalogue/pages
```

Check repository and Pages settings:

```powershell
gh repo view alex-emily/home-glassware-catalogue --json name,owner,visibility,url,defaultBranchRef
gh api repos/alex-emily/home-glassware-catalogue/pages
```

不要把内部文件提交到公开仓库，除非明确希望公开。尤其避免发布：

```text
mqexfi8i-transparent-images.zip
Home-Glassware-Catalogue-2026.pdf
index-brand-story.html
index-before-creative-direction.html
catalogue-print.html
critique.json
*.artifact.json
```

Do not commit large internal files unless they are intentionally meant to be public. In particular, avoid publishing:

```text
mqexfi8i-transparent-images.zip
Home-Glassware-Catalogue-2026.pdf
index-brand-story.html
index-before-creative-direction.html
catalogue-print.html
critique.json
*.artifact.json
```

PDF 可以直接发给客户；除非要做网站下载页，否则不需要放进 GitHub Pages 仓库。

PDF files can be shared directly with customers. They do not need to be part of the website repository unless there is a deliberate download page.

## 11. 验证清单 / Validation Checklist

发布网页前检查：

- `index.html` 无 JavaScript 语法错误。
- `assets/products.js` 定义了 `window.CATALOG_PRODUCTS`。
- 产品数量符合预期。
- 每个产品图片路径都存在。
- 已知产品编号可以搜索到。
- 加载更多功能正常。
- 产品预览弹窗可以打开，上一款 / 下一款正常。
- 选款刷新后仍保留。
- 复制询价文本正常。
- CSV 导出正常。
- 手机端布局可用。

Before publishing website changes:

- `index.html` loads without JavaScript syntax errors.
- `assets/products.js` defines `window.CATALOG_PRODUCTS`.
- Product count matches the expected number.
- Every product image path exists.
- Search works for a known product code.
- Load-more works.
- Product preview opens and previous / next work.
- Selection persists after refresh.
- Copy enquiry text works.
- CSV export downloads correctly.
- Mobile layout remains usable.

发送 PDF 前检查：

- 每个分册可以本地打开。
- 每册产品数量正确。
- 产品图片可见。
- 产品编号清晰可读。
- 页数符合预期。
- 文件大小适合发送渠道。
- PDF 不包含内部备注、浏览器页眉页脚或本地路径。

Before sending PDFs:

- Each volume opens locally.
- Product count per volume is correct.
- Product images are visible.
- Product codes are readable.
- Page count is expected.
- File size is acceptable for the sending channel.
- PDF does not include internal notes, browser headers, or local file paths.

常用本地检查命令 / Useful local checks:

```powershell
Get-ChildItem assets\products -File | Measure-Object
Get-ChildItem assets\pdf-products -File | Measure-Object
Get-Item Home-Glassware-Catalogue-Vol-*.pdf | Select-Object Name,Length
```

## 12. 已知限制 / Known Limitations

当前限制：

- 网页还没有真实产品分类。
- PDF 没有尺寸、价格、起订量、包装和材质字段。
- 产品名称目前由产品编号生成。
- 没有后端、数据统计、账号系统或在线询价提交接口。
- 客户选款只保存在访问者本机浏览器 localStorage。
- GitHub Pages 是公开托管，推送到公开仓库的内容都应视为公开资料。

Current limitations:

- The website does not currently have real product categories.
- PDFs do not include dimensions, pricing, MOQ, packaging, or material fields.
- Product names are currently generated from product codes.
- There is no backend, analytics, account system, or online enquiry submission API.
- Customer selections are stored only in the visitor's browser localStorage.
- GitHub Pages is public; anything committed and pushed to the public repository should be treated as public material.

## 13. 推荐下一步维护 / Recommended Next Maintenance Step

下一步最有价值的工作，是准备一份真实产品表，并用它重新生成 `assets/products.js`。

推荐表格字段：

```text
id,name,category,dimensions,color,material,moq,packaging,price_tier,notes,image
```

The highest-value next step is to prepare a real product spreadsheet and regenerate `assets/products.js` from it.

Recommended spreadsheet columns:

```text
id,name,category,dimensions,color,material,moq,packaging,price_tier,notes,image
```

有了真实分类后，网页可以增加分类筛选，PDF 也可以按更符合客户习惯的方式拆分，例如烛台、花瓶、碗、杯具、装饰器皿等。

Once real categories exist, the website can add category filters and the PDFs can be split into more meaningful customer-facing volumes such as candle holders, vases, bowls, cups, and decorative objects.

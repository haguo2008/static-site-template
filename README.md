# static-site-template

Tailbase 多品牌静态站**模板仓库**。通过 GitHub「Use this template」为每个品牌创建独立站点仓库，构建与发布逻辑由中央仓库 [static-workflows](https://github.com/haguo2008/static-workflows) 统一提供。

## 为一个新品牌创建站点

1. 本仓库页点 **Use this template → Create a new repository**
   - 命名：`<brand>-site`（如 `acme-site`）
   - Public（免费 Pages 要求；私有需 GitHub Pro）
2. 修改 `brand.json`：品牌名、站点域名、主站地址、联系人
3. 替换 `src/pages/` 与 `src/assets/` 为品牌设计稿
4. 仓库 Settings → Pages → Source 选 **GitHub Actions**
5. （可选）自定义域名：`CNAME.example` 重命名为 `CNAME` 并填写域名

## 目录结构

```
src/pages/*.html    桌面页面
src/pages/m-*.html  移动页面
src/assets/         CSS / JS / 图片
tools/build-static.mjs  本地构建 + 校验（与中央仓库 scripts/ 同步）
tools/publish.ps1       一键发布：构建 → 提交 → 推送
brand.json          品牌元数据
CNAME.example       自定义域名模板
.github/workflows/deploy.yml  一行调用中央工作流（勿改逻辑）
```

## 日常发布

```powershell
.\tools\publish.ps1 "feat: 更新首页"
# 或仅构建校验
node tools/build-static.mjs
```

## 构建校验项

- 必备页 `index.html` / `404.html`
- 禁止：`file://`、`dummyimage.com`、`href="#"`、Windows 绝对路径
- 本地 `src`/`href` 引用必须存在
- 移动页缺同名桌面页时警告

## 升级规则

- `tools/build-static.mjs` 与中央仓库 `scripts/build-static.mjs` 保持同步
- 工作流升级：`.github/workflows/deploy.yml` 中 `@v1` 改为新 tag（如 `@v2`）
- 本仓库需在 Settings 勾选 **Template repository**，才可作为模板使用

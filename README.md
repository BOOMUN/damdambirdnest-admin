# 啖啖燕窝运营后台（静态演示）

> **用途分类：静态演示** · **仓库：damdambirdnest-admin** · **交付：已构建的前端页面与静态资源**

用于展示啖啖燕窝运营后台界面，适合产品演示和静态网站托管。

## 仓库内容

| 路径 | 用途 |
| --- | --- |
| [index.html](index.html) | 页面入口，加载前端脚本 |
| [static/js/](static/js/) | 已构建的应用脚本及依赖 |
| [static/img/](static/img/) | 页面图片 |
| [static/fonts/](static/fonts/) | 字体资源 |
| [favicon.ico](favicon.ico)、[favicon.png](favicon.png) | 网站图标 |

当前仓库保存静态构建产物。二次开发需要对应的前端源工程及构建配置，业务接口与后端服务需按实际项目环境配置。

## 本地预览

需要 Git 和 Python 3。在选定的项目父目录运行：

```powershell
git clone https://github.com/BOOMUN/damdambirdnest-admin.git
cd damdambirdnest-admin
python -m http.server 8080 --directory ..
```

打开 <http://127.0.0.1:8080/damdambirdnest-admin/>。结束预览时，在终端按 Ctrl+C。

页面资源使用固定前缀 `/damdambirdnest-admin/`，本地预览和静态托管都应保留这个路径。直接双击 HTML 或只在站点根目录托管，可能导致资源加载失败。

## 项目定位

这个仓库用于界面演示。页面可见内容不代表生产后台、数据库或真实业务接口已经部署或验收。

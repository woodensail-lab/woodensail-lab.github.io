# woodensail-lab.github.io

lab 的展示站：一屏静态页，介绍项目并给出入口。无构建、无依赖。

## 发布

推送到 `main` 后由 `.github/workflows/deploy.yml` 直接发布（无构建步骤，只是把工作区打包成 Pages 产物）；首次运行会顺带开通 Pages，无需手动点设置。

## 结构

- `index.html` / `styles.css`：页面本体（颜色沿用工具站的 neutral + blue）
- `shots/`：工具站的真实截图（桌面、手机），`og.png` 为分享图
- 子路径 `/pdf-tool/` 由 `woodensail-lab/pdf-tool` 仓库的 Pages 项目页提供，两者同 origin

截图在 Windows Chrome 下抓取：WSL 内无中文字体，直接用 Windows 的字体栈才能得到与读者一致的渲染。

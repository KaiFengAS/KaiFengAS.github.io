# Kai Feng · Personal website

三个英文页面使用手写 HTML 和一份 CSS。Jekyll 只负责共用页头、页脚和链接。没有第三方主题、自定义插件、JavaScript 或在线字体。

## 发布到 GitHub Pages

把这个目录的**内容**作为发布分支的根目录。根目录应直接包含 `_config.yml`、`_layouts/`、`index.html` 和 `assets/`。不要混入旧站的 Gemfile、插件或部署工作流。

要保留现有的 `master`，可把源码包解压到独立的空文件夹，在这个文件夹中运行以下命令。最后一行会把新分支发布到 GitHub。

```sh
git init -b codex/homepage
git add .
git commit -m "Build Kai Feng's three-page academic site"
git remote add origin https://github.com/KaiFengAS/KaiFengAS.github.io.git
git push -u origin codex/homepage
```

1. 打开 [Settings → Pages](https://github.com/KaiFengAS/KaiFengAS.github.io/settings/pages)。
2. 在 **Source** 选择 **Deploy from a branch**，分支选 `codex/homepage`，目录选 `/(root)`，保存。
3. 等待仓库 **Actions** 中的 Pages 构建完成，检查[首页](https://kaifengas.github.io/)、[发表论文](https://kaifengas.github.io/publications/)、[研究项目](https://kaifengas.github.io/work-in-progress/)和 [CV](https://kaifengas.github.io/assets/pdf/Kai_Feng_CV.pdf)。

后续在同一目录中修改、提交并推送即可。详见 [GitHub Pages 发布源说明](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site)。

## 更新内容

| 内容 | 文件 |
| --- | --- |
| 简介、机构、联系方式 | `index.html` |
| 发表论文 | `publications.html` |
| 工作论文与在研项目 | `work-in-progress.html` |
| 导航、页脚和 CV 按钮 | `_layouts/default.html` |
| 高亮色、字体和响应式布局 | `assets/site.css` |
| 简历 | 替换 `assets/pdf/Kai_Feng_CV.pdf`。可编辑源文件在 `_cv/Kai_Feng_CV.tex`，不会进入生成的网站。 |

简历内含工作论文链接，请保持 `assets/pdf/JMP_Kai_November.pdf` 的文件名和大小写不变。

在已装 Jekyll 的环境中，进入本目录运行 `jekyll serve --safe`，访问 `http://127.0.0.1:4000/`。发布到个人域名根路径时，保持 `baseurl: ""`。

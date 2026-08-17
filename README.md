# zero713.github.io

我的个人主页，托管在 GitHub Pages：https://zero713.github.io

模板基于 [Yixin0313/personal-homepage-template](https://github.com/Yixin0313/personal-homepage-template)（MIT 许可）改造。

## 怎么改内容

所有内容都在 `contents/` 文件夹里，改完保存后推送即可：

| 文件 | 作用 |
| --- | --- |
| `contents/config.yml` | 站点名字、顶部标语、副标题、版权信息 |
| `contents/home.md` | 自我介绍、联系方式、教育经历、兴趣方向 |
| `contents/experience.md` | 实习/工作经历 |
| `contents/publications.md` | 项目/作品/论文 |
| `contents/awards.md` | 荣誉奖项 |

文件里都留了 `TODO` 注释，照着改就行（注释不会显示在网页上）。

## 怎么换照片和背景

- 头像：替换 `static/assets/img/photo.png`（目前是占位图）
- 顶部背景：替换 `static/assets/img/background.jpeg`

## 怎么改配色

编辑 `static/css/main.css` 顶部的 `--h-title-color`。

## 推送更新

```bash
git add .
git commit -m "更新主页内容"
git push
```

约 1-2 分钟后 https://zero713.github.io 自动更新。

## 说明

- 全站静态文件，无需构建，所有 JS/CSS/字体均已本地化，国内访问无 CDN 依赖
- 支持 Markdown 写作与 LaTeX 公式（本地 MathJax）
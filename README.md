# zero713.github.io

我的个人主页，使用 GitHub Pages 托管，访问地址：

https://zero713.github.io

## 如何修改内容

1. 打开 `index.html`，里面所有 `TODO` 注释的位置都可以改成你自己的内容
2. 想改配色，只需要编辑 `style.css` 最上方的 `:root` 变量
3. 修改完成后：

```bash
git add .
git commit -m "更新主页内容"
git push
```

推送后约 1-2 分钟，GitHub Pages 会自动重新发布。

## 目录说明

- `index.html` — 页面结构（内容都改这里）
- `style.css` — 样式（配色、字体、间距）
- 放头像/照片：直接把图片文件放进仓库，然后在 index.html 里引用
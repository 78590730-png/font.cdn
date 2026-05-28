# JINGDONG LangZhengTi 2 CDN

This folder is ready to publish through GitHub + jsDelivr.

## Files

- `JINGDONGLangZhengTi2-Regular.ttf`
- `font.css`

## Publish To GitHub

Create a public GitHub repository, then run these commands from the workspace root:

```bash
git remote add origin https://github.com/YOUR_GITHUB_USERNAME/YOUR_REPO_NAME.git
git add fonts/JINGDONGLangZhengTi2-Regular.ttf fonts/font.css fonts/README.md
git commit -m "Add JINGDONG LangZhengTi font CDN files"
git branch -M main
git push -u origin main
```

## jsDelivr Links

Replace `YOUR_GITHUB_USERNAME` and `YOUR_REPO_NAME`.

Font file:

```text
https://cdn.jsdelivr.net/gh/YOUR_GITHUB_USERNAME/YOUR_REPO_NAME@main/fonts/JINGDONGLangZhengTi2-Regular.ttf
```

CSS file:

```text
https://cdn.jsdelivr.net/gh/YOUR_GITHUB_USERNAME/YOUR_REPO_NAME@main/fonts/font.css
```

For production, pin a release tag instead of `main`, for example:

```text
https://cdn.jsdelivr.net/gh/YOUR_GITHUB_USERNAME/YOUR_REPO_NAME@v1.0.0/fonts/font.css
```

## Usage

```html
<link rel="stylesheet" href="https://cdn.jsdelivr.net/gh/YOUR_GITHUB_USERNAME/YOUR_REPO_NAME@main/fonts/font.css">
```

```css
body {
  font-family: "JINGDONG LangZhengTi 2", sans-serif;
}
```

## License Note

Only publish this font publicly if you have the right to redistribute it.


# Mayumi Romina Higa — personal website

A bilingual (English / Spanish) personal website built with Jekyll and GitHub Pages.

## 1. Create the GitHub repository

Create a **public** repository named exactly:

`YOUR-USERNAME.github.io`

Replace `YOUR-USERNAME` with your GitHub username.

## 2. Upload the site files

Download and unzip this starter package. Upload the contents of the `mayumi-personal-website` folder to the root of your new repository. Make sure `.github/workflows/pages.yml` is included.

You can upload files using **Add file → Upload files** on GitHub, or use GitHub Desktop.

## 3. Set the site URL

Open `_config.yml` and replace:

`https://YOUR-USERNAME.github.io`

with your actual GitHub Pages address. Keep `baseurl: ""` for a user site named `YOUR-USERNAME.github.io`.

## 4. Enable GitHub Pages

In your repository, open **Settings → Pages**. Under **Build and deployment**, choose **GitHub Actions** as the source.

The included workflow builds and deploys the Jekyll site whenever you push to the `main` branch. Check the **Actions** tab if deployment fails.

## 5. Personalise the content

- Edit `about.md` and `es/sobre-mi.md`.
- Edit the project examples in `_projects/` or replace them with your own project files.
- Add photographs to `assets/images/` and use them in project pages.
- Add your CV PDFs to `assets/documents/`.
- Replace the example email address in `contact.md` and `es/contacto.md`.
- Update the English and Spanish pages separately.

## 6. Publish a blog post

Create a Markdown file in `_posts/` using this filename pattern:

`2026-12-14-title-of-your-post.md`

Add front matter at the top:

```yaml
---
layout: post
title: "Your article title"
lang: en
category: "FILM PRESERVATION"
---
```

Write the article below the second `---`. For Spanish posts, use `lang: es` and place the post in the same `_posts` folder. The English and Spanish Writing pages filter posts by language.

The `_drafts/` folder contains examples that are not published. Move a draft into `_posts/` and rename it with the date prefix when it is ready.

## 7. Language switch

The header includes EN / ES navigation. The first version uses separate English and Spanish page URLs. When you add a new page, remember to add its counterpart and update the links in `_includes/header.html` if needed.

## Notes

- GitHub Pages sites are public. Do not upload confidential collection records, personal data, restricted images or material you do not have permission to publish.
- The project image panels are CSS illustrations until you add your own authorised photographs.
- Google Fonts are loaded from Google Fonts; if you prefer no external requests, remove the `@import` line in `assets/css/style.css` and the site will fall back to system fonts.

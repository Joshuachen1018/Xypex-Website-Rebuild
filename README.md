# 寶鴻防水防熱材料 — Website

Static site, hosted on GitHub Pages at https://xypex-home.com.

## Editing content (staff)

Content is edited in Pages CMS: https://app.pagescms.org
- 工程實績 → content/projects.json
- 最新消息 → content/news.json
- 知識專欄 → content/articles.json
- Uploaded photos go to assets/projects/

Settings for the editor are in `.pages.yml`.

## Updating the design

When replacing site files, do NOT overwrite the `content/` folder or
`assets/projects/` — they hold the staff's edits. Keep `.nojekyll`,
`.pages.yml` and `CNAME`.

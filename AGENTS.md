# blog

The source of https://www.nagopy.com/, a static site made with Astro. This file holds what is easy to get wrong. The structure and the npm commands are in README.md and `package.json`.

## Rules

- **Merging to `main` publishes the site at once.** Leave even a small fix as a pull request.
- **`src/pages/privacy-policy.md` is the privacy policy of apps on Google Play.** It has to match what the apps do now. Change it only for a real change in an app, update its `updatedDate`, and say in the pull request which app needs it and when it may go live. It is in Japanese only.
- **Articles are the words of their author.** Do not make up opinions, feelings or experiences, and check numbers and dates against a source. Follow the tone of the existing articles. In an existing article, change only what was asked.
- **Every file in `public/` is published as it is**, also when no page links to it.

## Good to know

- An article is a Markdown file in `src/content/blog/<year>/<month>/<day>/`, and its path is its URL. Do not move a published one. `src/content.config.ts` defines the frontmatter: `title`, `description` and `pubDate` are required.
- Pictures for the top of an article are in `src/images/categories/`. Use one that fits. Other pictures go next to the article.
- `.astro`, TypeScript and CSS files are indented with tabs.

## Check your work

Node.js 22.

```sh
npm ci
npm run build
npx textlint <the article you changed>
```

The build also checks the frontmatter. There are no unit tests. textlint looks only for mistakes, such as a repeated word, an unclosed bracket or a misspelled name (`prh.yml`), so fix what it finds. It does not check style: keep the voice of the author. When the layout or CSS changes, look at the affected pages with `npm run preview`, wide and narrow.

## Commits and pull requests

Commit subjects are short English imperatives. In the pull request, say which pages change, what you checked and what you did not. Add pictures from before and after when the layout changes.

## Code Review Rules

- **Things that must not be public.** Flag credentials and personal data, also inside pictures.
- **Wrong promises.** Flag a change to the privacy policy that says less than an app does, or that removes an app which is still on Google Play.
- **Broken links.** Flag a published article that is moved or renamed without a redirect.

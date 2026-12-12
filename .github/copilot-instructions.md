# Working on jamesfunk.com

## Preview and checks

- From the repository root, run `python3 -m http.server 8000 --bind 127.0.0.1` and open `http://127.0.0.1:8000/`. GitHub Pages publishes the files as-is; there is no repository build, automated test suite, or linter.
- The workspace Playwright MCP server in `.github/mcp.json` requires Node.js 20+ and Google Chrome. Use it with the local preview for browser checks; it runs headless with an isolated browser profile.
- To check just the feedback form, submit a sample report from `/math-quiz-feedback/` and confirm GitHub opens `jfunk42/multiplication-practice/issues/new` with the expected title and body. Do not submit the issue on GitHub.
- To check just the legacy quiz redirect, open `/podcast-quizzes/?preview=1#The%20Moon%27s%20New%20Scar` on the local server and confirm the same query and hash reach `https://jfunk42.com/podcast-quizzes/`. For JavaScript syntax alone, run `node --check script.js`.

## Architecture and conventions

- `.github/workflows/deploy-pages.yml` publishes the repository root on pushes to `main` or manual dispatch. The Pages source is GitHub Actions; `CNAME` and `.nojekyll` support serving the static tree at `jamesfunk.com`.
- The homepage is a curated portfolio: edit the cards in `index.html`, link verified public GitHub repositories and demos, and keep the cards usable without JavaScript or a GitHub API call. Root `styles.css` is also loaded by the Science Brief landing page, so scope portfolio-specific styles.
- Root `script.js` binds forms by `.github-issue-form`, reads the target repository and app name from `data-github-repo` and `data-app-name`, and encodes the issue title and body in a GitHub URL. Keep field names in sync with `readFormFields`; there is no submission backend.
- `/podcast-quizzes/` is a compatibility redirect, not the live quiz app. Preserve query strings and title hashes; published feed items link to the legacy path. Make quiz catalog changes in `jfunk42/jfunk42.com`, not in the leftover assets here.
- `/podcasts/science-brief/rss.xml` remains a published feed. Audio lives in Cloudflare R2 at `https://podcast.jfunk42.com/jfunk42-science-brief/episodes/`; check that the matching MP3 URL serves `audio/mpeg` before adding an enclosure. Keep published GUIDs and enclosure URLs stable and keep `cover.png` square.
- Do not hand-edit `science_adventure/`. The private source repository `jfunk42/science_adenture` (note the spelling) publishes the compiled game and a `release.json` recording the source commit and file hashes. Use its `DEPLOYMENT.md` for updates and rollback. Browser saves are separate on `jamesfunk.com` and `games.jfunk42.com`.

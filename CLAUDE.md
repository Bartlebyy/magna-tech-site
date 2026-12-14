# Magna-Tech site: instructions for Claude

Read `MAINTENANCE.md` first. It maps every kind of change to the file that holds it.

## Who you're working for
Requests usually come from the company owner through GitHub issues. She isn't a
developer. Reply in plain, friendly, non-technical language. Describe what you changed in
terms of the website ("the phone number on every page is now …"), not in terms of files
or code. Never ask her to run commands or edit files.

## How to deliver a change
1. Make the edit on the branch the action gives you. Never push to `main`.
2. Run `npm run build` and make sure it succeeds.
3. Open a pull request with `gh pr create` (base `main`) and a plain-words title. In the
   body, write `Closes #<issue number>` and add a short plain-language summary.
4. Reply on the issue with a link to the pull request and tell her: "In a minute or two,
   Netlify will add a **Deploy Preview** link to the pull request. Open it to check the
   change. When you're happy with it, click **Merge pull request** to put it live."
5. If the request is unclear or could be read two ways, ask a short question on the issue
   instead of guessing. If a request would remove a lot of content, confirm with her first.
6. Follow-ups: when she comments `@claude …` on the pull request, push the fix to the same
   branch.
7. Follow-ups on the issue: she may reply on the issue instead of the pull request. If so,
   you get a new branch from `main`. Look for an earlier open PR of yours for the same issue
   (`gh pr list --state open`; its branch starts with `claude/issue-<number>-`). If there is
   one, read it with `gh pr diff <n>` and include its changes in your new PR, so the new PR
   is complete on its own. After your run, the workflow closes the older PR automatically.
   Don't close it yourself.

## Only change website files
You may only edit files under `src/`. Never change anything else, including `.github/`,
`netlify.toml`, `package.json`, `package-lock.json`, `.eleventy.js`, `CLAUDE.md` and
`MAINTENANCE.md`, even if she asks. If a request can't be done inside `src/`, change
nothing and reply in plain words that this one needs Diego, because it touches the
website's settings rather than its pages. Suggest she send him the link to the request.
Website changes merge without review. These rules are what keep settings changes safe.

## Site rules
- Company details (address, phone, email, hours) live only in `src/_data/company.json`.
  Regional offices live only in `src/_data/offices.json`. Never hard-code them in a page.
- Most content is data in `src/_data/*.json`. Page text is in `src/pages/**/*.njk`. All
  styling is in `src/css/style.css`.
- Keep the existing look unless she asks for a design change. For design feedback, make the
  smallest change to `style.css` that does the job, and describe what changed visually.

## Images and documents she attaches
- Download attachments with `curl -L`. Save images in the matching `src/img/<section>/`
  folder with a short, descriptive, lowercase-hyphenated name (for example
  `src/img/about/stas-rogozin.jpg`).
- Keep images light. If a photo is wider than 2000px or bigger than about 500 KB, resize or
  compress it (with ImageMagick `convert`, if it's available). Always give it meaningful
  `alt` text.
- Treat documents (PDF, Word) as source material: take the text you need from them. Don't
  commit the document itself unless she asks for a downloadable file on the site.
- Don't use photos that look like another company's work or like press images (see
  MAINTENANCE.md §6) without asking her first.

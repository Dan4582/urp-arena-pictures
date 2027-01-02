# pennysarena.com

This folder is the website. Anything pushed to `main` in here goes live on https://pennysarena.com by itself, usually within two minutes. Changes in other folders of this repository don't touch the website.

**Look at it first.** Push to a branch instead of `main` (a name without a slash, such as `new-rules`) and open `https://pennysarena.com/preview/new-rules/`. Visitors don't see it. Merge the branch into `main` when it's right.

**Put an old version back.** Revert the commit on `main`. The website follows it the same way.

**Good to know**

- The page is `index.html`, with its styles and script inside. If it's missing or cut off at the end, the website stays on the last good version.
- Pictures, fonts and videos sit next to it. A new file needs no extra step, just link to it by its name.
- If you replace a picture and keep its name, change the `?v=` behind it in `index.html`. Otherwise people who were just on the page can see the old one for up to an hour.
- The names and kills on the podium are filled in when the page is opened. The ones written in `index.html` only show if that ever stops working, so changing them there does nothing.
- This repository is public. Don't put keys, passwords or unreleased things in it.

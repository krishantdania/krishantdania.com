# krishantdania.com

Almost everything is in one file: **`index.html`**. Change that file and the site changes.
Your writing lives in the **`_posts`** folder (see "How to add writing" below).
Live at https://krishantdania.com, usually about a minute after you save.

## How to add writing

Each piece of writing is one small text file in the **`_posts`** folder. The Writing page
lists them automatically, newest first. You never edit `index.html` for this.

1. Go to https://github.com/krishantdania/krishantdania.com/tree/main/_posts
2. Click **Add file → Create new file**.
3. Name the file with the date, then a short title, joined by hyphens, ending in `.md`:
   `2026-12-21-bail-reform-in-louisiana.md`
   (The date decides the order on the Writing page. The words become the web address.)
4. Paste the template from [`_drafts/TEMPLATE.md`](_drafts/TEMPLATE.md) and fill it in.
5. Click **Commit changes**. About a minute later it's on the Writing page.

**Three kinds of writing, one template:**

- **A piece you're publishing on your own site.** Fill in `title`, delete the `publication`
  and `link` lines, and write the piece below the second `---` line.
- **A piece published somewhere else** (a journal, a blog, a newspaper). Fill in `title`,
  `publication` and `link` (the article's web address), and delete everything below the
  second `---`. The Writing list links straight to it.
- **A PDF** (a brief, a paper). First upload the PDF: open the **`files`** folder, click
  **Add file → Upload files**, and drop it in. Then create the post as above with
  `link: /files/the-file-name.pdf`.

A finished file looks like this:

```
---
layout: post
title: Why First Appearances Matter
---

The first time a client sees a judge is often...

Second paragraph here.
```

**Formatting inside a piece:** blank line between paragraphs; `*italics*`; `**bold**`;
`> quotation`; `[link text](https://example.com)`; `## Subheading`.

**To edit or remove a piece,** open it in `_posts` and use the pencil (edit) or the
`...` menu → **Delete file**.

**Don't put anything in `_drafts`** you want on the site. GitHub never publishes that folder,
so it's a safe place for the template and for unfinished pieces.

If a piece doesn't appear after a few minutes, the top of the file is the usual cause:
check that the two `---` lines are there and that the title line looks like `title: Some Title`.
If the title has a colon in it, wrap it in quotes: `title: "Bail: A Primer"`.
You can see build errors under the repo's **Actions** tab.

## How to edit (in your browser, no software needed)

1. Go to https://github.com/krishantdania/krishantdania.com and click **`index.html`**.
2. Click the **pencil icon** (top right of the file) to edit.
3. Change the text. Use **Ctrl+F** to find what you're looking for.
4. Click **Commit changes…** (green button), write a short note like "Update contact", and click **Commit changes** again.
5. Wait a minute, then refresh krishantdania.com. (If you see the old version, hold Shift and click Refresh.)

This works on your phone too, in the browser.

## How the file is laid out

Each page of the site is a block that starts with a comment banner like this:

```html
<!-- ============ EXPERIENCE ============ -->
<section id="experience" hidden>
```

Find the banner, and edit the text below it. Only change the words **between** the tags;
leave the parts in `< >` alone.

| Tag | What it is |
|---|---|
| `<h2>…</h2>` | Page heading |
| `<h3>…</h3>` | Sub-heading (an employer or school) |
| `<p class="meta">…</p>` | The italic line under it (role, dates, place) |
| `<p>…</p>` | A paragraph |
| `<li>…</li>` | One bullet point |
| `<a href="https://…">text</a>` | A link |
| `&amp;` | Writes an ampersand (&) |

## How to add favorites

**The Favorites page is hidden for now.** To show it, open `index.html` and change
`show_favorites: false` to `show_favorites: true` near the top. Change it back to hide it again.

1. Open `index.html`, click the pencil, and use Ctrl+F to find `FAVORITES`.
2. Under "Best Books of 2026" or "Best Movies of 2026", replace `<li>Coming soon</li>`
   with one line per favorite:

```html
<li><i>Title</i>, Author or Director. A sentence on why, if you like.</li>
```

3. Click **Commit changes**.

**Next year:** copy a heading and its list (from `<h3>` to `</ul>`), paste it above the 2026 ones,
and change the year.

## Common changes

**Change a sentence.** Just retype it between the tags.

**Add a bullet.** Copy a whole line like `<li>Some text.</li>`, paste it on the next line, change the text.

**Add a job.** Copy one whole job (from its `<h3>` down to its closing `</ul>`), paste it where you want it, and change the words. Newest job goes first.

**Add a link to another website.**
```html
<a href="https://www.linkedin.com/in/your-name">LinkedIn</a>
```

**Add an email link.**
```html
<a href="mailto:you@example.com">you@example.com</a>
```

**Add a new page** (for example, "Publications"). Three steps:
1. In the HOME PAGE LINKS block, add a line: `<li><a href="#publications">Publications</a></li>`
2. Copy the whole CONTACT block (from `<section` to `</section>`), paste it below, and change `id="contact"` to `id="publications"`, then change the heading and text.
3. Near the bottom of the file, add the new name to this list:
   `const ids = ['home','about','experience','education','writing','favorites','contact','publications'];`

**Remove a page.** Do those three steps in reverse: delete its link, its block, and its name from the list.

## If something breaks

Every save is kept. Go to the repo, click **Commits** (the clock icon near the top), find the last good version,
and click **`<>`** to browse it. To roll back, open `index.html` from that version, copy everything,
and paste it over the current file. Or just ask Claude to undo the last change.

## Things not to put on the site

The site and this repo are public. Leave off your home address and phone number.

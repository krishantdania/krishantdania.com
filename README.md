# krishantdania.com

The whole website is one file: **`index.html`**. Change that file and the site changes.
Live at https://krishantdania.com, usually about a minute after you save.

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
   `const ids = ['home','about','experience','education','contact','publications'];`

**Remove a page.** Do those three steps in reverse: delete its link, its block, and its name from the list.

## If something breaks

Every save is kept. Go to the repo, click **Commits** (the clock icon near the top), find the last good version,
and click **`<>`** to browse it. To roll back, open `index.html` from that version, copy everything,
and paste it over the current file. Or just ask Claude to undo the last change.

## Things not to put on the site

The site and this repo are public. Leave off your home address and phone number.

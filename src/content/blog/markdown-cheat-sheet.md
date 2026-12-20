---
title: Markdown cheat sheet
summary: Every style and format you can use in a post, with the source and the result side by side.
date: 2026-12-19
status: shipped
tags: [reference, writing]
---

This page is a reference for writing posts. Each section shows the **source** you type inside a code block, then the **result** as it renders on the site.

To see it rendered, drop this file into `src/content/projects/`. When you're done with it, delete the file. The block of settings above (between the `---` lines) is the page's frontmatter, covered first below.

## Frontmatter

Every post starts with a block of settings between two `---` lines. On this site it looks like this:

```md
---
title: My post title
summary: One line shown on the card.
date: 2026-12-19
status: active
tags: [fpv, electronics]
repo: https://github.com/you/your-repo
---
```

`title`, `summary`, `date`, and `status` are required. `tags` and `repo` are optional. The title is shown as the page's main heading automatically, so don't repeat it as a `#` heading in the body.

## Headings

Start your sections at `##`, because the post title already uses the top level.

```md
## Section
### Subsection
#### Smaller subsection
##### Smaller still
###### Smallest
```

Each heading gets its own web address automatically, made from its text in lowercase with dashes. A heading called `Build log` can be linked to as `#build-log`.

## Paragraphs and line breaks

A blank line starts a new paragraph. A single line break inside a paragraph is ignored.

```md
This is the first paragraph.

This is the second paragraph.

To force a line break without a new paragraph,
end the line with a backslash\
or use an HTML break<br>
like these.
```

This is the first paragraph.

This is the second paragraph.

To force a line break without a new paragraph,
end the line with a backslash\
or use an HTML break<br>
like these.

## Emphasis

```md
*italic* or _italic_
**bold** or __bold__
***bold and italic***
~~strikethrough~~
`inline code`
```

*italic* or _italic_
**bold** or __bold__
***bold and italic***
~~strikethrough~~
`inline code`

You can combine them: **bold with `code` inside**, or *italic with a [link](https://astro.build)*.

## Links

```md
[Inline link](https://astro.build)
[Link with a hover title](https://astro.build "Astro's website")
[Link to another page on this site](/projects/)
[Jump to a heading on this page](#tables)
<https://astro.build>
https://astro.build

[Reference-style link][astro]

[astro]: https://astro.build
```

[Inline link](https://astro.build)
[Link with a hover title](https://astro.build "Astro's website")
[Link to another page on this site](/projects/)
[Jump to a heading on this page](#tables)
<https://astro.build>
https://astro.build

[Reference-style link][astro]

[astro]: https://astro.build

Reference-style links keep long URLs out of your sentences. The definition line can go anywhere in the file, and it doesn't show in the result.

## Images

Put image files in the `public/img/` folder. Then refer to them starting with `/img/`.

```md
![Describe the image here](/img/photo.jpg)
![With a hover title](/img/photo.jpg "A hover title")
[![Image that links somewhere](/img/photo.jpg)](https://example.com)
```

Live example, using the site's icon:

![A small cassette icon](/favicon.svg)

The text in the square brackets is the alt text. It's read aloud by screen readers and shown if the image fails to load, so describe what's in the picture.

## Lists

```md
- Unordered item
- Another item
  - Nested item (indent two spaces)
  - Another nested item
    - Nested again

1. First step
2. Second step
   1. Sub-step
   2. Another sub-step
3. Third step

* Asterisks also work
+ And so do plus signs
```

- Unordered item
- Another item
  - Nested item (indent two spaces)
  - Another nested item
    - Nested again

1. First step
2. Second step
   1. Sub-step
   2. Another sub-step
3. Third step

The numbers you type don't matter. `1.` `1.` `1.` still renders as 1, 2, 3, and the first number sets where counting starts.

### Task lists

```md
- [x] Designed the board
- [x] Ordered the parts
- [ ] Solder everything
- [ ] Write the blog post
```

- [x] Designed the board
- [x] Ordered the parts
- [ ] Solder everything
- [ ] Write the blog post

### Lists with paragraphs or code inside

Indent the extra content to line up with the text of the list item:

````md
1. Flash the firmware.

   Make sure the board is in bootloader mode first.

2. Run this command:

   ```bash
   make flash
   ```

3. Reboot.
````

1. Flash the firmware.

   Make sure the board is in bootloader mode first.

2. Run this command:

   ```bash
   make flash
   ```

3. Reboot.

## Blockquotes

```md
> A single quoted paragraph.

> Quotes can have several paragraphs.
>
> > And they can be nested.
>
> - They can contain lists
> - and **other formatting**
```

> A single quoted paragraph.

> Quotes can have several paragraphs.
>
> > And they can be nested.
>
> - They can contain lists
> - and **other formatting**

## Code

### Inline code

Use backticks around `anything that should show exactly as typed`. To show a backtick inside, wrap it in double backticks: ``use `this` syntax``.

### Code blocks

Put three backticks above and below, and name the language right after the opening ones to get colored syntax highlighting.

````md
```python
def blink(pin, times=3):
    for _ in range(times):
        pin.toggle()
```
````

```python
def blink(pin, times=3):
    for _ in range(times):
        pin.toggle()
```

```c
// C and C++
void setup(void) {
  pinMode(LED_BUILTIN, OUTPUT);
}
```

```js
// JavaScript
const sum = (a, b) => a + b;
```

```bash
# shell commands
npm install
npm run dev
```

```json
{ "name": "my-project", "version": "1.0.0" }
```

Common language names include `python`, `c`, `cpp`, `js`, `ts`, `html`, `css`, `bash`, `powershell`, `json`, `yaml`, `lua`, `rust`, `java`, `csharp`, `diff`, and `md`. A block with no language name still works, it's just plain.

### Showing changes with diff

````md
```diff
- old line that was removed
+ new line that was added
  unchanged line
```
````

```diff
- old line that was removed
+ new line that was added
  unchanged line
```

### Showing Markdown itself

To show Markdown examples like the ones on this page, use **four** backticks on the outside so the three inside don't end the block.

### Indented code

Indenting a line by four spaces also makes a code block, but fenced blocks are easier and let you pick a language.

## Tables

```md
| Part         | Quantity | Cost   |
| :----------- | :------: | -----: |
| Flight board |    1     | $42.00 |
| Motors       |    4     | $9.50  |
| Frame        |    1     | $18.00 |
```

| Part         | Quantity | Cost   |
| :----------- | :------: | -----: |
| Flight board |    1     | $42.00 |
| Motors       |    4     | $9.50  |
| Frame        |    1     | $18.00 |

The colons in the divider row control alignment: `:---` is left, `:---:` is centered, and `---:` is right. The columns don't need to line up in your source. It only looks tidier. To put a pipe character inside a cell, write `\|`. Cells can hold bold, italics, code, and links, but not paragraphs or lists.

## Horizontal rules

Three or more dashes, asterisks, or underscores on a line by themselves draw a divider. Leave a blank line above a `---` rule so it isn't mistaken for a heading.

```md
---
```

---

## Footnotes

```md
Here is a claim that needs a source.[^1] And here is a note with a name.[^battery]

[^1]: The footnote text appears at the bottom of the page.
[^battery]: Footnote names can be words. Only the order matters for numbering.
```

Here is a claim that needs a source.[^1] And here is a note with a name.[^battery]

The footnotes themselves collect at the very bottom of the page, no matter where you wrote them.

## Escaping special characters

If you want a symbol to show literally instead of being treated as formatting, put a backslash before it.

```md
\*not italic\*
\# not a heading
1\. not a list
\[not a link\]
```

\*not italic\*
\# not a heading
1\. not a list
\[not a link\]

You can escape any of these: `` \ ` * _ { } [ ] ( ) # + - . ! | ``

## Comments

Text inside an HTML comment doesn't show up on the page, which is handy for notes to yourself:

```md
<!-- TODO: add photos of the finished board -->
```

<!-- TODO: add photos of the finished board -->

The line above is a comment, and you can't see it on the page.

## Using HTML inside Markdown

When Markdown can't do something, you can write HTML directly. Leave a blank line before and after an HTML block, and don't indent it by four or more spaces.

### Collapsible sections

```html
<details>
<summary>Click to see the full parts list</summary>

- Item one
- Item two

</details>
```

<details>
<summary>Click to see the full parts list</summary>

- Item one
- Item two

</details>

The blank lines inside the block let Markdown formatting (like the list) still work.

### Keyboard keys, highlights, and small text

```html
Press <kbd>Ctrl</kbd> + <kbd>C</kbd> to copy.
This is <mark>highlighted</mark> text.
Water is H<sub>2</sub>O and E = mc<sup>2</sup>.
<small>Small print for fine details.</small>
<abbr title="Printed Circuit Board">PCB</abbr>
```

Press <kbd>Ctrl</kbd> + <kbd>C</kbd> to copy.
This is <mark>highlighted</mark> text.
Water is H<sub>2</sub>O and E = mc<sup>2</sup>.
<small>Small print for fine details.</small>
<abbr title="Printed Circuit Board">PCB</abbr>

### Image with a caption

```html
<figure>
  <img src="/img/photo.jpg" alt="The finished board" />
  <figcaption>The finished board, first power-up.</figcaption>
</figure>
```

<figure>
  <img src="/favicon.svg" alt="A small cassette icon" />
  <figcaption>The site icon, shown with a caption.</figcaption>
</figure>

### Sized and aligned images

Plain Markdown can't resize an image, but HTML can:

```html
<img src="/img/photo.jpg" alt="The finished board" width="300" />
<p align="center"><img src="/img/photo.jpg" alt="Centered" width="300" /></p>
```

### Embedding a YouTube video

On the video's page, click Share, then Embed, and paste the code it gives you:

```html
<iframe
  src="https://www.youtube.com/embed/VIDEO_ID"
  title="Video title"
  allowfullscreen></iframe>
```

### Your own video file

Put the file in `public/` and use:

```html
<video controls src="/videos/demo.mp4"></video>
```

### Downloads

Put the file in `public/files/` and link to it like any other page:

```md
[Download the schematic (PDF)](/files/schematic.pdf)
```

## Things that don't work out of the box

These are common in other Markdown tools, but they need extra setup in Astro:

- **Definition lists**, **underlined** text, `==highlight==` syntax, and colored text. Use the HTML options above instead (`<mark>` for highlighting).
- **Callout boxes** like `:::note` or `> [!NOTE]`. A styled blockquote is the closest simple option.
- **Math equations** (LaTeX) and **diagrams** (Mermaid). Both can be added with plugins.
- **Components inside posts.** For this, rename the file to `.mdx` and add Astro's MDX integration (`npx astro add mdx`). MDX lets you place reusable components in the middle of a post.

## Automatic typography

Astro tidies punctuation for you in regular text (not inside code):

| You type          | You get       |
| :---------------- | :------------ |
| `"straight quotes"` | "straight quotes" |
| `it's`            | it's          |
| `--`              | en dash, as in 2020--2026 |
| `---`             | em dash, as in wait---what? |
| `...`             | an ellipsis... |

## A starter template for a new post

Copy this to a new file in `src/content/projects/` and fill it in:

````md
---
title: Project name
summary: One line that sells it.
date: 2026-12-19
status: active
tags: [tag-one, tag-two]
repo: https://github.com/you/project
---

A short opening that says what this is and why you made it.

![Finished project](/img/project-finished.jpg)

## Parts and tools

- Part one
- Part two

## How it went

Tell the story. Use photos, code blocks, and tables wherever they help.

```c
// the interesting snippet
```

## What I'd change

Notes for next time.

## Files

[Download the source](/files/project.zip)
````

[^1]: The footnote text appears at the bottom of the page.
[^battery]: Footnote names can be words. Only the order matters for numbering.

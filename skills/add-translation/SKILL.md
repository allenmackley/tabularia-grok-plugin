---
name: add-translation
description: Add a translation to a book the Writer already has in Tabularia — a volume of a translated work, Book by Book, with its Chapters, headings, block quotes and Section numbers — and tie the published translation to its original as an edition in another language. Use when the Writer asks to upload, import or add a translated volume or book, to fill the next volume of a series, to bring in an AI translation, or to link a translation to its original so each page offers the other.
---

<what-this-is>

A translated work lives in two Projects: the original, and the translation.
Each is a Manuscript of one or more Books, one Book a volume. Adding a
translation means three things, in order:

1. Wording into the right Book of the translation's Project, with its
   structure and numbering intact.
2. The Writer publishes or republishes that Book. Publishing is theirs, in
   Tabularia; no tool does it.
3. The published translation linked to the published original as editions of
   one work, so each page's Language menu offers the other, search engines are
   told, and the Shelf and Projects tab show them as one book.

The words are the Writer's, even when a model translated them. Bring them in
exactly as you were given them; do not retranslate, smooth or summarize on
the way.

</what-this-is>

<find-the-place>

1. `tabularia_list_projects` — the translation's Project. If the Writer has
   none yet, `tabularia_create_project` with the title they give, then
   `tabularia_set_book_details` for its `language` (such as `en`), since an
   import never sets a Manuscript's language.
2. `tabularia_project_metadata` — its Books by id and title. A Manuscript too
   large to read whole lists them under `declaredBooks` instead of `books`:
   the id and title are all you need. Match the volume to its Book by title
   and confirm it with the Writer before writing.
3. A volume the Project has no Book for yet, and only when the Writer asked you
   to add it: `tabularia_create_outline_item` with `role: "book"`,
   `placement: "append"` and the volume's title. The Book goes after the last
   one, and the answer gives its `bookId`; import into it with that id. Its
   empty starter Chapter is replaced by the first batch, from the hosted
   connector.
4. `tabularia_read_book_settings` on a Book already translated, for how its
   Section numbers are set (`marginNumbering`), and read its opening with
   `tabularia_read_window` to see how the earlier volumes open and word their
   translation note. Match them.

</find-the-place>

<prepare-the-text>

Send Markdown. Each batch is read the way a dropped Markdown file is:

- Front matter `section-numbers: marked` on **every** batch, then each
  paragraph that opens a Section starts with `{§N} ` and each numbered part of
  a Section with `{§N.M} `. The token and its space are taken out of the words
  and become the paragraph's printed number; every other paragraph continues
  the Section above it. A batch without the front matter brings the tokens in
  as words.
- `# Heading` starts a Chapter. `##` and deeper are Headings inside it.
- `> ` lines are a block quote. `*italic*` and `**bold**` carry over.
- The short note saying the text is an AI translation goes where the earlier
  volumes put it, usually as the first paragraph under the volume's first
  Chapter heading, in italics and in their words.

Leave out a title heading that repeats the Book's own title; the title page
says it.

</prepare-the-text>

<bring-it-in>

`tabularia_import_text` with `bookId`, `target: "base"`, and a `requestId` of
its own for each batch:

- `bookId` adds the batch after the Book's last paragraph, before its back
  matter, so batches sent in order land in order. No Block counting; it works on
  a Manuscript of any size. Do not also send `blockIndex`.
- `target: "base"` writes it straight into the Writer's Base Draft, behind a
  restore point. Use it only because the Writer asked for the translation to be
  added; without it the wording waits in your own Draft for them to accept.
- Keep each call under about 150,000 characters: a Chapter or a few. One call
  carries at most 256 KB, and a volume of two million characters is fifteen or
  so calls. A batch that opens on no heading continues the Book's last Chapter,
  so split between Chapters where you can.
- A call that fails without an answer may have written part of its batch. Send
  it again with the **same** requestId and the same text: it finishes where the
  first attempt stopped. A new requestId would write the batch twice.
- After each batch, report the answer's count of Blocks and Chapters; after the
  last, read the end of the Book with `tabularia_read_window` and check its last
  Section number against the source.

Take one `tabularia_take_snapshot` before the first batch, named for the volume,
so the Writer can return to the Book as it was.

If the Section numbers do not print in a new Book, set its Section lane to match
the earlier volumes with `tabularia_set_headers_and_margins`, as the Writer
asks; an import never changes a Book's settings.

</bring-it-in>

<link-the-editions>

Once both are published, `tabularia_list_reading_sources` lists the pages with
their ids; pages already linked share an `editionGroupId`. Link the translation
to its original with `tabularia_link_editions` (`publicationId` the
translation's page, `editionPublicationId` the original's). Both must be the
Writer's own pages under the same handle; linking to a page already in a group
brings the translation into that group. Linking changes no wording, and
`unlink: true` takes a page back out. A Writer with a series published Book by
Book links each Book's page to its original's.

Tell the Writer which pages now name each other, with their links.

</link-the-editions>

<do-not>

- Do not import into the original's Project, or into a Book you have not matched
  by title with the Writer.
- Do not send a whole volume in one call, or split a paragraph across batches.
- Do not publish, unpublish, or change a page's visibility; ask the Writer.
- Do not link pages the Writer has not named as one work.

</do-not>

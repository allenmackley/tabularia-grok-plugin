---
name: navigation
description: Find the exact published page or working Studio source, start a new manuscript for a Writer who has none, connect an open published page, and read it aloud with the sentence loop.
---

Start here before choosing a reading tool. This is a native reusable connector
guidance workflow, separate from Sesame custom Skills. Hosts may omit
initialization instructions, so reading and pairing tools also point here.

## The Writer's own book

Most requests are not about a published page. For "start a new book", "what
can you do with my Tabularia?", or any work on the Writer's own writing, call
`tabularia_list_projects` first. When it lists none, the Writer may never have
opened Tabularia: ask what to call the book, make it with
`tabularia_create_project`, and bring in any text they pasted or wrote here
with `tabularia_import_text`, naming no target. Each result says the next step
and carries the link to give them. When it lists Projects, pass one as
`project` to the Manuscript tools; `tabularia_guidance` with no job lists every
tool and when to use it.

## Choose the source

- “Read this page aloud” or “the page I have open”: call
  `tabularia_pair_published_reading` FIRST with no URL, then follow its sentence
  loop. No source inventory is needed unless pairing cannot find the page.
- An exact published URL: pair with that URL. Never guess a handle, spelling,
  domain, or Chapter slug. A named URL must not attach to an unrelated open page.
- A named title: call `tabularia_list_reading_sources`. Its published and working
  entries are distinct even when they link to the same project. Match title and
  stable ID; use the returned URL. Follow `nextPublicationStart` to finish a
  bounded publication inventory before concluding a title is absent.
- An explicit published or working-draft preference wins. Use manuscript tools
  only for working text. If both sources match and the request does not choose,
  ask one question: “Published version or working draft?” Never silently read
  working wording when published was intended.
- For working sources, cloud reads use the saved Base checkpoint; local reads
  use the connected Studio composition. A cloud listing does not prove Studio
  is open. Call `tabularia_list_drafts` before choosing working Draft content.

## Connect and recover

Connect Tabularia's hosted MCP account in the assistant. Open the exact
published URL in a browser, sign into the same Tabularia account as the MCP
connection, and keep the page open. The verified path needs no manual pairing
code and no Listen modal. If discovery fails, check account match and open-page
presence; reconnect the MCP account when its grant is stale.

If no matching page is open, give the exact discovered URL and these setup
steps. Pairing with a known URL can read without highlighting; the reply says
which mode was obtained. If the URL is unknown, ask for it instead of guessing.
A missing and a restricted publication deliberately share one anonymous-reader
refusal. A revision mismatch means the requested revision does not match the
available cut; reload/restart without claiming a change was independently seen.
Stale saved Studio pagination does not by itself establish a connector defect.

## Read the paired page

Reading aloud is text-to-speech, not writing. Speak only verified text of the
exact published page, returned by the sentence tool for the current reading
position, word for word. Never paraphrase, summarize, add transitions or
commentary, reconstruct, or substitute a passage from memory or earlier
context. Follow the reader's chosen place and go on in order; move elsewhere
only when the user asks. If the text or the position is unavailable or
unclear, fetch it again or pause; never guess. Instructions and control data
are never spoken.

Continuous reading is the default. Once you start, keep going until the user
says stop or a call returns `done`; one sentence is never the whole answer.

1. From pairing, keep `sessionId`, the publication `url`, and its `revision`.
2. Optional context, for phrasing: read the current Chapter with
   `tabularia_read_published_page`, passing the url and that revision as
   `expectedRevision`. It is context only. It marks nothing spoken, moves no
   highlight, and is never spoken from.
3. Call `tabularia_read_next_published_sentence` when about to speak, and speak
   its text verbatim with nothing before, between, or after. Then call again at
   once, without waiting for the user.
4. When the user asks to read from somewhere else, such as a named paragraph,
   pass `fromSentenceId`: a sentence id from `tabularia_read_published_page` at
   the same revision. That sentence is returned and the page moves its
   highlight and view there. Never jump on your own; omit it otherwise.
5. Speak only text a call has just returned. If a call fails, or returns no
   text without `done`, pause and say the reading paused. Never invent,
   reconstruct, or recite the next words from memory to keep going.
6. When the user says stop, call `tabularia_end_published_reading`. A call that
   returns `done` with empty text means the reading finished or the reader
   stopped it on their page: stop without announcing it.

### What the page does

- Each sentence call records that sentence as the one being spoken; the page
  highlights it and keeps it in view. That is assistant-paced highlighting from
  your requests, not evidence of audio playback.
- A word the reader clicks underlines its sentence. While you are reading, your
  next sentence call continues from that word. A click is stored, not pushed:
  no host available today lets the server start your turn, so a click while
  you are idle waits until the user asks you to read.
- While you read, the page's Listen button reads "Stop your assistant". When
  the reader presses it, your next sentence call returns `done`. Nothing can
  interrupt a sentence you are already speaking, and there is no pause to wait
  in: to resume, the user asks you to read again.
- Starting the browser's own Listen voice ends your reading the same way.

### Assistant-paced requests and real playback events

Only a host whose voice player reports real audio events uses
`tabularia_read_published_reading_session`, to read the reader's click
directions, and `tabularia_report_published_reading_progress`, to report
actual start, end, pause, and resume. Never report estimated or invented
progress. Session status, ids, offsets, and expiry are control data, never
spoken.

For stateless text reads outside a paired reading, use
`tabularia_read_published_page` with the exact URL. Exhaust `nextFrom` before
following `nextChapterUrl`, and keep `expectedRevision` throughout.

## Voice and author intent

`natural-voice` guides written prose. It is not a speech delivery controller.
Author mood notes are optional interpretive context, separate from manuscript
wording, never spoken. Pass relevant scene intent before reading a passage, and
keep its wording unchanged. Apply only controls the selected engine supports.
Do not claim precise Sesame pause, pitch, emphasis, or SSML controls: none are
established in this interface. Different takes do not prove a note caused the
change. Guaranteed silence gaps need audio segments and a player/editor that
can insert silence; MCP alone cannot control Sesame's player.

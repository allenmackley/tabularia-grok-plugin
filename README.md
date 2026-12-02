# Tabularia for Grok Build

Use [Tabularia](https://tabularia.app), the writing studio, from Grok Build. The plugin connects Grok Build's agent to your Tabularia account and brings skills for the editing jobs a writer actually asks for, from a developmental read to a query letter.

## Use it

Install Tabularia from the Grok Build Marketplace. The first time the agent reaches for a manuscript, Grok Build opens Tabularia's sign-in page in your browser; approve the connection there and come back. Then ask for what you need:

| Skill                   | Ask for                                                                     |
| ----------------------- | --------------------------------------------------------------------------- |
| `structural-read`       | "Does my structure work?" "Does the middle drag?"                           |
| `continuity-check`      | "Have I contradicted myself?" "Is the timeline consistent?"                 |
| `line-edit`             | "Tighten this chapter." "Fix the grammar in this scene."                    |
| `prose-read`            | "How does this read?" "Am I repeating myself?"                              |
| `natural-voice`         | "Make this sound less like AI." "Write it the way I would."                 |
| `review-triage`         | "What's waiting for me?" "Where did I leave off?"                           |
| `story-thread-draft`    | "Revise this thread across the book in a draft."                            |
| `story-sheets`          | "Make me a character list." "Update my character sheets from the book."     |
| `story-structure-beats` | "Put my Save the Cat beats where they really happen." "Name these Anchors." |
| `story-shape`           | "Which structure does my book fit?" "Map my draft onto the Hero's Journey." |
| `synopsis-and-query`    | "Write my synopsis." "Draft a query letter."                                |
| `opening-pages`         | "Would an agent keep reading?" "Does my first chapter hook?"                |
| `finish-the-book`       | "Add a title page and drop caps." "Make it look like a real book."          |
| `nonfiction-read`       | "Does my argument hold?" "Is my proposal ready?"                            |
| `article-edit`          | "Improve this blog post." "Is my headline working?"                         |
| `screenplay-read`       | "Give me coverage." "Is my script formatted right?"                         |

Your text stays as it is until you say otherwise. The agent puts its changes in a draft of its own, which you open in Tabularia beside your version and merge in whole, in part, or not at all. If you ask it to change your text directly, Tabularia takes a Snapshot first.

## Network and credentials

The plugin is text and configuration: skill files, a manifest, an MCP server entry, and a logo. It ships no hooks, commands, or agents, runs no code on your machine, and reads no file or credential from it.

| What                       | Where                                                                                                                                                     |
| -------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------- |
| MCP server                 | `https://mcp.tabularia.app` (streamable HTTP)                                                                                                             |
| Sign-in                    | OAuth 2.1 with PKCE. Grok Build registers itself at `https://mcp.tabularia.app/register` and you approve it on `https://tabularia.app/connect/authorize`. |
| Credential                 | The access token Tabularia issues when you approve. Grok Build stores it; the plugin never sees it. Scopes: `manuscript.read`, `manuscript.propose`.      |
| Outside fetches (optional) | A picture you ask for, from Wikimedia Commons, Unsplash, or Flickr. Nothing else leaves Tabularia.                                                        |

The server acts only for the account that signed in. It reads that account's manuscripts and writes the drafts, comments, and edits you ask for. Tabularia does not train on your writing; Grok Build's own privacy settings govern your sessions. See Tabularia's [privacy policy](https://tabularia.app/privacy).

## License

The contents of this repository are licensed under the [Apache License 2.0](LICENSE). Tabularia itself, including the service at `mcp.tabularia.app`, is proprietary and is not covered by this license.

# Paperlib for Raycast

Search the papers in your [Paperlib](https://github.com/Future-Scholars/paperlib) library from Raycast. Open a result to read the title, authors, and abstract, then copy a DOI, a formatted citation, or BibTeX.

This is a Raycast extension, not a Paperlib plugin. It talks to a running Paperlib app through the official **API Host** extension.

## What you can do

From **Search Papers** (on Windows, use `Ctrl` in place of `⌘`):

- Type to search title, authors, venue, notes, and DOI
- Read title, authors, and abstract in the detail pane
- **Open PDF** (`⌘O`) — opens the file at `mainURL` in the default PDF viewer (not Paperlib)
- **Open Web Link** (`⌘⇧O`) — DOI, otherwise arXiv, otherwise a recorded http(s) URL
- **Copy Web Link** (`⌘⇧L`)
- **Copy DOI** (`⌘D`)
- **Copy Citation** (`⌘⇧C`) — APA by default, Harvard optional
- **Copy BibTeX** (`⌘⇧B`)
- **Copy Citation Key** (`⌘⇧K`) — same `authorYearTitle` keys Paperlib generates

## Setup

1. Install [Paperlib](https://paperlib.app) and open it.
2. Preferences → Extensions → install **`@future-scholars/paperlib-apihost-extension`**.
3. Leave Paperlib running. Confirm `http://127.0.0.1:21227/` in a browser prints that the API Host is running.
4. In Raycast, open the extension preferences if you changed the API Host port.

After one live search, Paperlib can be closed and the extension will search its local snapshot. The snapshot refreshes at most once every 10 minutes while Paperlib is available. You can also set **Library JSON or CSV** to an export; Paperlib's CSV export (`title,authors,doi,...`) and a JSON array of paper objects are accepted.

## Where results come from

The extension uses the first source that is available, and shows which one next to the **Papers** heading:

1. **Live**: your running Paperlib app, through the API Host extension
2. **Offline cache**: the snapshot saved during your last live search
3. **Local export**: the JSON or CSV file set in preferences, or one found in your Paperlib library folder
4. **Demo**: built-in sample papers, only if you turn on **Show sample papers when Paperlib is offline**

Raycast cannot read Paperlib's own database (`default.realm`) directly, so run at least one live search or provide an export before searching offline.

When a paper has no stored abstract, the detail pane looks it up through Crossref or arXiv, then falls back to your Paperlib note. You can turn the lookup off in preferences.

## Preferences

| Preference              | Default                  | Purpose                                        |
| ----------------------- | ------------------------ | ---------------------------------------------- |
| Paperlib API Host       | `http://127.0.0.1:21227` | API Host base URL                              |
| Library JSON or CSV     | empty                    | Offline export                                 |
| Paperlib Library Folder | `~/Documents/paperlib`   | Looks for `library.json` / `papers.csv`        |
| Show sample papers      | off                      | Sample papers when nothing else is available   |
| Fetch abstracts         | on                       | Crossref / arXiv when Paperlib has no abstract |
| Citation style          | APA                      | Plain-text copy format                         |
| Result limit            | 50                       | Cap on results shown in Raycast                |

## Opening PDFs and links

`Open PDF` reads `mainURL` from the Paperlib record. Relative paths are joined with the library folder (`appLibFolder` from the API Host, or **Paperlib Library Folder** in preferences, default `~/Documents/paperlib`). Absolute and `file://` paths are used as-is. The file is opened with the OS default handler for `.pdf` — Paperlib is not launched.

If `mainURL` is empty, remote (`https://`, `webdav://`, …), or the file is missing on disk, Raycast shows an error toast instead of opening anything.

`Open Web Link` / `Copy Web Link` use, in order: DOI (`https://doi.org/…`), arXiv (`https://arxiv.org/abs/…`), then an http(s) URL stored on the record. Demo papers have DOIs so the web actions work; they have no local PDFs, so **Open PDF** errors until you connect a real library.

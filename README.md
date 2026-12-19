# File Sorter

Plan a bulk file rename before you touch a single file. Drop files into the
page, set your rules, check the live preview, then download a small script
that does the renaming in the folder where the files actually live.

**Play:** https://shimrana00-ux.github.io/file-sorter/

![File Sorter demo](demo.svg)

## What it does

- Drag and drop files, or pick them with the file dialog
- Prefix, suffix, find and replace, and letter-case rules (including
  slug-with-dashes)
- Optional numbering: 001, 002, 003 at the start, the end, or on its own
- Sort the list by name, size, or type before numbering
- Live preview of every old name next to its new name, with duplicate
  targets flagged so nothing gets overwritten
- Downloads a rename script for Mac/Linux (`.sh`), Windows (`.bat`), or a
  plain CSV of the plan

Your files never leave your computer. The page only reads names, sizes, and
types, and the script it generates skips any rename that would overwrite an
existing file. Your last-used rules are remembered for next time.

## Running it locally

It is a single `index.html` file with no dependencies. Clone the repo and open
the file in any browser, or serve the folder with any static file server.

Built by Shimran Alam.

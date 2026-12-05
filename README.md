# Kids books we recommend

Picture books and early chapter books our family has read, vetted and would hand to another parent.

The site is one file, `index.html`, served by GitHub Pages. There is nothing to build.

## Where the list comes from

The books live in a Google Sheet. The page reads that sheet each time someone opens it, so a book added to the sheet shows up on the site without touching this repository.

For that to work the sheet has to be published as CSV:

1. In the sheet, choose File > Share > Publish to web.
2. Pick the tab with the books and "Comma-separated values (.csv)", then Publish.
3. The link it gives you goes in `index.html`, between the quotes on the line that starts `const SHEET_CSV =`. It is already set to our list.

If the sheet cannot be read, the page shows the copy of the list saved inside `index.html`. Google can take a few minutes to pass an edit on to the published link.

## What the page expects in the sheet

Row 1 holds the column headings. Columns are found by name, so they can be moved or added to:

ISBN, Title, Author, Illustrator, Subject, Type, Age range, Series, Notes, Publisher, First published, Pages, Cover

- A row needs a Title to appear.
- Subject and Type feed the filters. A new subject gets its own filter and colour automatically.
- Age range is written like `4–8` or `3+`.
- Series is `Yes` for books that are part of one.
- Cover is a link to a cover image. Books without one get a coloured tile with the title.

# Classroom Tools

Free browser tools for running math class from the projector. The site is plain HTML files, so there is nothing to build or install.

## What's here

- `index.html` is the home page that lists the tools.
- `breakout/index.html` is the Breakout Board.
- `math-minutes/index.html` is Math Minutes, timed fact practice with an answer key.

## Adding a new tool

1. Make a new folder named for the tool, for example `fraction-wall/`.
2. Put the tool's page in that folder as `index.html`.
3. In the home page (`index.html`), copy the `<li class="tool">` block, then change the name, description, picture, and link (`href="fraction-wall/"`).

The new tool will be at `.../fraction-wall/` once the change is pushed.

## Updating the Breakout Board

Replace `breakout/index.html` with the new version. Teachers' saved question sets are kept in their own browsers, so updating the page doesn't erase them.

## Privacy

None of the tools send data anywhere. Saved work stays in the browser on the computer where it was made. Don't put real answer keys in a tool's built-in example sets, because anyone can read a page's source.

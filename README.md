# Building with AI

A plain-English guide for researchers who want to build small tools with AI and check that they work.

**Read it at <https://kitmacleod.github.io/building-with-ai/>**

## Change a page

Each page is a text file ending in `.qmd`. To edit one in your browser:

1. Open the file on GitHub and choose the pencil icon.
2. Make your change.
3. Add a line to `CHANGELOG.md` if readers would notice the difference.
4. Choose **Commit changes**. The site updates itself within a few minutes.

You can also ask an AI assistant with access to this repository to make the change.

## Writing rules

- Write for someone who has never written code. Explain a technical word or leave it out.
- Use yellow (`::: {.check}`) only for things the reader must check themselves.
- Use the heavy border (`::: {.stop}`) only where someone should stop and get help.
- Leave out product news. It dates quickly.
- The Plan prompt appears in both `first-tool.qmd` and `prompts.qmd`. Change both.

## Preview on your computer

Install [Quarto](https://quarto.org/docs/get-started/), then run `quarto preview` in this folder.

## What is here

| Item | Purpose |
|---|---|
| `*.qmd` | The pages |
| `_quarto.yml` | Site settings and menu |
| `assets/` | Colours, layout and typeface |
| `example/` | The example tool and practice data |
| `CHANGELOG.md` | What has changed, also shown on the site |
| `.github/workflows/publish.yml` | Builds and publishes the site |

No licence has been chosen yet. The typeface has its own licence in `assets/fonts/`.

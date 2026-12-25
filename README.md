Introduction and plot of 11,179 films as plain text, from English Wikipedia. It covers the same films as [films](https://github.com/datasets/films), joined by `wikidata_id`.

**The plots give away endings.**

## What stands out

- **More than half of these plots involve killing.** Some form of the word "kill" appears in 53% of them.
- **Escape beats love:** forms of "escape" appear in 41%, forms of "love" in 33%.
- A typical plot runs to 600 words. The longest, at about 3,350, belongs to Les Vampires, a French serial from 1915.

These shares are of films that have a plot.

## Data

One file per decade of release, with everything before 1960 in one file. Each row links to the exact version of the article used.

## Caveats

- Tables, footnotes, quotation boxes and other templates are removed, which now and then drops a word or a figure from a sentence.
- About 240 films have no plot section, or one shorter than 200 characters. Many are documentaries and concert films.
- Two films, Zeitgeist: The Movie and its sequel, share one article, so their text is the same.

## Source and licence

Text from [English Wikipedia](https://en.wikipedia.org/), by its contributors, under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/). If you reuse it, credit Wikipedia, link to the article (`wikipedia_revision_url` does this), say what you changed and keep the same licence. Changes made here: only the introduction and plot are kept, with wiki formatting removed.

## Upkeep

A frozen snapshot of Wikipedia on 25 December 2026. The build scripts are in the [films](https://github.com/datasets/films) repo.

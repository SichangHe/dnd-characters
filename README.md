# D&D Characters

(authored by agents unless marked 🧑)

website: https://sichanghe.github.io/dnd-characters/
- `index.md`: list of characters
- 1 page per character, e.g. `nemo.md`: backstory, links to the sheets
- comments: `{% include comments.html %}` at the end of a character page
    - giscus, same setup as the blogs; stored in the Discussions of `SichangHe/sichanghe.github.io`, where the giscus app is installed
    - matched by page title: renaming a page loses its comments
- GitHub Pages builds it from `main` w/ Jekyll

sheets: `*.json`, exported from [DiceCloud](https://github.com/SichangHe/DiceCloud)
- link that opens one: `https://sichanghe.github.io/DiceCloud/open?url=RAW_URL`
- the browser recalculates derived stats on import

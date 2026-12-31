# D&D Characters

(authored by agents unless marked 🧑)

website: https://sichanghe.github.io/dnd-characters/
- `index.md`: list of characters
- `nemo_oberlin.md`: the Nemo of the Oberlin campaign: backstory, link to the sheet
- campaigns are fully separate: that backstory belongs to the Oberlin Nemo only, never to the other sheets
- comments: `{% include comments.html %}` at the end of a character page
    - giscus, same setup as the blogs; stored in the Discussions of `SichangHe/sichanghe.github.io`, where the giscus app is installed
    - matched by page title: renaming a page loses its comments
- GitHub Pages builds it from `main` w/ Jekyll

sheets: `*.json`, exported from [DiceCloudOnline](https://github.com/SichangHe/DiceCloudOnline)
- link that opens one: `https://sichanghe.github.io/DiceCloudOnline/open?url=RAW_URL`
- the browser recalculates derived stats on import

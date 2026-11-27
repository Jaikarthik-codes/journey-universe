# Journey Through the Universe — starter folder

This folder is the website. Put each finished page next to index.html:

```
journey-universe/
  index.html            opens page1.html (already here)
  page1.html            add after building page 1
  page2.html            add after building page 2
  page3.html            add after building page 3
  page4.html            add after building page 4
  shared-core.txt       add after page 1 (see the plan's build guide)
  assets/
    textures/           Earth and Moon maps used by page 1
    data/stars.6.json   5,044 real stars brighter than magnitude 6
    data/mw.json        outline of the real Milky Way band
  CREDITS.md            who made the textures and data
```

Do not rename or move the assets folder: the pages load files from it by these exact paths.

## Testing on your computer

Pages that load textures will not work by double-clicking the file, because browsers block images
from file:// pages inside WebGL. Use one of these instead:

- VS Code with the "Live Server" extension: open this folder, click "Go Live".
- Python: open a terminal in this folder, run `python -m http.server 8000`,
  then visit http://localhost:8000
- Or ask Claude to deploy a preview to your Vercel account.

## Test shortcuts (built into every page)

- `?t=120` jumps the page's timeline to 120 seconds
- `?fps=1` shows the frame rate in a corner
- `?q=low` or `?q=high` forces the quality level

Example: http://localhost:8000/page1.html?t=200&fps=1

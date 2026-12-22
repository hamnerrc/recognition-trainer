# Cube recognition trainer

Static page that drills recognising OLL, PLL and F2L cases. No build step, no tests. Run with `python3 -m http.server` (it fetches its images).

- `script.js` is the whole app · `index.html` markup and styles · `utils/LL-database.js` the algs · `utils/add_f2l_pics.py` adds images to `ll-images.json`.
- Never open `ll-images.json` (8 MB of base64 on one line, blocked in `.claude/settings.json`). To inspect it: `python3 -c "import json;d=json.load(open('ll-images.json'));print({k:len(v) for k,v in d.items()})"`.
- After a change, run one short drill in a browser per category you touched.

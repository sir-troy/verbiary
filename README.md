# Verbiary

English dictionary laid out as an open book. index.html + data/ (about 53 MB of plain script files, no build step, no server). Live at https://verbiary.useful-indeed.com/

- data/index.js: where each part starts, and the word-of-the-day list (`daily`).
- data/words.js: common words for suggestions + irregular forms.
- data/00.js to 87.js: entries in alphabetical order. Edit text in place; never reorder, add or remove lines.
- Keep the credits line (`.ui-disc`): WordNet 3.1, Webster 1913, CMU, FrequencyWords (CC BY-SA), Free Dictionary API.
- The guide under the book: scripts/new_tools_2026_12_25.py + add_deep.py.

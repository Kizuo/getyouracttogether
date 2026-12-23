# Get Your ACT Together

332 original practice questions with worked explanations, on a test screen laid out like the online ACT.
It is a plain web page: nothing to install or build.

## Put it online free with GitHub Pages

1. On GitHub, create a new **public** repository. (Free accounts can only use Pages with public repositories.)
2. Choose **Add file > Upload files**, then drag in `index.html`, `bank.js` and `README.md`. Commit.
3. Open **Settings > Pages**. Under **Branch**, pick `main` and `/ (root)`, then **Save**.
4. After a minute or two the page shows your address: `https://YOUR-NAME.github.io/REPOSITORY/`

Anyone with that address can open the site. To use it without hosting, double-click `index.html`.

## Progress

Results are saved in the browser you practice in. To move them, open **Progress** and use
**Save progress to a file** and **Load a progress file**.

## Add questions

Questions live in `bank.js` under `questions`:

| Field | Meaning |
|---|---|
| `id` | Unique name. Never reuse or change one, because saved results depend on it |
| `s`, `k`, `t` | Section, ACT category, and topic (or passage type) |
| `d` | Difficulty: 1 easy, 2 medium, 3 hard |
| `q`, `c` | Question and its four choices |
| `a` | Position of the correct choice, counting from 0 |
| `w` | Why each choice is wrong (empty for the correct one) |
| `e` | Why the correct choice is correct |
| `r` | Which entry in `rules` supplies the “Key idea” and “Remember” text |
| `p`, `u` | Passage id and underlined portion, if any |

Text can use `*italic*`, `**bold**`, `^{superscript}`, `_{subscript}`, `√{root}` and `{top|bottom}` for fractions.

Independent practice material. Not made, licensed or endorsed by ACT.

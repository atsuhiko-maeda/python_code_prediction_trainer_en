# Python Code Prediction Trainer

A browser-based practice system for **code-tracing (output-prediction) exercises** in Python.
Each exercise is generated from a **template**: an ordinary Python program with variation rules written in comments.
Every time a student asks for a new problem, the program is varied (names, values, operators, optional or alternative lines and blocks), executed in the browser, and the student's answer is checked against the actual output.

**Try it now:** https://atsuhiko-maeda.github.io/python_code_prediction_trainer_en/

## What a template looks like

```python
# <meta[replace] target=["_X_"] with=["x","y","n"]>
_X_ = 5# <meta[replace] p="1.0" target="5" with=["5","3","8"]/>
result = _X_ == 5# <meta[replace] p="1.0" target="==" with=["==","!=","<",">"]/>
print(result)
# </meta[replace]>
```

This one template yields programs such as `y = 3` / `result = y != 5` / `print(result)`.
Because the rules are comments, the template remains readable as a Python program, and only the parts marked by tags can change.

## Tags

| Tag | What it does |
|---|---|
| `meta[replace]` | Replaces `target` with one of the strings in `with`, with probability `p` (default 1.0). Paired (applies to the enclosed lines) or self-closing (applies to its own line). Can be nested. |
| `meta[replaceWord]` | Like `replace`, but matches whole words only. |
| `meta[select]` / `meta[option]` | Chooses one `option` at random; use for structurally different versions of a program. |
| `meta[includeBlock]` | Outputs the enclosed lines with probability `p`; otherwise omits them. |
| `meta[skipLine]` | Omits its own line with probability `p`. |
| `meta[flip]` / `meta[flipElement]` | Reverses the order of the `flipElement` children with probability `p`. |

Notes:
- Tags can be written after `#`, `//`, `/* */` or `<!-- -->`, so the same notation works for other languages.
- To produce an intentional error (e.g., a missing colon), replace `":"` with `""` at a low probability: `<meta[replace] p="0.1" target=":" with=[""]/>`.
- Escape `[` and `]` inside replacement strings as `\[` and `\]`.
- More examples are given at the end of `MetaLangParser.js` and in the 15 templates in `exercises/`.

## Writing templates with an LLM

You do not have to write templates by hand.
[`PROMPT_TEMPLATE.md`](PROMPT_TEMPLATE.md) is a prompt that asks an LLM (we used Claude) to write a template for a topic you describe; attach `MetaLangParser.js` as the specification.
Review the result before use: read the base program and the replacement candidates (no other text can appear in a generated program), and preview 20–30 generated problems.

## Adding your own templates

1. Put the template (`.py`) in `exercises/`.
2. Add it to `exercises.json` under a chapter.
3. Serve the folder with any static web server (for example `python3 -m http.server`) and open `index.html`.

## Files

| File | Role |
|---|---|
| `index.html` | The practice system |
| `MetaLangParser.js` | Parser and runtime for the template notation |
| `onlinePython.js` | Runs Python in the browser |
| `exercises/` | The 15 templates used in the course |
| `exercises.json` | Chapters and exercises shown in the menu |
| `PROMPT_TEMPLATE.md` | Prompt for writing templates with an LLM |

## Reference

A. Maeda, "LLM-Authored DSL Templates for Varied Code-Tracing Practice: Authoring Effort and Learning Outcomes" (under review).

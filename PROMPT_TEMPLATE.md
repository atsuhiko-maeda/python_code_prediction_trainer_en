# Prompt for writing a template with an LLM

Attach `MetaLangParser.js` to the conversation, then paste the prompt below and fill in the parts in `<angle brackets>`.
In our study, one conversation was used for several topics in sequence; after the first topic, only the requirements part needs to be repeated.

---

- The attached `MetaLangParser.js` is a parser that analyses meta-language tags embedded as comments in JavaScript or Python files and generates code-reading problems with variations.
- It is used in a system for generating code-reading (output-prediction) problems for programming.
- In the system, the user reads the generated code and enters the expected output.
- The system provides an execution environment for the generated code; it runs the code, compares the result with the student's input, and judges the answer as correct or incorrect.
- It is also possible to intentionally include variants that produce errors among the generated code variations. Noticing that an error will occur is also an important skill; in the system, the user can indicate that the code produces an error.
- First, read the code of `MetaLangParser.js` to understand the specification of the meta-language.
- Next, read the usage examples given as comments at the end of `MetaLangParser.js`. Analyse what variations of code-reading problems they generate, and then create `<file name, e.g. 33_function_global_var.py>` in the same style and structure.
- After generating the code, check it against the parser specification, and if there are any problems, correct them before producing the final output.

Requirements for `<file name>`:

- Theme: `<topic, e.g. how to use the global declaration in Python (for beginners)>`
- Concepts to cover:
  - `<concept 1>`
  - `<concept 2>`
  - `<code reproducing mistakes that beginners commonly make, if wanted>`
- Variation policy:
  - `<what to vary, e.g. vary the variable names and function names>`
  - `<e.g. vary the initial values and assigned values>`
  - Each generated Python program should be about `<15>` lines or fewer
  - Arithmetic in the generated code should be simple enough for learners to compute mentally (in particular, make sure division results do not have many decimal places)
  - `<constructs that have not been taught yet and must not appear, e.g. enumerate, continue, else clauses on loops>`
  - `<keep the expected output short, e.g. at most a few lines>`

---

## Checking the result

- Load the template into the system and preview 20–30 generated problems to confirm that the intended kind of exercise appears.
- Read the base program and all replacement candidates for untaught constructs, long outputs, and wording that hints at the answer. Only text written in the template can appear in a generated program.
- Check replacements of numbers and arithmetic operators (such as `/=`) for results that are hard to compute mentally.
- Adjust the rate of error-producing variants through the probability `p` of the tags that produce them.
- Replacements that only rename variables or functions usually need no checking.

The prompt above is based on the prompt used in the study (written originally in Japanese). The prompts for four topics are given in the appendix of the paper, and all prompts are in its supplementary material.

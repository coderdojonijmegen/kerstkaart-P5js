# CoderDojo instruction format

Write the instruction in `index.md`.

- Update the Hugo front matter for the specific instruction. Set `title` to a descriptive title, `date` to the date the instruction is created, and `onderwerp` to the technology or topic used to group the instruction on the site.
- Between the front matter and `<!--more-->`, write an appealing plain-text abstract of at most 30 words. Tell readers what they will make or learn. Use no Markdown formatting.
- Immediately after `<!--more-->`, expand on the abstract with an introduction that explains what learners are going to build.
- Follow the introduction with `## Wat heb je nodig?`. List the required software and materials. Use the relevant Hugo include shortcode for existing download and installation instructions. For Visual Studio Code, use `{{< include file="/installatie/visual-studio-code" >}}`.
- Follow the setup chapter with `## Stappen`. Group related steps under `### <subject>` headings and give each individual step its own `#### <actual step>` heading under the relevant subject. Put the subjects and steps in the order learners should follow.
- Set `guided: true` in the front matter to opt in to sequential steps. The first subject and its first step open by default. The framework adds a **Volgende** button to unlock the next step. Keep the lesson body in Markdown and use the standard Hugo shortcodes where needed.
- To require a correct answer before continuing, put one paired `vraag` shortcode at the end of the step. The question replaces **Volgende** with **Controleer**. Use `type="single"` with a Markdown task list containing exactly one `[x]`, or `type="multiple"` with at least two `[x]` choices. Write distractors as `[ ]`. For `type="text"`, set `antwoord="..."`. Text matching is case-sensitive and ignores surrounding whitespace. See the questions in `index.md` for the opening and closing shortcode syntax.
- Guide learners through steps that show progress along the way. Finish with optional challenges or links for further learning. End the instruction with this exact Markdown:

```markdown
## Licentie
Deze instructies worden, net als alle andere instructies van CoderDojo Nijmegen, aangeboden onder een [Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International Licentie](http://creativecommons.org/licenses/by-nc-sa/4.0/).
```

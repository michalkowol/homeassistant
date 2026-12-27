## Specs

Plans and design decisions are kept as specs in `.agents/docs/specs/`, listed in `.agents/docs/INDEX.md`: an HTML file while the spec is planned and decided, a Markdown file once it is implemented. Before working on a feature, check the index for a related spec and follow its decisions. Create new specs with `/html-spec`.

After implementing a spec, convert it to Markdown as the `/html-spec` skill describes and set its status to `implemented` in the file and in the index. For every deviation from a decision and every choice you had to make that no decision covers, add a decision marked `After implementation · YYYY-MM-DD` to its Decision log, in the form the `/html-spec` skill describes, and list these decisions in your answer. After that, when a change in the session no longer matches the spec, do not edit the spec until asked (`/html-spec Update <file>`): end your answer with one sentence saying the spec needs an update.

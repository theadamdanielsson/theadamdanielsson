<a href="https://github.com/theadamdanielsson/grill">
  <img src="grill.svg" alt="Grill: an AI agent for your Obsidian vault, on desktop and phone. Start free.">
</a>

### Grill, an AI agent for your Obsidian vault

[Grill](https://github.com/theadamdanielsson/grill) reads, searches and edits your notes, and you can undo what it changed. It turns photos, scans and PDFs into notes. It also tests you on what you wrote, with questions from your own notes and partial credit for half-right answers.

It works on desktop and phone. Press Start free and it runs, with no API key and no sign-up. You can also run it on Claude Code, Codex, your own key or a local model.

- [Get it in Obsidian](https://community.obsidian.md/plugins/grill)
- [See how it works](https://github.com/theadamdanielsson/grill#readme)

### ggufpacker

[ggufpacker](https://github.com/theadamdanielsson/ggufpacker) checks that a quantised model file was really made from the model it claims. It rebuilds the file from the source and compares every byte.

The work turned up a defect in llama.cpp: the same model quantised on two machines gives different files. The one-flag fix is [proposed upstream](https://github.com/ggml-org/llama.cpp/pull/25353). The result has been reproduced independently by [a paper](https://arxiv.org/abs/2610.19498) and by a [Red Hat Research project](https://github.com/RedHatResearch/aibom-security/issues/26).

<a href="https://github.com/theadamdanielsson/grill">
  <img src="release-8-11.svg" alt="Grill 8.11: the latest models. The newest Claude, GPT and Gemini in Chat. Start free.">
</a>

### Grill 8.11 is here!

[Grill](https://github.com/theadamdanielsson/grill) is an AI agent for your Obsidian vault, on desktop and phone. It reads, searches and edits your notes, and you can undo what it changed. It turns photos, scans and PDFs into notes. It also tests you on what you wrote, with questions from your own notes and partial credit for half-right answers.

8.11 brings the latest models. With your own key, Grill now starts on Claude Sonnet 5.6, GPT-6.1 Terra or Gemini Helium. On Claude Code, Chat lists whatever models your Claude Code has, so new ones show up without a Grill update.

Getting started is shorter too. Press Start free and it runs, with no API key and no sign-up.

- [What's new in 8.11](https://github.com/theadamdanielsson/grill/releases/tag/8.11.0)
- [Get it in Obsidian](https://community.obsidian.md/plugins/grill)

### ggufpacker

[ggufpacker](https://github.com/theadamdanielsson/ggufpacker) checks that a quantised model file was really made from the model it claims. It rebuilds the file from the source and compares every byte.

The work turned up a defect in llama.cpp: the same model quantised on two machines gives different files. The one-flag fix is [proposed upstream](https://github.com/ggml-org/llama.cpp/pull/25353). The result has been reproduced independently by [a paper](https://arxiv.org/abs/2610.19498) and by a [Red Hat Research project](https://github.com/RedHatResearch/aibom-security/issues/26).

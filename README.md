<p align="center"><img src="assets/banner.png" alt="Practical AI: interactive guides to working with AI tools, by Shai Amar" width="100%"></p>

# Practical AI

**Hands-on, interactive guides to working with AI tools, in English and Hebrew.**

[עברית](README.he.md) · [License: CC BY 4.0](#license) · By **Shai Amar**

[![License: CC BY 4.0](https://img.shields.io/badge/License-CC_BY_4.0-lightgrey.svg)](https://creativecommons.org/licenses/by/4.0/)

Most of what makes someone great with AI has nothing to do with the tool. These guides teach the method once (how to ask, how to manage context, how to verify, and how to work in a loop), then show how it plays out in Claude, ChatGPT, GitHub Copilot, and Perplexity.

---

## The guides

| Guide | What's inside | Read it | Last updated |
|---|---|---|---|
| **One Method, Four Tools** | A shared core in 5 stops, a track for each tool, an arena where the same task meets all four tools, and a "top 1%" summit with a usage journal and a capstone project | [English](https://shai-amar.github.io/practical-ai/guides/one-method-four-tools/index.en.html) · [Hebrew](https://shai-amar.github.io/practical-ai/guides/one-method-four-tools/) | November 2026 |

More guides are on the way.

### What makes these guides different

- **Interactive, not just text.** Quizzes, practice scenarios, a prompt builder, a context-window simulator, and hands-on exercises you do in the real tools.
- **One method, any tool.** The principles carry over between tools, so you learn them once.
- **Measurable.** A usage journal with charts shows whether you're actually getting better.
- **No sign-up, no tracking.** Each guide is a single HTML file. Your progress is saved only in your own browser.

## Run locally

There's no build step. Clone the repo and open a guide in your browser:

```bash
git clone https://github.com/shai-amar/practical-ai.git
cd practical-ai
open guides/one-method-four-tools/index.en.html
```

`open` works on macOS. On Windows use `start`, and on Linux use `xdg-open`.

## Repository structure

```
practical-ai/
├── README.md                       # English
├── README.he.md                    # Hebrew
├── LICENSE                         # CC BY 4.0
├── .gitignore
├── assets/
│   └── banner.png                  # README banner
└── guides/
    └── one-method-four-tools/
        ├── index.html              # Hebrew
        └── index.en.html           # English
```

Each guide lives in its own folder, with one HTML file per language.

## Keeping it current

AI tools change every few weeks, so every guide shows the date it was last updated. If you find something that's outdated or wrong, please [open an issue](https://github.com/shai-amar/practical-ai/issues). Include the guide's name, what's outdated, and a link to the official source. Corrections are very welcome.

## License

The guides are © 2026 Shai Amar and are licensed under the [Creative Commons Attribution 4.0 International License (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/).

You're free to share, translate, adapt, and use them, including in workshops, courses, and commercial work, **as long as you give credit**.

### How to credit

Please include:

1. The author's name: **Shai Amar**
2. A link to this repository
3. A link to the license
4. A note saying what you changed, if you changed anything

For example:

> "One Method, Four Tools" by Shai Amar, from [github.com/shai-amar/practical-ai](https://github.com/shai-amar/practical-ai), licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Translated and adapted by Shai Amar.

## Disclaimer

This is an independent, unofficial project. It isn't affiliated with or endorsed by Anthropic, OpenAI, GitHub, Microsoft, or Perplexity. Product names belong to their owners.

## About the author

**Shai Amar** is a software engineer with more than 20 years of experience, focused on AI.

[LinkedIn](https://www.linkedin.com/in/shaiamar/) 

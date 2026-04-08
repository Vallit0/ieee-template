# 🎓 IEEE Claude Skill — Presentations

A [Claude Skill](https://support.anthropic.com/en/articles/claude-ai-skills) that lets Claude generate professional IEEE-branded presentations using official templates and assets.

> Built by the **IEEE Computer Society Student Branch Chapter** at Universidad de San Carlos de Guatemala (USAC SB16).

---

## ✨ What does this do?

Once installed, you can tell Claude things like:

- *"Hazme una presentación IEEE sobre Reinforcement Learning, 12 slides"*
- *"Create an IEEE talk deck on Edge AI for Wildlife Classification"*
- *"Prepárame slides para el AI Talk Series #13 sobre LLMs"*

Claude will use the IEEE templates, logos, and branding guidelines included in this skill to generate a `.pptx` file with the correct visual identity — geometric gradient backgrounds, IEEE CS logo, proper color palette, and varied slide layouts.

---

## 📦 Installation

### Option A: Drag & Drop (easiest)

1. Download the latest `.skill` file from [Releases](../../releases)
2. Drag it into any Claude.ai conversation
3. Done — the skill is now available in all your chats

### Option B: Upload manually

1. Clone this repo or download as ZIP
2. In Claude.ai, upload the entire folder or the `.skill` file
3. Claude will recognize and install it automatically

---

## 🗂️ Repository Structure

```
claude-ieee-presentations/
├── SKILL.md                          # Main skill instructions (Claude reads this)
├── README.md                         # This file (for humans)
├── LICENSE
├── assets/
│   ├── templates/
│   │   ├── ieee-cs-talk.pptx         # General CS talk / AI Talk Series
│   │   ├── ieee-workshop.pptx        # Workshop / hands-on sessions (add yours)
│   │   └── ieee-conference.pptx      # Conference paper presentations (add yours)
│   └── logos/
│       ├── ieee-cs-badge.png         # IEEE Computer Society logo
│       ├── ieee-region9.png          # IEEE Region 9 logo (add yours)
│       └── usac-sb16.png             # USAC Student Branch logo (add yours)
├── references/
│   └── template-structure.md         # Detailed template documentation
└── examples/
    └── example-prompts.md            # Example prompts to try
```

---

## 🎨 Templates Included

| Template | File | Use Case |
|----------|------|----------|
| **CS Talk** | `ieee-cs-talk.pptx` | General talks, AI Talk Series, chapter meetings |
| **Workshop** | `ieee-workshop.pptx` | Hands-on sessions, tutorials *(add your file)* |
| **Conference** | `ieee-conference.pptx` | Paper presentations, research talks *(add your file)* |

### Adding Your Own Templates

1. Place your `.pptx` file in `assets/templates/`
2. Update `references/template-structure.md` with the new template's layouts and patterns
3. Update `SKILL.md` to reference the new template
4. Re-package and share!

---

## 🤝 Contributing

We welcome contributions from any IEEE student branch or chapter! You can:

- **Add templates** for your chapter's branding
- **Add logos** for your region/section/branch
- **Improve the SKILL.md** with better prompting instructions
- **Share example prompts** that produce great results

### How to contribute

1. Fork the repo
2. Add your assets or improvements
3. Submit a Pull Request with a brief description

### Guidelines

- Templates should maintain IEEE visual identity standards
- Logos must be official IEEE assets or your chapter's approved branding
- Keep file sizes reasonable (compress images, avoid unnecessary media in templates)

---

## 📝 Example Prompts

```
"Create a 10-slide IEEE presentation about Transfer Learning.
Include: title slide, agenda, 3 concept slides, 2 application slides,
a comparison table, key takeaways, and a Q&A slide."
```

```
"Hazme un deck IEEE de 8 slides para un workshop de Docker.
Quiero slides hands-on con código y diagramas de arquitectura."
```

```
"Build an IEEE AI Talk Series presentation on Retrieval-Augmented Generation.
Target audience: undergraduate CS students. 15 minutes. Include references."
```

See [`examples/example-prompts.md`](examples/example-prompts.md) for more.

---

## ⚙️ Requirements

- A [Claude.ai](https://claude.ai) account (Free, Pro, or Team)
- Skills support enabled (available in Claude.ai settings)

---

## 📄 License

The skill code and documentation are released under the [MIT License](LICENSE).

IEEE logos and branding are property of the **Institute of Electrical and Electronics Engineers (IEEE)** and are used here under IEEE's brand guidelines for student branches and chapters. Please ensure you have appropriate authorization to use IEEE branding in your presentations.

---

## 🌎 About

This skill was created by **IEEE Computer Society USAC SB16** as part of our mission to empower student chapters with AI-powered tools for technical communication.

- 🔗 [IEEE CS USAC SB16](https://ieee.ingenieria.usac.edu.gt)
- 📧 Contact: ieee.cs@ingenieria.usac.edu.gt

---

*Made with ❤️ in Guatemala 🇬🇹*

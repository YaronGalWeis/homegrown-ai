# Homegrown AI

**Intelligence every community grows for itself.**

Homegrown AI is an open-source kit for people who want their own AI assistant: private, in their own language, running on a computer they already own. We start with Hebrew, and we're building the tools so any community can grow its own version.

> **Status: early design and concept. A prototype is in progress.** There is no installable app yet. This repository holds the vision, the plan and the first draft of the language pack format. I'd rather say that plainly than oversell it.

## Why

Most people meet AI through a few English-first apps that they rent by the month. Those apps keep people's conversations, and they often work worse in other languages. A small business owner, a retired teacher or a grandmother shouldn't have to hand over private details to a distant cloud just to get help writing a letter.

I teach non-technical Hebrew speakers to use AI, and I see this wall every week. Homegrown AI is my attempt to take it down.

## The three parts

1. **The assistant.** A local-first app for ordinary laptops and cheap small computers. It runs open models on your own machine by default. If you choose an online provider, you can use it, and switch later, without losing your memory or settings. Everything is stored as plain files you can read, back up and move. Setup is a guided conversation, not a terminal.
2. **Language packs.** An open format that lets a community grow its own language, tone and local knowledge into the assistant: greetings, forms of address, local services, words the big models get wrong. Hebrew comes first. See [docs/language-pack-spec.md](docs/language-pack-spec.md) (draft).
3. **An open Hebrew test set.** A public set of everyday tasks, with plain-language results, showing which models really serve Hebrew speakers and where they fail or refuse differently than they do in English.

## Principles

- **You own it.** Your data and settings stay on your device, in files you can open.
- **Open by default.** Code, formats, test data and teaching materials are all open licensed.
- **Made with people, not about them.** Real beginners test every step. If they get stuck, it's our bug.
- **No lock-in.** Any model, any provider, switch anytime.

## Roadmap (12 months, subject to change)

| When | Goal |
|---|---|
| Months 1–3 | Test with 30 non-technical Hebrew speakers. Draft language pack format. First Hebrew test set (about 500 tasks). Desktop alpha that runs a local model in Hebrew. |
| Months 4–6 | Guided Hebrew setup. Memory in plain files. One-click switch between local and cloud models. Beta with 100 users. |
| Months 7–9 | Templates for very small businesses (replies, bookings, quotes). Free public setup workshops. First published test set results. |
| Months 10–12 | Version 1.0 with Hebrew and English documentation. A second language pack with a partner community. A maintenance plan so the project outlives its founder. |

## How to contribute

Early days, so the most useful help is not code:

- **Try it on paper.** Read the language pack draft and tell us what's missing for your language.
- **Hebrew test items.** Suggest everyday tasks where AI tends to fail in Hebrew (open an issue).
- **Other languages.** Want to grow a pack for your community? Open an issue and tell us about it.
- **Engineers.** If you build local model tooling, we'd love your review of the design.

Please be kind and specific in issues. A code of conduct will be added with the first release.

## License

[MIT](LICENSE). Language packs and test data may use their own open licenses, stated in each pack.

## About

Created by [Yaron Gal Weis](https://yaronaiacademy.com), founder of Yaron AI Academy, where he teaches non-technical people to use AI. Homegrown AI is an independent open project. It is separate from, and does not require, any paid course or product.

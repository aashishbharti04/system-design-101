# 🤝 Contributing

Help students learn system design! Beginner-friendly and a great spot for your **first
open-source pull request**. 🎉

## Ways to contribute

- 📐 Add a new **case study** under `case-studies/` (e.g. chat app, video streaming,
  notification system, web crawler).
- 🧱 Add or sharpen a **concept** under `concepts/` (e.g. CDNs, API gateway, consistent
  hashing, microservices).
- 🔁 Improve a trade-off explanation or fix a factual slip.
- 🔗 Link new files from the tables in the [README](README.md).

## Style guide

- Keep it **interview-ready**: short, concrete, and always state the **trade-off**.
- Reuse the existing structure (requirements → estimate → API → design → deep dive →
  trade-offs for case studies).
- Plain language over jargon. Explain the *why*, not just the *what*.

## Before you open a PR

Keep CI green by running the link checker:

```bash
python tools/check_links.py
```

Then commit, push to your fork, and open a PR. Thank you! ❤️

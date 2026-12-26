# Data-to-Agent: Instant Customer Service AI

Turn your own data into a customer service agent.

Just drop in your data — FAQs, product manuals, price lists, internal documents — and the system instantly becomes a support agent that knows only your business. It answers customer questions 24/7, strictly based on the data you provided. If the answer isn't in your data, it won't make things up; it politely hands the question over to a human.

## Key features

- **Zero setup**: paste your data, your agent is live
- **Grounded answers**: replies come only from your documents, no hallucinations
- **Honest by design**: it never claims to be human, and openly identifies as an AI assistant when asked
- **Always on**: a tireless support rep for your website, day and night
- **Private by default**: this demo runs 100% in the browser — your data never leaves the page

## Quick start

Open `index.html` in any browser. No build step, no server, no dependencies.

1. Add entries on the left (a title + the facts/answer), or click **Load sample data**.
2. Ask questions on the right and watch your agent answer from your data.
3. Try asking it *"Are you a human?"* — it will honestly tell you it is an AI assistant.

## How it works

The demo uses lightweight keyword retrieval (character bigrams + word matching, so it works for English and CJK text) to find the most relevant entry and reply with it. Unknown questions fall back to a human hand-off message instead of a made-up answer.

For production use, the same architecture scales up with embeddings / a vector database and an LLM rewriter on top of the retrieval layer — the rules stay the same: **grounded in your data, honest about being an AI.**

## The identity rule

This project follows a simple principle for AI agents that talk to customers:

- Don't announce "I am an AI" in every message.
- **Never** claim to be human.
- When asked directly, admit it immediately.

## License

MIT

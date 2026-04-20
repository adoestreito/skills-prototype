# LinkedIn — R.A.G. Against the machine (professional)

New on the blog: **R.A.G. Against the machine**

Large language models can absorb enormous corpora, but “know everything” is not always what you need. Sometimes the goal is a focused system: local, fast to iterate, and honest about what it should and should not claim.

One tension is **context**. Models with huge windows tempt you to paste everything into every turn. That works until you count the cost: recomputing the same material again and again, burning time and compute for little gain.

**Retrieval-augmented generation (RAG)** flips the arrangement. You prepare your sources once: split them into chunks, embed them, store them. When someone asks a question, you **retrieve** what is semantically relevant, **inject** only that into the prompt, and let the model answer from grounded snippets instead of from sheer breadth of pasted text. The system is designed not to “trust the prompt blindly”—it goes and fetches what matters.

The practical payoff is straightforward: answers tied to your material, less room for confident invention, and a path that scales better than stuffing the entire library into every request.

I wrote up the intuition and a small reference implementation here: https://github.com/adoestreito/RAG-against-the-machine

Full post: https://blog.adoestreito.com/

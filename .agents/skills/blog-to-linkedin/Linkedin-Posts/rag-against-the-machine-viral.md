# LinkedIn — R.A.G. Against the machine (high reach)

Your LLM does not need the whole internet in the prompt.

Every. Single. Time.

Yes—some models can hold *Lord of the Rings* **and** *The Hobbit* in context. Cool demo. Expensive habit if you are re-feeding the same chunks on every question.

Here is the move people actually ship:

**Chunk → embed → store → retrieve → then generate.**

That is RAG: retrieval-augmented generation. You do not ask the model to “just know.” You give it **the right paragraphs** at question time. Less theater. More signal.

Fine-tuning a specialist? Valid—also slow and costly for a lot of experiments.

RAG? Often the fast path when you want **local**, **iterative**, **grounded** answers—and fewer hallucinations dressed up as confidence.

I wrote a short post and put a tiny repo behind it: https://github.com/adoestreito/RAG-against-the-machine

If you have shipped RAG in production: what broke first—chunking, embeddings, or evaluation?

https://blog.adoestreito.com/

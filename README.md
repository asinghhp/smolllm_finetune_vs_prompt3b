This Colab notebook runs the short-paper experiment: Prompt-Engineered 3B vs Fine-Tuned SmolLM2-360M

Research question:
How many labelled examples are required before a fine-tuned SmolLM2-360M model outperforms a carefully prompt-engineered 3B model?

Main experiment:

Prompt-engineered 3B model baseline
SmolLM2-360M fine-tuned with 50, 200, 500, 1000, 3000, and 10000 labelled examples
Accuracy, macro-F1, inference time, training time, GPU memory
Crossover-point summary and learning-curve plots
Recommended datasets:

imdb
ag_news
You can also use trec, but note that TREC has fewer than 10,000 training examples, so the 10,000 budget cannot be used exactly.

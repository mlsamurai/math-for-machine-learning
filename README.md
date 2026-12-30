# Math for modern machine learning

A free course on the mathematics behind today's models. Every lesson begins with something odd that a real model does,
works out the mathematics behind it and checks the formula on weights that anyone can download, such as Qwen3 or
GPT-2.

The first lesson opens the technical report of Kimi K2 at the page with the formulas, and the page can't be read. The
last lesson opens it again and reads it line by line. You need to read Python and remember school algebra; derivatives,
probability and matrices are explained from the beginning, when their turn comes.

Every lesson is a notebook that runs on Kaggle or Colab, and a post on
[modelsofmind.com](https://modelsofmind.com/teaching/math-for-machine-learning/) with all of its outputs, figures and
short films. The posts are also there in [Russian](https://modelsofmind.com/ru/teaching/math-for-machine-learning/) and
[Spanish](https://modelsofmind.com/es/teaching/math-for-machine-learning/).

## Lessons

### Part 1. Linear algebra

| | Lesson | Notebook |
|---|---|---|
| 1 | [Dot products and cosine similarity in 4,096 dimensions](https://modelsofmind.com/blog/2026/math-for-ml-01-dot-products/)<br>Films and a viewer on squared paper, cosines of random pairs in the embedding tables of Qwen3-0.6B and Qwen3-8B, random vectors in 3 to 4,096 dimensions, a random projection that keeps the cosines, three embedding models under one threshold, and the largest attention scores of GPT-2. | [Kaggle](https://www.kaggle.com/code/qmarva/math-for-ml-01-dot-products-and-cosines) · [Colab](https://colab.research.google.com/github/mlsamurai/math-for-machine-learning/blob/main/notebooks/colab/m01_dot_products.ipynb) |
| 2 | [Matrix multiplication and einsum in a Transformer](https://modelsofmind.com/blog/2026/math-for-ml-02-matrix-multiplication/)<br>One product read by cells, rows, columns and sheets, the price of one token of Qwen3-0.6B, a GPT-2 head that turns Monday into Tuesday, einsum in twenty lines, the attention of Qwen3 rewritten in einsum, the cost of attention with two orders of brackets, Strassen on a clock, and AlphaEvolve's 48 multiplications checked with one line. | [Kaggle](https://www.kaggle.com/code/qmarva/math-for-ml-02-matrix-multiplication-and-einsum) · [Colab](https://colab.research.google.com/github/mlsamurai/math-for-machine-learning/blob/main/notebooks/colab/m02_matrix_multiplication.ipynb) |
| 3 | [Eigenvectors, PCA and the ring of weekdays inside a language model](https://modelsofmind.com/blog/2026/math-for-ml-03-eigenvectors-pca/)<br>Four weeks of coffee and deadlines seen from every direction, the power method and PCA in twenty lines, 5,000 tokens of GPT-2 in one picture, the ring of weekdays and months, the curves that PCA draws from random walks, the same ring in 120,000 news items, and an experiment that turns the ring inside the running model. | [Kaggle](https://www.kaggle.com/code/qmarva/math-for-ml-03-eigenvectors-and-pca) · [Colab](https://colab.research.google.com/github/mlsamurai/math-for-machine-learning/blob/main/notebooks/colab/m03_eigenvectors_pca.ipynb) |
| 4 | Singular value decomposition and the noise in trained weights | coming |
| 5 | The Fourier transform and how a network learns to add | coming |

### Part 2. Probability and information

| | Lesson | Notebook |
|---|---|---|
| 6 | The central limit theorem and error bars for LLM benchmarks | coming |
| 7 | Maximum likelihood, softmax and where cross-entropy comes from | coming |
| 8 | Entropy, KL divergence and text compression with a language model | coming |

### Part 3. Calculus and optimization

| | Lesson | Notebook |
|---|---|---|
| 9 | The chain rule and backpropagation from scratch in Python | coming |
| 10 | The Hessian, curvature and the edge of stability | coming |
| 11 | Stochastic gradient descent, momentum and Adam | coming |
| 12 | Matrix norms and the Muon optimizer | coming |
| 13 | Floating-point arithmetic and why temperature 0 gives different answers | coming |

### Part 4. Scale

| | Lesson | Notebook |
|---|---|---|
| 14 | Variance, weight initialization and muP | coming |
| 15 | The bias–variance tradeoff and double descent | coming |
| 16 | Scaling laws and how Chinchilla corrected Kaplan | coming |

### Part 5. Generation, reward and what is inside

| | Lesson | Notebook |
|---|---|---|
| 17 | Diffusion models and the math of reversing noise | coming |
| 18 | Flow matching and optimal transport | coming |
| 19 | The policy gradient theorem, PPO and GRPO | coming |
| 20 | Sparsity, superposition and sparse autoencoders | coming |

### Part 6. The paper

| | Lesson | Notebook |
|---|---|---|
| 21 | Reading the math of the Kimi K2 paper line by line | coming |

## What is here

`notebooks/` holds every lesson twice, for Colab and for Kaggle, and `assets/` the figures and covers they show. The
notebooks install their small helper package, `tfs`, from
[the first course's repository](https://github.com/mlsamurai/transformers-from-scratch/tree/main/src/tfs), and download
the models and data at run time from their original sources, each under its own licence: Qwen3 (Apache-2.0), GPT-2 (MIT),
the embedding models and sentence pairs of lesson 1 from the Hugging Face Hub, AlphaEvolve's published results
(Apache-2.0) for lesson 2, and the AG News collection for lesson 3.

## Citing

[CITATION.cff](CITATION.cff) has the reference; GitHub shows it under "Cite this repository".

## License

[MIT License](LICENSE).

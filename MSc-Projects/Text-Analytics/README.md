[MSc projects](../)

# Text Analytics · Neural network architectures for NLP

How much does a model gain from reading words in context? These five team projects start with next-word probabilities and then compare four approaches to classifying movie reviews and tagging individual words.

**Start with [the BERT experiments](Assignment6/)** for the comparison across architectures. In the final notebook’s summary, BERT scored 0.9264 on tagging against 0.8720 for the BiLSTM. On sentiment, the gap between BERT and a TF-IDF multilayer perceptron was just 0.0032.

## Projects

| Assignment | Research question | Code |
| --- | --- | --- |
| [01 · Language models](Assignment1/) | Does a longer history lower perplexity on the Brown corpus? | [Notebook](Assignment1/analysis.ipynb) |
| [03 · Feedforward networks](Assignment3/) | How do sparse features compare with word embeddings? | [Notebook](Assignment3/analysis.ipynb) |
| [04 · Recurrent networks](Assignment4/) | How well do bidirectional GRUs and LSTMs capture context? | [Notebook](Assignment4/analysis.ipynb) |
| [05 · Convolutional networks](Assignment5/) | Can stacks of short filters compete with recurrent models? | [Notebook](Assignment5/analysis.ipynb) |
| [06 · BERT](Assignment6/) | How much of the pretrained encoder needs to change? | [Notebook](Assignment6/analysis.ipynb) |

Each project includes an English guide and a Greek-language report. The numbering follows the original coursework.

## Test macro-F1

| Model family | Movie review sentiment | English part-of-speech tagging |
| --- | ---: | ---: |
| Majority class / most frequent tag | 0.3333 | 0.7867 |
| TF-IDF MLP / window MLP with LayerNorm | 0.8900 | 0.8620 |
| BiGRU with attention / BiLSTM | 0.8730 | 0.8720 |
| Stacked CNN | 0.7967 | 0.8613 |
| **BERT, full fine-tuning** | **0.8932** | **0.9264** |

These are the historical comparisons in [Assignment 6](Assignment6/analysis.ipynb). The individual guides use their own recorded runs. Some baselines were retrained or rounded across assignments, so small differences should be interpreted cautiously. Macro-F1 weights each class equally. Assignment 1 measures perplexity separately.

## Running the notebooks

Open an assignment in Google Colab using its guide, or start JupyterLab from this directory in a fresh Python environment.

```bash
python -m pip install -r requirements.txt
python -m jupyter lab
```

Run cells in order with a fresh kernel per notebook. The notebooks download [NLTK corpora](https://www.nltk.org/data.html), [UD English EWT](https://github.com/UniversalDependencies/UD_English-EWT), pretrained embeddings or [BERT](https://huggingface.co/google-bert/bert-base-uncased) as needed. Allow several GB of memory and disk for Word2Vec. A GPU is recommended for neural training.

Assignments 5 and 6 use Linux shell commands including `wget`. Colab or Linux is the simplest setup. The dependency list reflects notebook imports. Package versions and upstream data can change, so reruns may produce different scores.

## Contributors

Νέγκι Χότζα and Γιώργος Κωστόπουλος collaborated on all five assignments. Αποστόλης Βελαόρας joined for Assignments 3–6.

[Text Analytics](../) / Assignment 1

# N-gram language models

[View notebook](analysis.ipynb) · [Open in Colab](https://colab.research.google.com/github/negiht/Academic-Portfolio/blob/main/MSc-Projects/Text-Analytics/Assignment1/analysis.ipynb) · [Report in Greek (DOCX)](report.docx) · [Setup](../#running-the-notebooks)

## Does an extra word of history help?

We trained bigram and trigram models on the **lore** category of the Brown corpus. Laplace smoothing adds a count to every possible continuation. Kneser–Ney discounts observed counts and uses the diversity of previous contexts to estimate how likely a word is as a continuation.

| Smoothing | Bigram perplexity | Trigram perplexity |
| --- | ---: | ---: |
| Laplace | 64.0617 | 178.5000 |
| Kneser–Ney | **35.2165** | 35.2698 |

Lower perplexity is better. The two Kneser–Ney models were nearly tied, while the Laplace trigram struggled with sparse contexts. The report contains the recorded scores. The notebook also generates text and measures vocabulary diversity.

**Run** on CPU with NLTK. The first cells download Brown.

**Team** · Νέγκι Χότζα · Γιώργος Κωστόπουλος

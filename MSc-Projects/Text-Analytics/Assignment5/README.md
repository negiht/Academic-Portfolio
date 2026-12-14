[Text Analytics](../) / Assignment 5

# Stacked convolutional networks

[View notebook](analysis.ipynb) · [Open in Colab](https://colab.research.google.com/github/negiht/Academic-Portfolio/blob/main/MSc-Projects/Text-Analytics/Assignment5/analysis.ipynb) · [Report in Greek (PDF)](report.pdf) · [Setup](../#running-the-notebooks)

## How far can local word patterns take a classifier?

We stacked convolutional layers to combine local patterns across wider spans. The selected sentiment model uses Word2Vec and filters of width 3, 4 and 5. The tagger uses GloVe and widths 2, 3 and 4.

| Model | Development macro-F1 | Test macro-F1 | Test PR-AUC |
| --- | ---: | ---: | ---: |
| Movie reviews · 2 layers | 0.7829 | 0.7967 | 0.8326 |
| UD English EWT · 3 layers | 0.8581 | 0.8613 | 0.9049 |

The CNN came close to the recurrent tagger, but missed every example of the rare X tag in the test set. The per-class report shows why aggregate scores alone can hide a failure mode.

**Run** in Colab or Linux with `wget`. Inspect the per-tag classification report alongside the final comparison tables.

**Team** · Νέγκι Χότζα · Γιώργος Κωστόπουλος · Αποστόλης Βελαόρας

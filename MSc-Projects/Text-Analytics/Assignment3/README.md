[Text Analytics](../) / Assignment 3

# Feedforward networks

[View notebook](analysis.ipynb) · [Open in Colab](https://colab.research.google.com/github/negiht/Academic-Portfolio/blob/main/MSc-Projects/Text-Analytics/Assignment3/analysis.ipynb) · [Report in Greek (PDF)](report.pdf) · [Setup](../#running-the-notebooks)

## Which text representation works best for each prediction?

For sentiment, we compared bag-of-words counts, TF-IDF and averaged Word2Vec vectors on NLTK movie reviews. For tagging, each prediction uses a window of words from UD English EWT. The experiments vary hidden layers, dropout and normalization.

| Selected experiment | Development macro-F1 | Test macro-F1 |
| --- | ---: | ---: |
| Sentiment · hidden sizes 512 and 256, dropout 0.3 | 0.8332 | 0.8567 |
| Tagging · linear window classifier | 0.8523 | 0.8607 |

The linear tagger beat the most-frequent-tag baseline (0.7867). Averaging three linear models yielded 0.8559, so the ensemble added computation without improving this test score.

**Run** with enough RAM for pretrained vectors. Look for the hidden-size and dropout grid and the final model summary to inspect selection on the development set.

**Team** · Νέγκι Χότζα · Γιώργος Κωστόπουλος · Αποστόλης Βελαόρας

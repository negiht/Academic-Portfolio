[Text Analytics](../) / Assignment 4

# Bidirectional recurrent networks

[View notebook](analysis.ipynb) · [Open in Colab](https://colab.research.google.com/github/negiht/Academic-Portfolio/blob/main/MSc-Projects/Text-Analytics/Assignment4/analysis.ipynb) · [Report in Greek (PDF)](report.pdf) · [Setup](../#running-the-notebooks)

## Where does sequence context help?

We used a bidirectional GRU with self-attention to pool movie reviews into one prediction. For UD English EWT, a bidirectional LSTM produces a separate prediction at each token.

| Development-selected model | Development macro-F1 | Test macro-F1 |
| --- | ---: | ---: |
| Sentiment · 2-layer BiGRU, 64 hidden units | 0.9033 | 0.8733 |
| Tagging · 2-layer BiLSTM, 128 hidden units | 0.8671 | 0.8715 |

The BiLSTM improved on the retrained window MLP (0.8620). On sentiment, logistic regression with TF-IDF (0.8800) held a small lead over the BiGRU.

**Run** with a GPU if available. The final cells plot loss curves, per-tag F1 and a confusion matrix.

**Team** · Νέγκι Χότζα · Γιώργος Κωστόπουλος · Αποστόλης Βελαόρας

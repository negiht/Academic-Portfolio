[Text Analytics](../) / Assignment 6

# Fine-tuning BERT

[View notebook](analysis.ipynb) · [Open in Colab](https://colab.research.google.com/github/negiht/Academic-Portfolio/blob/main/MSc-Projects/Text-Analytics/Assignment6/analysis.ipynb) · [Report in Greek (DOCX)](report.docx) · [Setup](../#running-the-notebooks)

## How much of BERT should be trainable?

We used `bert-base-uncased` with a sequence classification head for movie reviews and a token classification head for UD English EWT. Three training strategies isolate the effect of updating the encoder.

| Trainable layers | Sentiment development macro-F1 |
| --- | ---: |
| Classification head only | 0.6655 |
| Upper six encoder blocks and head | 0.8767 |
| Full model | **0.9067** |

Full fine-tuning reached **0.8932 test macro-F1 on sentiment** and **0.9264 on tagging**. Tagging accuracy was 0.9734, but the X tag had only 42 examples and recall of 0.1667. This gap illustrates why the evaluation includes macro-F1.

**Run** in a GPU runtime with internet access. The notebook downloads the tokenizer and model weights, aligns word labels with subwords and ignores positions marked `-100` during evaluation.

**Team** · Νέγκι Χότζα · Γιώργος Κωστόπουλος · Αποστόλης Βελαόρας

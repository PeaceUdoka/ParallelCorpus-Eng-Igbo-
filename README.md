# Parallel Corpus 

### DataSet

The dataset was obtained from this [repo.](https://github.com/IgnatiusEzeani/IGBONLP/tree/master)

The dataset was curated as a standard evaluation benchmark dataset for Igbo-English machine translation tasks. It contains over 10,000 English-Igbo human-level quality sentence pairs mostly from the news domain (e.g. Wikipedia, CommonCrawl, local government materials, local TV/Radio stations etc). The following cleaning and pre-processing steps were already done - normalisation, diacritic restoration, spelling correction etc. All corrections and translations were done manually. The data was already sentence aligned.

Ezeani, I., Rayson, P., Onyenwe, I., Uchechukwu, C., & Hepple, M. (2020). Igbo-english machine translation: An evaluation benchmark. arXiv preprint arXiv:2004.00648.
Machine Translation
The notebook utilizes the facebook/nllb-200-distilled-600M model from the Hugging Face Transformers library for machine translation between English and Igbo. The translation pipeline is configured for CPU-only execution.

### Tokenization
A simple tokenizer for the Igbo language is implemented, which performs basic text cleaning (lowercase, punctuation removal, stopword removal) and splits text into word tokens based on whitespace. The token counts for both English and Igbo are compared and it is observed that Engish sentences have more tokens than the Igbo translations. This could be due to the fact that English stopwords were not removed prior to tokenization.

### Evaluation
Evaluation consisted of manually evaluating the quality of the machine translations based on fluency, adequacy, and sentiment consistency. Back translation is also used as a method for qualitative assessment and it is observed that is some translations the meaning of the sentences are lost.

### Challenges Faced

The original data was in an unknown data format and ingestion in Python was a problem. The files had to be converted to `.txt` format before it could be opened and read in Python.

### Reflection

Parallel corpora make translation models more accurate and fluent. Without sentence-aligned parallel corpus, the model wouldn’t know which words or sentences in one language correspond to the other. The more examples the model sees, the better it learns the complex relationships between words, phrases, grammar, and context in both languages.

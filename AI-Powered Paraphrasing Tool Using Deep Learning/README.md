# AI-Powered Paraphrasing Tool Using Deep Learning

## 1. Project Overview

The **AI-Powered Paraphrasing Tool** is a Python-based application developed using Deep Learning and Natural Language Processing (NLP).

The project uses a pretrained T5 (Text-to-Text Transfer Transformer) model to generate alternative versions of user-provided text while attempting to preserve the original meaning.

In addition to paraphrase generation, the system incorporates grammar checking, spelling validation, readability analysis and semantic similarity measurement to evaluate the quality of generated text.

The complete implementation is developed in Python using Jupyter Notebook. It does not require a graphical user interface or web application.

## 2. Objectives

- Develop an automated text paraphrasing system using deep learning.
- Generate multiple paraphrased versions of input text.
- Preserve the semantic meaning of the original content.
- Evaluate generated text for grammar and spelling errors.
- Analyse text readability.
- Measure semantic similarity between original and generated sentences.
- Automatically select a suitable paraphrase using a candidate-ranking mechanism.

## 3. Technologies Used

| Technology | Purpose |
|---|---|
| Python | Main programming language |
| PyTorch | Deep learning framework |
| Hugging Face Transformers | Loading and using the pretrained T5 model |
| T5 Transformer | Paraphrase generation |
| SentencePiece | Tokenization support |
| LanguageTool | Grammar checking |
| PySpellChecker | Spelling validation |
| Sentence Transformers | Semantic similarity |
| Scikit-learn | Cosine similarity calculation |
| Textstat | Readability analysis |
| Pandas | Evaluation results and data handling |
| NumPy | Numerical operations |

## 4. Deep Learning Model

The project uses the pretrained model:

**Model:** `Vamsi/T5_Paraphrase_Paws`

T5 stands for Text-to-Text Transfer Transformer. It follows an encoder-decoder architecture in which both input and output are represented as text.

The model processes the input sentence and generates a paraphrased version using contextual information.

The Hugging Face Transformers library is used to load the tokenizer and pretrained model.

## 5. System Workflow

The system follows these steps:

1. Accept input text from the user.
2. Add a paraphrasing instruction to the input.
3. Tokenize the text using the T5 tokenizer.
4. Pass the encoded input to the pretrained T5 model.
5. Generate three paraphrase candidates using sampling.
6. Clean unnecessary spaces and formatting issues.
7. Check grammar using LanguageTool.
8. Check spelling using PySpellChecker.
9. Calculate readability using Textstat.
10. Measure semantic similarity using Sentence Transformers.
11. Calculate a ranking score for each candidate.
12. Select and display the highest-ranked candidate.

## 6. Project Features

### A. Multiple Paraphrase Generation
Generates multiple alternative sentences using the T5 Transformer model.

### B. Grammar Checking
Uses LanguageTool to identify grammatical and punctuation issues.

### C. Spelling Validation
Uses PySpellChecker to identify potentially misspelled words and suggest corrections.

### D. Readability Analysis
Uses the Flesch Reading Ease score from Textstat to estimate how easy or difficult the generated text is to read.

### E. Semantic Similarity
Uses the `sentence-transformers/all-MiniLM-L6-v2` model to generate sentence embeddings.

Cosine similarity is calculated between the original and paraphrased sentences to estimate how closely their meanings are related.

### F. Candidate Ranking
A ranking mechanism evaluates generated candidates using semantic similarity, grammar errors and spelling errors.

The candidate with the highest score is selected as the final output.

## 7. Installation and Setup

### Step 1: Clone the Repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

Navigate to the project directory:

```bash
cd AI-Powered-Paraphrasing-Tool
```

### Step 2: Install Required Libraries

```bash
pip install torch transformers sentencepiece nltk language-tool-python pyspellchecker sentence-transformers scikit-learn textstat pandas numpy
```

### Step 3: Open the Jupyter Notebook

```bash
jupyter notebook
```

Open the project notebook:

`AI_Powered_Paraphrasing_Tool_Using_Deep_Learning.ipynb`

### Step 4: Execute the Notebook

Run the notebook cells sequentially.

The pretrained models will be downloaded automatically when first loaded. An internet connection is required for the initial model downloads.

The system can run on CPU or GPU, depending on the available hardware.

## 8. Sample Input and Output

**Original Input:**

Artificial intelligence is transforming the modern world by automating tasks and improving decision-making processes.

**Example Generated Paraphrase:**

Artificial intelligence is altering the modern world by automating tasks and improving decision-making processes.

*Note: Actual generated outputs may vary because the model uses sampling-based text generation.*

## 9. Evaluation Metrics

The system evaluates paraphrased text using the following metrics:

| Metric | Description |
|---|---|
| Semantic Similarity | Estimates meaning preservation |
| Grammar Errors | Counts issues detected by LanguageTool |
| Spelling Errors | Counts potentially misspelled words |
| Readability Score | Estimates reading difficulty |
| Exact Match Rate | Identifies outputs identical to original sentences |
| Word Change Ratio | Estimates differences between original and generated word sequences |

## 10. Experimental Results

The initial implementation was tested using three sample sentences covering education, environment and technology.

The recorded evaluation results were:

| Evaluation Metric | Result |
|---|---:|
| Total Test Samples | 3 |
| Average Semantic Similarity | 0.9939 |
| Exact Match Rate | 66.67% |
| Average Word Change Ratio | 3.33% |

### Result Interpretation

The system achieved a high average semantic similarity score, indicating strong similarity between the original and generated sentences.

However, the exact match rate of 66.67% indicates that the system sometimes reproduces the original input instead of generating sufficiently different wording.

Therefore, the initial results demonstrate meaning preservation but also highlight the need for improved paraphrase diversity.

These are preliminary results from a small test set and should not be interpreted as a definitive accuracy or originality measurement.

## 11. Limitations

1. The model may sometimes generate sentences that are almost identical to the original input.
2. Some generated candidates may contain grammatical errors.
3. Readability scores may be unreliable for short sentences and technical vocabulary.
4. Semantic similarity does not guarantee factual correctness.
5. The candidate-ranking mechanism uses manually selected weights.
6. The current evaluation uses a limited number of test samples.
7. Word change ratio does not directly measure plagiarism or originality.

## 12. Future Improvements

- Experiment with more advanced Transformer models.
- Improve paraphrase diversity while preserving semantic meaning.
- Introduce larger datasets containing original sentences and reference paraphrases.
- Integrate BLEU, ROUGE and BERTScore for additional evaluation.
- Develop a more reliable candidate-ranking mechanism.
- Improve performance through GPU acceleration.
- Extend support to longer paragraphs and multiple languages.
- Conduct more extensive testing using a larger evaluation dataset.

## 13. Conclusion

The AI-Powered Paraphrasing Tool demonstrates the application of Transformer-based deep learning and Natural Language Processing techniques for automated text paraphrasing.

By integrating the pretrained T5 model with grammar checking, spelling validation, readability analysis and semantic similarity measurement, the project provides a complete workflow for generating and evaluating alternative text.

The experimental results demonstrate strong semantic similarity while highlighting the importance of improving paraphrase diversity and originality.

The project provides a foundation for further development of intelligent text-rewriting applications.

## 14. Project Structure

```text
AI-Powered-Paraphrasing-Tool_Using_Deep_Learning/
│
├── AI_Powered_Paraphrasing_Tool_Using_Deep_Learning.ipynb
├── README.md
```

## 15. Author

Developed as a Deep Learning and Natural Language Processing project using Python, PyTorch and Hugging Face Transformers.

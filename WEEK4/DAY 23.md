Introduction to Generative AI & Transformers

---

## 🧩 Learning Objective

- Gain a high-level understanding of Transformer architectures (e.g., GPT, BERT) and their impact on modern AI.

---

## 📚 Study Materials

- **Article:** [The Illustrated Transformer](http://jalammar.github.io/illustrated-transformer/)
- **Video:** [What are Generative AI models?](https://youtu.be/cZaNf2rA30k?si=gA0pTSN6pWAmNuYg) by Google Cloud
- **Resource:** [Hugging Face Transformers](https://huggingface.co/docs/transformers/index) (Explore the documentation and models)

---

## 💻 Exercise

Use the `pipeline` function from Hugging Face Transformers to perform a simple NLP task (such as sentiment analysis or text summarization) with a pre-trained model.

**Example (Python):**
```python
from transformers import pipeline

# Sentiment analysis
nlp = pipeline("sentiment-analysis")
result = nlp("I love learning about AI and transformers!")
print(result)
```

---

## ❓ Discussion Question

- What excites you most about the rapid evolution of generative AI?
- What ethical concerns or societal impacts should we consider as these models become more advanced?

---

## 🚀 Optional Challenge

Pick a specific NLP task and fine-tune a pre-trained Transformer (such as DistilBERT) from Hugging Face on a relevant dataset. Document and share your process and results.
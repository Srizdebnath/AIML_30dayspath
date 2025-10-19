Recurrent Neural Networks (RNNs) & LSTMs

## 🧩 Learning Objective
Gain an understanding of how RNNs and LSTMs process sequential data and why they are essential for such tasks.

## 📚 Study Material
- **Article:** [An Illustrated Guide to LSTMs and GRUs](https://www.freecodecamp.org/news/the-ultimate-guide-to-recurrent-neural-networks-in-python/)  
- **Tutorial:** [Text Generation with an RNN (TensorFlow Official Docs)](https://www.tensorflow.org/text/tutorials/text_generation)

## 💻 Exercise
Implement a basic LSTM-based sentiment analysis model using Keras on a movie reviews dataset (such as IMDB).  
*Hint: Preprocess the text data, create a vocabulary, and use `tf.keras.layers.Embedding` followed by an `LSTM` layer.*

## ❓ Discussion Question
What are real-world examples of sequential data? Why are standard feed-forward neural networks not well-suited for these problems, and how do RNNs or LSTMs address their shortcomings?

## 🚀 Optional Challenge
Complete the TensorFlow text generation tutorial (linked above) and train a model to generate text in the style of Shakespeare or another chosen author.
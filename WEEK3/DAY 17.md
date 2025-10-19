Activation Functions, Loss Functions & Optimizers

🧩 Learning Objective  
Understand how activation functions, loss functions, and optimizers enable neural networks to learn and make accurate predictions.

📚 Study Materials  
- [Article] [Activation Functions in Neural Networks](https://www.v7labs.com/blog/neural-networks-activation-functions)  
- [Article] [A Comprehensive Guide to Loss Functions in Deep Learning](https://arxiv.org/html/2504.04242v1)  
- [Video] 3Blue1Brown: [Gradient descent, how neural networks learn](https://www.youtube.com/watch?v=IHZwWFHWa-w)

💻 Exercise  
Using your Keras model from yesterday, change the activation function in the hidden layer(s) from `'relu'` to `'sigmoid'`, and the optimizer from `'adam'` to `'sgd'`. Retrain the model. Compare the training speed (epochs until convergence) and final accuracy of the new configuration with your original model.

❓ Discussion  
Why is the ReLU activation function typically preferred over the sigmoid function in hidden layers of deep neural networks? Discuss both theoretical and empirical reasons.

🚀 Optional Challenge  
Using NumPy only, implement the sigmoid and ReLU activation functions. Plot their outputs for inputs in the range -10 to 10 using matplotlib.
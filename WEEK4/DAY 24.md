Model Evaluation & Hyperparameter Tuning

🧩 Learning Objective  
Understand effective methods to evaluate your models and optimize their performance by tuning hyperparameters.

📚 Study Material  
- Article: [How to Tune Hyperparameters for Machine Learning Algorithms]  (https://www.geeksforgeeks.org/machine-learning/hyperparameter-tuning/)
- Documentation: [scikit-learn GridSearchCV] (https://scikit-learn.org/stable/modules/generated/sklearn.model_selection.GridSearchCV.html)

💻 Exercise  
Choose one of the machine learning models you created in Week 2 (such as a RandomForestClassifier). Apply scikit-learn's GridSearchCV to perform automatic hyperparameter search (e.g., adjusting n_estimators and max_depth). Evaluate and report the best combination found.

❓ Discussion Question  
Describe the difference between a model's parameters (e.g., weights in a neural network) and its hyperparameters (e.g., learning rate, number of trees). Why is it important to avoid using your test set when tuning hyperparameters?

🚀 Optional Challenge  
Write your own implementation of k-fold cross-validation using NumPy and standard Python (without using scikit-learn's cross_val_score or KFold). Reflect on how it works and compare your results with scikit-learn's implementation.
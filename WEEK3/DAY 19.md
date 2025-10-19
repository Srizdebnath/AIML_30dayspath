Transfer Learning with Pre-trained Models

🧩 Learning Objective  
Understand how to use pre-trained neural networks to achieve strong results on new, smaller datasets by transferring learned features.

📚 Study Materials  
- [Guide] [Transfer learning & fine-tuning (Official TensorFlow Docs)](https://www.tensorflow.org/guide/keras/transfer_learning)  
- [Article] [The Ultimate Guide to Transfer Learning](https://www.v7labs.com/blog/transfer-learning-guide)

💻 Exercise  
Build an image classifier for the "Cats vs. Dogs" dataset using a pre-trained model from `tf.keras.applications` (such as VGG16 or MobileNetV2).  
- Load the pre-trained model and freeze its convolutional base.  
- Add a new classification head suitable for binary classification.  
- Train only the classification head while keeping the base frozen.

❓ Discussion  
Why does transfer learning often produce good results when training data is limited? What aspects of a pre-trained model make this possible?

🚀 Optional Challenge  
Try "fine-tuning": unfreeze the last few layers of the pre-trained base and retrain them (along with the new head) using a very low learning rate. Does this lead to improved accuracy on your validation set?
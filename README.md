# jerimetagalog-LW4-Improving-CNN-Performance

Google colab Link:https://drive.google.com/drive/folders/1_J1d_u43veZ-d7q60y_4MQh4-oTNpfnj?usp=drive_link


A. Model Evaluation Analysis

1. What were the weakest-performing classes based on the confusion matrix?
The weakest-performing classes were those with the highest misclassification rates in the confusion matrix. These classes showed more incorrect predictions compared to others, often due to visual similarities with neighboring categories. This indicates that the model had difficulty distinguishing between certain features, suggesting a need for better feature extraction or additional training data for those categories.

2. How did Precision, Recall, and F1-score vary across classes?
Performance metrics varied depending on class complexity. Classes with clear visual features generally achieved higher Precision, Recall, and F1-scores, while visually similar or imbalanced classes showed lower scores. Precision measured prediction correctness, Recall measured detection completeness, and F1-score balanced both. Variations revealed which classes required further optimization.

3. What does a low recall indicate in your model?
Low recall indicates that the model missed many true instances of a class, producing a high number of false negatives. This means the model struggled to detect all relevant samples, which may reduce reliability in practical applications where complete detection is important.

4. How does AUC score reflect model performance compared to accuracy?
AUC score provides a broader evaluation by measuring the model’s ability to separate classes across different decision thresholds. Unlike accuracy, which only measures overall correct predictions, AUC reflects classification robustness even when datasets are imbalanced. A high AUC score suggests stronger predictive discrimination.

B. Model Improvement

5. How did data augmentation affect validation accuracy?
Data augmentation improved validation accuracy by exposing the model to more diverse variations of training images. Transformations such as flipping, rotation, zooming, and contrast changes helped the model generalize better to unseen data, reducing overfitting and increasing validation performance.

6. Why is Batch Normalization important in CNNs?
Batch Normalization normalizes activations within each training batch, stabilizing the learning process and improving gradient flow. This accelerates convergence, reduces sensitivity to initialization, and often improves both training speed and final performance.

7. What role did Dropout play in improving your model?
Dropout acted as a regularization technique by randomly deactivating neurons during training. This prevented the network from becoming overly dependent on specific pathways, reducing memorization and encouraging more generalized feature learning.

8. How did Early Stopping prevent overfitting?
Early Stopping monitored validation performance and terminated training once validation loss stopped improving. This prevented unnecessary training beyond the optimal point, reducing overfitting while preserving the best-performing model weights.

C. Performance Comparison

9. What improvements were observed after modifying the model?
The improved model demonstrated better validation accuracy, reduced validation loss, higher Precision, Recall, F1-score, and stronger AUC values. Confusion matrix results also showed fewer classification errors, indicating enhanced generalization and reliability.

10. Which enhancement contributed the most to performance improvement? Why?
Data augmentation and Dropout contributed significantly because they directly targeted overfitting. Data augmentation increased effective dataset variability, while Dropout improved generalization by regularizing the network. Together, these methods substantially strengthened validation performance.

11. Did the gap between training and validation accuracy decrease? Explain.
Yes, the training-validation gap decreased after applying enhancements. This smaller gap indicates improved generalization, meaning the model became less dependent on training data and more effective on unseen validation data.

D. Explainability (Grad-CAM Integration)

12. How did Grad-CAM help in understanding model predictions?
Grad-CAM visualized the regions of an image that most influenced the model’s decisions through heatmaps. This allowed for inspection of whether predictions were based on meaningful object features or irrelevant background information.

13. Did the improved model focus on more relevant regions? Provide evidence.
Yes, Grad-CAM visualizations of the improved model generally showed stronger focus on relevant object areas and less attention to background noise. This suggests that optimization techniques improved feature learning and classification reliability.

14. Why is explainability important in real-world AI applications?
Explainability is essential because it increases trust, transparency, and accountability. In critical domains such as healthcare, finance, or security, understanding why a model makes certain decisions is necessary for validation, ethical deployment, and error detection.

# InternshipTask1_Student_Score_Prediction
Excited to share my first internship project at Elevvo Pathways! 🚀 As a budding data enthusiast, I dove into analyzing a dataset of 6,600 student records to predict exam scores using machine learning. This hands-on experience allowed me to apply concepts from data visualization to advanced modeling, turning a fun task into a comprehensive learning journey.

🔍 Key Insights from Exploratory Data Analysis (using Pandas, NumPy, Seaborn, and Matplotlib):

Surprisingly, students who attended more tutorials tended to have lower scores—highlighting potential areas for further investigation into tutorial effectiveness.

Strong positive correlations were observed between exam scores and factors like attendance and study time.

The data revealed no significant differences in average study time or performance metrics between male and female students, suggesting equal potential across genders.

The dataset exhibited some skewness and outliers, likely due to exceptionally high-performing students.

📈 Modeling Approach (leveraging Scikit-learn, TensorFlow, and Keras):

Started with simple Linear Regression on study hours, then compared it to Polynomial Regression for better capturing non-linear patterns.

To utilize the full dataset, I dropped low-correlation features (those with negative or near-zero correlation to exam scores) and preprocessed the rest using Ordinal Encoding, One-Hot Encoding, and Robust Scaling to handle outliers effectively.

Built end-to-end pipelines for model deployment readiness.

Experimented with multiple algorithms: Linear Regression, Lasso, Ridge, SGDRegressor, and ensemble methods like Bagging Regressor. Hyperparameter tuning via GridSearchCV and feature selection techniques yielded consistent results across models, with minimal differences in accuracy.

Ventured into Artificial Neural Networks (ANNs) with techniques like Dropout, PReLU activation, Batch Normalization, and varying layers/neurons—but limited data size capped improvements over traditional models.

While the models achieved solid performance, this project reinforced the importance of data quality and quantity in ML. Grateful for the opportunity to push boundaries and learn—eager for feedback from the community! What's your go-to technique for handling outliers in regression tasks?
 

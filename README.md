This project combines data science and sports analytics to help coaches and medical staff identify players at risk — and ultimately make better data-driven decisions to prevent injuries.
🔍 Project Overview

  The dataset included multiple aspects of player health and performance such as:
  
  Age, Height, Weight
  
  Strength, Speed, Agility, Balance
  
  Training Hours, Matches Played, and Injury History
  
  Lifestyle indicators like Sleep Hours, Stress, and Nutrition Quality
  
  I began with a data analysis phase — cleaning the dataset, handling missing values, and performing exploratory data analysis (EDA) to find trends and correlations.
  Some interesting insights emerged — for example, players with low flexibility and high fatigue had significantly higher injury rates.


  📊 Data Analysis Highlights

  During the EDA phase, I focused on identifying relationships between player metrics and injury likelihood.

  Visualized data distributions, correlations, and injury trends using Pandas, Matplotlib, and Seaborn, which helped in feature selection and understanding player risk factors.

  
  
🧠 Techniques and Workflow

  🔹 Feature Engineering:
  Created meaningful new features such as BMI (Body Mass Index) to represent physical fitness and performance load. I also standardized numerical variables to ensure the model treated all features equally.
  
  🔹 Encoding Categorical Data:
  Used One-Hot Encoding for the ‘Position’ feature to allow the model to understand categorical data (e.g., Goalkeeper, Defender, Midfielder, Forward) without introducing bias.
  
  🔹 Feature Scaling:
  Applied StandardScaler to normalize all numeric inputs. This ensured better convergence and consistent performance, especially important for algorithms like SVM.
  
  🔹 Model Training :
  Trained a Support Vector Machine (SVM) , Logistic Regression (lr) , KNeighborsClassifier(KNN) ,  DecisionTreeClassifier , RandomForestClassifier , XGBoosting , Bagging , Stacking

  🔹 Grid Serach 

  🔹 Cross-Validation:
  used StratifiedKFold
  
  🔹 Model Persistence:
  Used Joblib to save the trained model, scaler, and encoder — enabling instant predictions later without retraining.
  
  🔹 Database Integration:
  Integrated the final system with SQLite, allowing all predictions (player data + model output) to be stored automatically for future analysis and tracking.


  🎯 Goal & Impact

  The ultimate goal is to support sports scientists and coaches with insights that can reduce injury risk, optimize workload, and improve overall player performance through proactive monitoring.

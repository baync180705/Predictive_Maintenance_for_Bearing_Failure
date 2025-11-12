# Predictive Maintenance for Bearing Failure

## 📘 Project Overview
This project implements a **Random Forest Classifier (RFC)** to predict bearing failures based on real-time industrial sensor data. Using a dataset of **10,000 operational samples**, the model classifies different failure modes such as *Power Failure*, *Overstrain Failure*, and *Heat Dissipation Failure*.  

The workflow includes **data preprocessing, feature engineering, model training, hyperparameter tuning**, and **real-time deployment considerations**.  

---

## 📊 Dataset Details
**Dataset:** `Dataset_predictive_maintenance.csv`  
**Samples:** 10,000  
**Features:** 10  
**Target:** `Failure Type` (multi-class categorical variable)

### **Feature Description**
| Feature | Description |
|----------|--------------|
| Type | Machine category (H, L, M) |
| Air temperature [K] | Air temperature in Kelvin |
| Process temperature [K] | Internal process temperature in Kelvin |
| Rotational speed [rpm] | Rotational speed of the bearing |
| Torque [Nm] | Torque applied |
| Tool wear [min] | Tool wear time in minutes |
| Failure Type | Target variable (6 categories) |

---

## ⚙️ Data Preprocessing

1. **Data Cleaning**
   - Removed irrelevant columns: `UDI` and `Product ID`
   - Retained only relevant operational and failure-related data

2. **Missing Values**
   - Verified that the dataset contained **no missing values**

3. **Encoding**
   - **Label Encoding** used for categorical features (`Type` and `Failure Type`)

4. **Feature Scaling**
   - Applied **StandardScaler** to normalize numerical features and prevent bias due to varying value ranges

5. **Train-Test Split**
   - Stratified split: **80% Training (8,000 samples)** and **20% Testing (2,000 samples)**

6. **Class Imbalance**
   - ‘No Failure’ = 96.5% of samples  
   - Rare failures (e.g., ‘Random Failures’, ‘Tool Wear’) had very few examples, posing a key modeling challenge.

---

## 🧠 Model Development

### **Baseline Model**
- Algorithm: Random Forest Classifier (default parameters)
- Class weight: Balanced to counteract imbalance
- **Training Accuracy:** 100%  
- **Testing Accuracy:** 98.3%  
- **Macro F1-Score:** 0.54  
- **Weighted F1-Score:** 0.98  

**Observation:**  
The baseline model performed well on the majority class but struggled with minority failures such as *Random* and *Tool Wear Failures* (0% recall).

---

## 🔍 Hyperparameter Tuning

Performed using **GridSearchCV** (3-fold cross-validation).

### **Best Parameters Found**
| Parameter | Value |
|------------|--------|
| `n_estimators` | 200 |
| `max_depth` | 20 |
| `min_samples_split` | 2 |
| `min_samples_leaf` | 1 |
| `max_features` | sqrt |

**Post-Tuning Results:**
- **Testing Accuracy:** 98.3%  
- **Macro F1-Score:** 0.54  
- **Weighted F1-Score:** 0.98  

While accuracy remained similar, recall for minority classes improved slightly.

---

## 📈 Model Interpretation

### **Feature Importance**
| Rank | Feature | Importance |
|------|----------|-------------|
| 1 | Torque [Nm] | 0.306 |
| 2 | Rotational Speed [rpm] | 0.231 |
| 3 | Tool Wear [min] | 0.164 |
| 4 | Air Temperature [K] | 0.141 |
| 5 | Process Temperature [K] | 0.130 |
| 6 | Type | 0.027 |

**Insight:**  
Torque and rotational speed were the strongest predictors of bearing health, reflecting their direct relationship with mechanical stress and performance degradation.

---

## 🧩 Confusion Matrix Highlights

- Correctly predicted **1930/1930 ‘No Failure’** cases  
- Detected **19/22 Heat Dissipation Failures** and **11/19 Power Failures**  
- Missed extremely rare classes like *Random* and *Tool Wear Failures* due to insufficient examples  

---

## 🧪 Sample Predictions
Three sample records of types H, L, and M were tested.  
All were predicted as **“No Failure”** with confidence scores between **95–98%**.

---

## 🚀 Real-Time System Integration

**1. Data Collection**  
Deploy IoT sensors on machinery to continuously record temperature, torque, speed, and wear metrics.

**2. Data Pipeline**  
Ensure real-time data undergoes the same encoding and scaling steps as training.

**3. Model Deployment**  
Deploy as a REST API using **Flask**, **FastAPI**, or via **cloud services** (AWS SageMaker / Azure ML).

**4. Alert System**  
Trigger maintenance alerts when failure probability exceeds a predefined threshold.

**5. Continuous Learning**  
Collect real-world feedback, retrain periodically, and apply **A/B testing** before full deployment.

---

## 📚 Key Insights
- Random Forest achieved **excellent generalization** and minimal overfitting.
- The imbalance severely affected recall for rare failures.
- **Torque**, **rotational speed**, and **tool wear** were identified as the top three predictors.

---

## 🧭 Future Improvements
- Implement **SMOTE** or other resampling methods to handle data imbalance.
- Collect more data for underrepresented failure classes.
- Explore ensemble or deep learning models for better recall.

---

## 🏁 Conclusion
This project demonstrates a complete **machine learning workflow for predictive maintenance**, from preprocessing to model deployment. The tuned Random Forest model achieved strong performance and interpretability, offering a reliable foundation for industrial-scale **real-time failure detection**.

---

## 🧰 Tech Stack
- **Python**
- **Pandas**, **NumPy**
- **Matplotlib**, **Seaborn**
- **Scikit-learn**
- **GridSearchCV**
- **Flask / FastAPI (for deployment)**

---

## 👨‍💻 Author
**Budhayan Chakraborty**  
*Predictive Maintenance for Bearing Failure — November 2025*

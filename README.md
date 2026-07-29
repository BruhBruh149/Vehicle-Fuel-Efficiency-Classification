# 🚗 Vehicle Fuel Efficiency Classification

A machine learning project to classify vehicle fuel efficiency based on vehicle characteristics and trip parameters. Developed as the final exam for IS411 Data Modeling course at Universitas Multimedia Nusantara.

---

## 📊 Dataset

- **Total Records**: 10,000 synthetic trip records
- **Target**: `efficiency_band` (Poor, Average, Good, Excellent)
- **Key Features**: Vehicle type, Fuel type, Trip distance, Trip duration, Average speed, Base mileage

---

## 🧠 Models Evaluated

| Model | Accuracy | Balanced Accuracy | F1 Macro |
|-------|----------|-------------------|----------|
| Dummy Classifier | 54.55% | 25.00% | 0.176 |
| Logistic Regression | 28.90% | 36.35% | 0.260 |
| Extra Trees | 81.10% | 84.61% | 0.764 |
| CatBoost | 73.35% | 80.89% | 0.714 |
| XGBoost | 88.45% | 90.76% | 0.886 |
| **Random Forest (Best)** | **90.60%** | **91.18%** | **0.892** |

---

## 🏆 Best Model: Random Forest

- **Accuracy**: 90.60%
- **Balanced Accuracy**: 91.18%
- **F1 Macro**: 0.892

---

## 🛠️ Tech Stack

- Python 3.10
- Pandas, NumPy
- Scikit-learn
- XGBoost, CatBoost
- Matplotlib, Seaborn
- Streamlit

---

## 👥 Team Members

| Name | NIM |
|------|-----|
| Kevin Augusta | 00000115470 |
| Andrew Sander Latumeten | 00000109554 |
| Muhammad Ihsan Zhafran | 00000128774 |
| Haikal Ibrahim Faturahman | 00000083556 |

---

## 📚 Course Information

- **Course**: IS411 Data Modeling
- **Semester**: Even Semester 2025/2026
- **Class**: A-EN
- **University**: Universitas Multimedia Nusantara

---

## 📝 License

This project is for educational purposes only.

---

**Built with ❤️ by Team 7**

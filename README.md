# Credit Card Fraud Detection System 💳

## 📌 Tổng quan (Overview)
Hệ thống phát hiện giao dịch gian lận sử dụng Machine Learning. Đây là bài toán phân loại điển hình với dữ liệu mất cân bằng nghiêm trọng (Imbalanced Data), yêu cầu kỹ thuật xử lý chuyên sâu để tránh bỏ sót các ca gian lận.

## 📂 Dữ liệu (Dataset)
* **Nguồn:** Kaggle Credit Card Fraud Detection.
* **Quy mô:** 1.3 triệu giao dịch.
* **Đặc điểm:** Dữ liệu bị mất cân bằng (Số ca gian lận chiếm tỷ lệ rất nhỏ so với giao dịch thường).

## 🛠 Công nghệ sử dụng (Tech Stack)
* **Python:** Scikit-Learn, Imbalanced-learn.
* **Algorithms:** Logistic Regression, Random Forest, XGBoost, Gradient Boosting, Voting Classifier.
* **Resampling:** SMOTE (Synthetic Minority Over-sampling Technique).

## 🔍 Phương pháp giải quyết (Solution)
1. **Handling Imbalance:** Sử dụng kỹ thuật **SMOTE** và **Undersampling** để cân bằng lại tập dữ liệu huấn luyện.
2. **Model Selection:** Tập trung tối ưu chỉ số **Recall** và **F1-Score** (thay vì Accuracy) để giảm thiểu việc bỏ sót kẻ gian lận (False Negatives).
3. **Ensemble Learning:** Sử dụng Voting Classifier để tổng hợp sức mạnh của nhiều mô hình.

## 📊 Kết quả thực nghiệm (Model Performance)
* **Gradient Boosting:** Đạt **F1-Score: 0.70** và **Recall: 0.64**. Đây là mô hình cân bằng tốt nhất, phù hợp để phát hiện tối đa gian lận.
* **Voting Classifier:** Đạt **Precision: 0.81**, phù hợp nếu ưu tiên giảm thiểu cảnh báo sai (False Positives) để không làm phiền khách hàng.
* **Kết luận:** Lựa chọn Gradient Boosting cho bài toán yêu cầu an ninh cao nhất.


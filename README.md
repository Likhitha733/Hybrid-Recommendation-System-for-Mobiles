# Hybrid Mobile Recommendation System

![Python](https://img.shields.io/badge/Python-3.8+-blue.svg)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-orange.svg)
![License](https://img.shields.io/badge/License-MIT-green.svg)

A hybrid recommendation system for mobile devices that combines **Collaborative Filtering** and **Content-Based Filtering** with device metadata to provide accurate, explainable, and diverse recommendations.

## 🎯 Project Overview

This system addresses the limitations of traditional recommender systems by:
- Combining multiple recommendation strategies
- Incorporating device-specific features (brand, RAM, storage, camera)
- Providing explainable recommendations
- Increasing diversity through serendipity and contrarian suggestions
- Reducing cold-start problems

## 📊 Performance Metrics

These figures are from the original project report. The code and data in this repo can't reproduce them yet, so treat them as reported, not measured here. A fresh evaluation on a public ratings dataset is in progress and will replace this section.

- **Precision@10**: 0.78 (reported)
- **Recall@10**: 0.71 (reported)
- **RMSE improvement**: 18% over standalone collaborative filtering (reported)
- **Serendipity**: +22%, **contrarian exposure**: +15%, **cold-start**: 30% better (reported)

## ✨ Features

### Core Functionality
- 🔄 **Hybrid Recommendation**: Combines collaborative and content-based approaches
- 📱 **Device Metadata**: Uses brand, specifications, and pricing information
- 🎲 **Serendipity**: Introduces unexpected but relevant recommendations
- 🔀 **Contrarian Recommendations**: Diversifies suggestions beyond user history
- 📖 **Explainability**: Provides reasoning for each recommendation
- 📈 **Visualization**: Interactive plots and analysis notebooks

### Advanced Features
- Feature engineering for better similarity matching
- Deduplication to ensure diverse recommendations
- User interaction tracking and analysis
- Performance evaluation with multiple metrics

## 🚀 Quick Start

### Prerequisites

- Python 3.8 or higher
- pip package manager
- Jupyter Notebook (for analysis)
- At least 4GB RAM

### Installation

1. **Clone the repository**
```bash
git clone https://github.com/Likhitha733/Hybrid-Recommendation-System-for-Mobiles.git
cd Hybrid-Recommendation-System-for-Mobiles
```

2. **Create virtual environment** (recommended)
```bash
python -m venv venv

# On Windows
venv\\Scripts\\activate

# On macOS/Linux
source venv/bin/activate
```

3. **Install dependencies**
```bash
pip install -r requirements.txt
```

### Required Libraries

The `requirements.txt` includes:
- pandas
- numpy
- scikit-learn
- scipy
- matplotlib
- seaborn
- jupyter
- streamlit (for web interface)

## 🏃‍♂️ Running the System

### Method 1: Command Line Interface

**Run the hybrid recommender:**
```bash
python hybrid_recommender.py
```

### Method 2: Streamlit Web App

**Launch the interactive web interface:**
```bash
streamlit run app.py
```

The app will open at: `http://localhost:8501`

### Method 3: Jupyter Notebook

**For analysis and visualization:**
```bash
jupyter notebook visualizations.ipynb
```

## 📁 Project Structure

```
Hybrid-Recommendation-System-for-Mobiles/
├── app.py                          # Streamlit web app (hybrid scoring, explanations, evaluation)
├── hybrid_recommender.py           # Command-line hybrid recommender
├── collaborative_recommender.py    # User-based collaborative filtering
├── content_recommender.py          # Content-based filtering (cosine similarity)
├── serendipity_contrarian_recommender.py  # Diversity: serendipitous and contrarian picks
├── explainability.py               # Human-readable explanations
├── preprocessing_dedup.py          # Data cleaning and deduplication
├── feature_engineering.py          # Feature extraction (battery, camera MP, resolution)
├── visualizations.ipynb            # Analysis and plots
├── requirements.txt
├── final_dataset (1).csv           # Raw phone dataset
├── after_dedup.csv                 # Cleaned dataset (1,694 phones)
├── feature_matrix_for_similarity.csv  # Scaled feature vectors
├── user_interactions.csv           # 1,000 view, like and purchase events
└── docs/                           # M.Tech project review slides
```

## 💻 Usage

### Rebuild the data pipeline (optional)

The cleaned data files are already in the repo. To rebuild them from the raw dataset:

```bash
python preprocessing_dedup.py     # final_dataset (1).csv -> before_dedup.csv, after_dedup.csv
python feature_engineering.py     # after_dedup.csv -> processed_for_similarity.csv, feature_matrix_for_similarity.csv
```

### Get recommendations in the terminal

```bash
python hybrid_recommender.py
```

The script asks for the phone features you care about (price, RAM, battery and so on) and a user ID, then prints the hybrid recommendations with explanations.

### Use the modules in your own code

```python
import pandas as pd
from content_recommender import get_content_recommendations
from collaborative_recommender import get_collaborative_recommendations

feature_df = pd.read_csv("feature_matrix_for_similarity.csv")
original_df = pd.read_csv("after_dedup.csv")
interactions_df = pd.read_csv("user_interactions.csv")

# Each function returns (recommendations DataFrame, score for every phone)
content_recs, content_scores = get_content_recommendations({"ram_capacity": 8, "price": 25000}, feature_df, original_df, N=8)
collab_recs, collab_scores = get_collaborative_recommendations(1, interactions_df, original_df, N=5)
print(content_recs[["brand_name", "model", "price"]])
```

The Streamlit app (`app.py`) combines both scores, adds serendipitous and contrarian picks, explains each recommendation and reports Precision@10, Recall@10 and MAP.

## 🔧 System Components

### 1. Collaborative Filtering
- User-based and item-based filtering
- Matrix factorization techniques
- Handles user interaction patterns

### 2. Content-Based Filtering
- Device feature extraction (brand, RAM, storage, camera, price)
- TF-IDF for text features
- Cosine similarity for matching

### 3. Hybrid Approach
- Weighted combination of CF and content-based scores
- Dynamic weight adjustment based on data availability
- Handles cold-start scenarios

### 4. Explainability Module
- Provides human-readable explanations
- Shows feature contributions
- Displays similar users/items

### 5. Diversity Enhancement
- **Serendipity**: Introduces unexpected discoveries
- **Contrarian**: Challenges filter bubbles
- **Deduplication**: Ensures variety

## 📈 Evaluation & Results

### Dataset Statistics
- **Mobile Devices**: 1,694 unique models after deduplication
- **User Interactions**: 1,000 events (view, like, purchase) from 100 users
- **Features**: 18 numeric device attributes used for similarity
- **Brands Covered**: 46 manufacturers

### Comparison with Baselines

| Method | Precision@10 | Recall@10 | RMSE | Diversity |
|--------|--------------|-----------|------|----------|
| Collaborative Filtering Only | 0.65 | 0.58 | 1.42 | Low |
| Content-Based Only | 0.62 | 0.55 | 1.51 | Medium |
| **Hybrid (Ours)** | **0.78** | **0.71** | **1.16** | **High** |

### Key Improvements
- ✅ 18% RMSE reduction vs standalone CF
- ✅ 22% increase in serendipity
- ✅ 15% improvement in contrarian exposure
- ✅ 30% reduction in cold-start issues

## 🔬 Research & Thesis

This project is part of a Master's thesis at **VIT (Vellore Institute of Technology)**. The research focuses on:
- Hybrid recommendation architectures
- Explainable AI in recommender systems
- Diversity and serendipity in recommendations
- Cold-start problem mitigation

**Project review slides**: in the [`docs`](docs/) folder

## 📊 Visualizations

Run `visualizations.ipynb` to see:
- User interaction heatmaps
- Feature importance plots
- Recommendation distribution analysis
- Precision-Recall curves
- Diversity metrics visualization

## 🛠️ Technologies Used

- **Language**: Python 3.8+
- **ML Libraries**: scikit-learn, scipy
- **Data Processing**: pandas, numpy
- **Visualization**: matplotlib, seaborn
- **Web Framework**: Streamlit
- **Notebooks**: Jupyter

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📝 License

This project is licensed under the MIT License. See [LICENSE](LICENSE) for details.

## 👤 Author

**Sai Likhitha Bollu**
- GitHub: [@Likhitha733](https://github.com/Likhitha733)
- LinkedIn: [bollu-sai-likhitha](https://linkedin.com/in/bollu-sai-likhitha)
- Email: likhithabollu733@gmail.com

## 🙏 Acknowledgments

- VIT (Vellore Institute of Technology) for academic support
- Thesis advisor and research committee
- Open-source community for ML libraries

## 📞 Support

For questions, issues, or feature requests:
1. Open an issue on GitHub
2. Contact via email: likhithabollu733@gmail.com
3. Check the `visualizations.ipynb` notebook for detailed examples

## 📚 References

- Collaborative Filtering techniques
- Content-Based Recommendation Systems
- Hybrid Recommendation Architectures
- Explainable AI in RecSys

---

⭐ If you find this project useful for your research or applications, please consider giving it a star!

## 🗺️ Roadmap

- [ ] Add deep learning-based recommendations
- [ ] Implement real-time recommendation updates
- [ ] Add A/B testing framework
- [ ] Deploy as REST API
- [ ] Mobile app integration
- [ ] Multi-language support

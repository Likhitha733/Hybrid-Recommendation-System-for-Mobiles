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

- **Precision@10**: 0.78
- **Recall@10**: 0.71
- **RMSE Improvement**: 18% over standalone Collaborative Filtering
- **Serendipity Increase**: +22%
- **Contrarian Exposure**: +15%
- **Cold-Start Reduction**: 30% improvement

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
├── hybrid_recommender.py          # Main hybrid system
├── collaborative_recommender.py    # CF implementation
├── content_recommender.py          # Content-based implementation
├── serendipity_contrarian_recommender.py  # Diversity enhancement
├── explainability.py               # Recommendation explanations
├── feature_engineering.py          # Feature extraction and processing
├── preprocessing_dedup.py          # Data cleaning and deduplication
├── app.py                          # Streamlit web interface
├── visualizations.ipynb            # Analysis and plots
├── requirements.txt                # Python dependencies
├── final_dataset (1).csv           # Mobile device dataset
├── user_interactions.csv           # User behavior data
├── processed_for_similarity.csv    # Preprocessed features
└── feature_matrix_for_similarity.csv  # Feature vectors
```

## 💻 Usage Examples

### Example 1: Get Recommendations for a User

```python
from hybrid_recommender import HybridRecommender

# Initialize the system
recommender = HybridRecommender()
recommender.load_data('final_dataset (1).csv')
recommender.train()

# Get recommendations
user_id = 123
recommendations = recommender.recommend(user_id, n=10)

for idx, (mobile, score, explanation) in enumerate(recommendations, 1):
    print(f"{idx}. {mobile} (Score: {score:.2f})")
    print(f"   Reason: {explanation}\n")
```

### Example 2: Evaluate System Performance

```python
from hybrid_recommender import HybridRecommender
from sklearn.metrics import precision_score, recall_score

# Initialize and train
recommender = HybridRecommender()
recommender.train()

# Evaluate
metrics = recommender.evaluate(test_data)
print(f"Precision@10: {metrics['precision']:.3f}")
print(f"Recall@10: {metrics['recall']:.3f}")
print(f"RMSE: {metrics['rmse']:.3f}")
```

### Example 3: Add Serendipity to Recommendations

```python
from serendipity_contrarian_recommender import add_serendipity

# Get base recommendations
base_recs = recommender.recommend(user_id, n=10)

# Add serendipitous items
diverse_recs = add_serendipity(base_recs, diversity_factor=0.3)
```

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
- **Mobile Devices**: 1,000+ unique models
- **User Interactions**: 10,000+ ratings
- **Features**: 15+ device attributes
- **Brands Covered**: 20+ manufacturers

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

**Thesis Document**: Available in the `docs` folder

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

This project is licensed under the MIT License - see the LICENSE file for details.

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

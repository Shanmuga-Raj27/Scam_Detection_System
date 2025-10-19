# 🔍 Scam Site Detection Project

**A Machine Learning-powered web application to detect phishing and scam websites**

[![Python](https://img.shields.io/badge/Python-3.7+-blue.svg)](https://python.org)
[![Gradio](https://img.shields.io/badge/Interface-Gradio-orange.svg)](https://gradio.app)
[![ML](https://img.shields.io/badge/ML-Scikit--Learn-red.svg)](https://scikit-learn.org)

## 📋 Project Overview

This project uses machine learning to analyze URL patterns and detect potentially malicious websites. The system extracts features from URLs (such as length, special characters, HTTPS usage) and uses trained models to classify sites as safe or potentially dangerous.

### 🎯 Key Features

- **Real-time URL Analysis**: Instant scanning of any website URL
- **Machine Learning Detection**: Uses Random Forest and Decision Tree algorithms
- **User-Friendly Interface**: Clean web interface built with Gradio
- **Feature Analysis**: Detailed breakdown of URL characteristics
- **Safety Recommendations**: Actionable advice for each detection result
- **One-Day Implementation**: Simple enough to complete in a single day

## 📁 Project Structure

```
Scam_Site_Detection_Project/
│
├── 📄 train_model.py          # Main training script
├── 🌐 app.py                  # Gradio web interface
├── 📋 requirements.txt        # Python dependencies
├── 📖 README.md              # This file
│
└── 📂 dataset/
    └── 📊 phishing.csv       # Your phishing dataset (placeholder)
```

## 🚀 Quick Start Guide

### Option 1: Jupyter Notebook / Local Python

1. **Extract the ZIP file** to your desired location

2. **Install required packages**:
   ```bash
   pip install -r requirements.txt
   ```

3. **Upload your dataset**:
   - Replace `dataset/phishing.csv` with your actual phishing dataset
   - Format: Two columns - `url` and `label` (0=safe, 1=phishing)

4. **Train the model**:
   ```bash
   python train_model.py
   ```

5. **Launch the web app**:
   ```bash
   python app.py
   ```

6. **Open your browser** to the URL shown in the terminal (usually `http://127.0.0.1:7860`)

### Option 2: Google Colab

1. **Upload the ZIP file** to your Google Drive or Colab session

2. **Extract and navigate**:
   ```python
   !unzip Scam_Site_Detection_Project.zip
   %cd Scam_Site_Detection_Project
   ```

3. **Install packages** (most are pre-installed in Colab):
   ```python
   !pip install gradio
   ```

4. **Upload your dataset**:
   - Use Colab's file upload feature to replace `dataset/phishing.csv`

5. **Train the model**:
   ```python
   !python train_model.py
   ```

6. **Launch the app**:
   ```python
   !python app.py
   ```

## 📊 Dataset Requirements

### Format
Your `phishing.csv` should have exactly 2 columns:

| url | label |
|-----|-------|
| http://legitimate-site.com | 0 |
| http://phishing-site.com | 1 |

- **url**: Website URLs (with or without http/https)
- **label**: 0 for safe sites, 1 for phishing/scam sites

### Where to Get Data
- **Kaggle**: Search "phishing dataset" or "malicious URLs"
- **PhishTank**: https://www.phishtank.com/ (verified phishing URLs)
- **UCI ML Repository**: Machine learning datasets
- **Alexa Top Sites**: For legitimate website examples
- **Your Collection**: Manually collected safe and suspicious URLs

### Recommended Size
- **Minimum**: 500+ URLs (250 safe + 250 phishing)
- **Recommended**: 2000+ URLs for better accuracy
- **Optimal**: 5000+ URLs for production-level performance

## 🔧 How It Works

### Feature Extraction
The system analyzes 10 key URL characteristics:

1. **URL Length**: Longer URLs often indicate phishing attempts
2. **Dot Count**: Excessive subdomains can be suspicious  
3. **Hyphen Count**: Many hyphens often used in fake domains
4. **Underscore Count**: Underscores in URLs can be suspicious
5. **Slash Count**: Number of path separators
6. **Digit Count**: Random digits often indicate generated domains
7. **@ Symbol**: Presence of @ (used to redirect users)
8. **HTTPS Usage**: Legitimate sites typically use HTTPS
9. **Subdomain Count**: Too many subdomains can be suspicious
10. **Domain Length**: Length of the main domain name

### Machine Learning Models
- **Random Forest**: Ensemble method with multiple decision trees
- **Decision Tree**: Simple, interpretable classification
- **Backup Rules**: Fallback rule-based system if no trained model exists

### Example Predictions
```
✅ https://www.google.com → Safe Site (95% confidence)
🚨 http://free-prize-winner.tk → Scam Site (87% confidence)  
✅ https://github.com → Safe Site (92% confidence)
🚨 http://paypal-security-update.ml → Scam Site (89% confidence)
```

## 🎮 Testing the Application

### Sample URLs to Try
Copy and paste these URLs into the application:

**Safe Sites:**
- `https://www.google.com`
- `https://github.com`
- `https://stackoverflow.com`
- `https://www.wikipedia.org`

**Suspicious Patterns** (for testing):
- `http://free-money-winner.tk`
- `http://paypal-security@phishing-site.com`
- `http://www.goog1e.com`
- `http://secure-bank-login-update-now.ml`

## 📈 Understanding Results

### Result Format
Each prediction includes:

1. **🎯 Detection Result**: Safe Site ✅ or Scam Site 🚨
2. **📊 Feature Analysis**: Breakdown of URL characteristics
3. **💡 Safety Advice**: Recommendations based on the result
4. **🤖 Model Information**: Model used and confidence level

### Confidence Levels
- **90%+ confidence**: Very reliable prediction
- **70-90% confidence**: Good prediction, use caution
- **50-70% confidence**: Uncertain, manual verification recommended
- **<50% confidence**: Model uncertain, additional checks needed

## 🔧 Customization Options

### Adding New Features
Edit the `extract_url_features()` function in both files to add:
- IP address detection
- Suspicious keywords
- Domain age checking
- SSL certificate validation

### Changing Models
In `train_model.py`, you can experiment with:
```python
# Try different algorithms
from sklearn.svm import SVC
from sklearn.naive_bayes import GaussianNB
from sklearn.ensemble import GradientBoostingClassifier

# Example: Add SVM
svm_model = SVC(probability=True)
svm_model.fit(X_train, y_train)
```

### Interface Customization
Modify `app.py` to change:
- Colors and styling (CSS section)
- Input/output formats
- Additional information displays
- Example URLs

## 🐛 Troubleshooting

### Common Issues

**❌ "phishing.csv not found"**
- Ensure your dataset is in `dataset/phishing.csv`
- Check the file format (CSV with url,label columns)

**❌ "No module named 'gradio'"**
- Install missing packages: `pip install -r requirements.txt`
- For Colab: `!pip install gradio`

**❌ Low accuracy results**
- Use a larger, more diverse dataset
- Check data quality and labeling accuracy
- Consider feature engineering improvements

**❌ Gradio app won't launch**
- Check if port 7860 is available
- Try `app.launch(server_port=7861)` for different port
- Ensure firewall allows the connection

### Performance Tips
- **Dataset Size**: Larger datasets generally improve accuracy
- **Data Quality**: Clean, accurately labeled data is crucial
- **Feature Engineering**: Add domain-specific features for better results
- **Model Selection**: Try different algorithms to find the best performer

## 📚 Learning Resources

### Machine Learning
- [Scikit-learn Documentation](https://scikit-learn.org/stable/)
- [Random Forest Explained](https://en.wikipedia.org/wiki/Random_forest)
- [URL Feature Engineering for Security](https://research.google.com/pubs/archive/41928.pdf)

### Web Development
- [Gradio Documentation](https://gradio.app/docs/)
- [Python Web Apps](https://realpython.com/python-web-applications/)

### Cybersecurity
- [Phishing Detection Research](https://scholar.google.com/scholar?q=phishing+detection+machine+learning)
- [URL Analysis Techniques](https://www.sans.org/white-papers/36952/)

## 🤝 Contributing

This is a educational project perfect for:
- **College assignments and projects**
- **Learning machine learning fundamentals**
- **Understanding web security concepts**
- **Practicing Python programming**

### Potential Improvements
- Add real-time domain reputation checking
- Implement deep learning models (LSTM, CNN)
- Create mobile-friendly responsive design
- Add batch URL scanning capability
- Integrate with browser extensions

## 📄 License & Disclaimer

**Educational Use**: This project is designed for learning purposes and academic projects.

**⚠️ Important Disclaimer**: 
- This tool provides predictions based on URL patterns only
- It should not be the sole method for determining website safety
- Always exercise caution when browsing unfamiliar websites
- The accuracy depends on the quality and size of your training dataset

## 👤 Author

**Your Name** - Computer Science Student
- Add your contact information here
- Link to your GitHub profile
- Academic institution details

## 🙏 Acknowledgments

- **Scikit-learn** team for excellent ML library
- **Gradio** team for user-friendly web interfaces  
- **Python** community for amazing ecosystem
- **Open source datasets** providers
- **Academic research** in cybersecurity and ML

---

### 📞 Support

If you encounter any issues:
1. Check the troubleshooting section above
2. Verify your dataset format and file locations
3. Ensure all dependencies are installed correctly
4. Review the console output for specific error messages

**Happy Learning! 🎓🔍**

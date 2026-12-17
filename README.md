# APA-Predictor

The present study developed and evaluated comparative 2D-QSAR models, including Multiple Linear Regression (MLR), K-Nearest Neighbors (KNN), Partial Least Squares (PLS), Support Vector Regression (SVR), and Extreme Gradient Boosting (XGBoost), to predict the anti-psoriatic activity of aromatic plant essential oil compounds targeting IL-17A. Among the evaluated models, MLR demonstrated the best predictive performance, with an R²train of 0.96, R²test of 0.95, and Q²LOO of 0.87.

Based on the selected MLR model, we developed **APA-Predictor (Anti-Psoriatic Activity Predictor)**, a user-friendly application for predicting the anti-psoriatic activity of chemical compounds from their molecular structures.

## Installation and Requirements

### System Requirements

- Python 3.10 (64-bit recommended)
- Java Runtime Environment (JRE) or Java Development Kit (JDK)
- Internet connection for initial package installation

### 1. Linux (Ubuntu)

```bash
sudo apt update
sudo apt install python3 python3-pip python3-venv default-jre -y

python3 -m venv venv
source venv/bin/activate

python -m pip install --upgrade pip
pip install -r requirements.txt

java -version
streamlit run app.py
```

### 2. Windows (Command Prompt)

Install Python 3.10 (64-bit) and Java. Ensure Python and Java are added to the system PATH.

```cmd
python3 -m venv venv
venv\Scripts\activate

python3 -m pip install --upgrade pip
pip install -r requirements.txt

java -version
streamlit run app.py or py -3 -m streamlit run app.py
```

### 3. Accessing the Application

After running the application, open the following address in your web browser:

http://localhost:8501

### 4. Required Project Files

Ensure that the following files are present in the project directory:

- app.py
- requirements.txt
- mlr_model.pkl
- selected_features.pkl
- csir_logo.png
- cimap_logo.png

**Note:** Java is required for PaDEL molecular descriptor calculations. The scikit-learn version should be compatible with the version used to train and save the MLR model.

### 5. Work Supervised by

This work was supervised by:

**Dr. Feroz Khan**  
Sr. Principal Scientist (Corresponding Author of the forthcoming publication)  
Technology Dissemination and Computational Biology Division  
CSIR-Central Institute of Medicinal and Aromatic Plants (CSIR-CIMAP)  
P.O. CIMAP, Kukrail Picnic Spot Road, Lucknow–226015, Uttar Pradesh, India  
**Email:** f.khan@cimap.res.in; fkhan.cimap@csir.res.in

### 6. Acknowledgements

The authors acknowledge the Director, CSIR-CIMAP, Lucknow, for providing essential research facilities and support. The authors also gratefully acknowledge the Council of Scientific and Industrial Research (CSIR), New Delhi, India, for financial support at CSIR-CIMAP, Lucknow. Author Aqib Sarfraz is thankful to the CSIR, New Delhi, for financial support through the Aroma Mission Phase-III (HCP-0007) project at CSIR-CIMAP, Lucknow.


**A Hybrid PSO-AVOA Framework for Patient-Reported Drug Prioritization with Enhanced Exploration & Exploitation**

This repository contains the full implementation of the Hybrid Particle Swarm Optimization – Enhanced African Vulture Optimization Algorithm (PSO–EAVOA) framework proposed in the manuscript “A Hybrid PSO-AVOA Framework for Patient-Reported Drug Prioritization with Enhanced Exploration & Exploitation”.

The project integrates optimization, data preprocessing, and sensitivity analysis modules to reproduce all experiments and results reported in the paper.

**Overview****

The study formulates a real-world multi-criteria drug selection problem, aiming to:

Maximize therapeutic effectiveness

Minimize side-effect severity

Maximize user consensus

The hybrid PSO–EAVOA algorithm optimizes a composite fitness function:

f(x)=α⋅mean_rating(x)−β⋅mean_side_effect_length(x)+γ⋅mean_reviews(x)

where 

α,β,γ are weighting coefficients controlling the importance of each criterion.

Data Source

The dataset used in this study is publicly available on Kaggle:Drugs, Side Effects, and Medical Conditions
Only publicly available data were used, consistent with Kaggle’s licensing and privacy policies.

Data Preprocessing Pipeline

All preprocessing scripts are contained in data_preprocessing.py.
The major steps are:

Load raw CSV files from the Kaggle dataset.

Remove missing or incomplete entries.

Encode nominal variables (drug class, medical condition).

Tokenize and lemmatize the side-effect text field.

Compute a side-effect severity score using the MedDRA-based weighted lexicon.
Apply Min–Max normalization to all quantitative variables
(rating, number of reviews, and severity) → scaled to [0,1].

Save the final processed dataset as preprocessed_data/cleaned_dataset.csv.

Running the Experiments
1. Install Dependencies
pip install -r requirements.txt

2. Run Data Preprocessing
python data_preprocessing.py

3. Run Optimization Experiments
python main_experiments.py --config config/parameters.json

4. Run Sensitivity Analysis (Section 4.1)
python sensitivity_analysis.py


This script performs one-way, grid-based, and Sobol variance analyses for α,β,γ as described in the manuscript.

📈 Reproducibility

All random seeds, parameter settings, and population configurations are defined in
config/parameters.json.
Results (fitness values, sensitivity data, and convergence curves) are automatically stored in the benchmark_results/ directory.

Reproducing the published figures and tables requires only running main_experiments.py and sensitivity_analysis.py.

Software and Environment

Python: 3.10

Dependencies: NumPy, pandas, matplotlib, seaborn, SALib, scikit-learn

Hardware: Tested on Google Colab (Intel Core i7, 32 GB RAM)

📂 Data and Code Availability

Dataset: Kaggle – Drugs, Side Effects, and Medical Conditions

Repository: https://github.com/Suruthi-m/Hybrid_PSO-EAVOA_DrugSelection
## Dataset 📂

**Name:** Drugs, Side Effects and Medical Condition  
**Source:** [Kaggle](https://www.kaggle.com/datasets/jithinanievarghese/drugs-side-effects-and-medical-condition)  

### 📥 Download Instructions

**To download the dataset:**

```bash
kaggle datasets download -d jithinanievarghese/drugs-side-effects-and-medical-condition
unzip drugs-side-effects-and-medical-condition.zip -d data/
        or
import os
from zipfile import ZipFile

# ensure data directory exists
os.makedirs('data', exist_ok=True)

# path to the downloaded file
zip_path = 'drugs-side-effects-and-medical-condition.zip'

# unzip if not already extracted
with ZipFile(zip_path, 'r') as zip_ref:
    zip_ref.extractall('data')

# Now you can load the data, e.g. using pandas
import pandas as pd
df = pd.read_csv('data/your_csv_filename.csv')
kaggle datasets download -d jithinanievarghese/drugs-side-effects-and-medical-condition
unzip drugs-side-effects-and-medical-condition.zip -d data/
        or
import os
from zipfile import ZipFile

# ensure data directory exists
os.makedirs('data', exist_ok=True)

# path to the downloaded file
zip_path = 'drugs-side-effects-and-medical-condition.zip'

# unzip if not already extracted
with ZipFile(zip_path, 'r') as zip_ref:
    zip_ref.extractall('data')

# Now you can load the data, e.g. using pandas
import pandas as pd
df = pd.read_csv('data/your_csv_filename.csv')


This repository provides full transparency and reproducibility of the experiments described in Section 4 of the manuscript.

**License**

This project is released under the MIT License, permitting academic and non-commercial reuse with proper citation.

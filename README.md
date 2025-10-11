## Dataset 📂

**Name:** Drugs, Side Effects and Medical Condition  
**Source:** [Kaggle](https://www.kaggle.com/datasets/jithinanievarghese/drugs-side-effects-and-medical-condition)  

### 📥 Download Instructions

To download the dataset:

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

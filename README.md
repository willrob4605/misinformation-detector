# misinformation-detector

## Setup
1. Clone the repo and open the folder in VS Code.
2. Create and activate a virtual environment (Python 3.14 was used; TensorFlow
   may not support other versions the same way):
   ```
   python -m venv .venv
   .venv\Scripts\Activate.ps1
   ```
3. Install the packages:
   ```
   pip install -r requirements.txt
   ```

## Data
Datasets are not stored in the repo. Download them and put the files in a `data/` folder:
- **ISOT Fake and Real News Dataset** (Kaggle: "Fake and Real News Dataset" by
  Clement Bisaillon): put `Fake.csv` and `True.csv` in `data/`.

## How to run
Open `notebooks/01_explore.ipynb`, select the `.venv` kernel, and run all cells from top to bottom.
The notebook:
1. Loads ISOT and labels the articles (0 = real, 1 = fake)
2. Removes the "(Reuters)" tag, which would otherwise leak the label
3. Removes duplicate articles
4. Splits into train / validation / test (60/20/20, stratified)
5. Converts text to word IDs and trains a Keras neural network
6. Evaluates on the test set and saves figures and results to `results/`
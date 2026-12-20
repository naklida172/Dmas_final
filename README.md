# Denmark's EV Transition and Used Car Market

This is our final project for Data Mining and Storage. Everything is inside one notebook, `DMAS_Final_Project.ipynb`, so it is easy to run without setting up extra scripts or servers.

## Data sources

Keep the `db` folder next to `DMAS_Final_Project.ipynb`. It holds two real CSV files:
- `db/raw_cars_filtered.csv` from https://huggingface.co/datasets/robertcaliforniadk/danish-car-marketplace-dataset
- `db/2026121911345695042054BIL5139838241428 (1).csv` from https://www.statistikbanken.dk/BIL51

## How to run on your computer

1. Make sure you have Python 3.10 or newer and install the needed packages:
   ```bash
   pip install pandas numpy scikit-learn scipy matplotlib seaborn ipywidgets ipykernel
   ```
2. Open `DMAS_Final_Project.ipynb` in VS Code or Jupyter.
3. Pick your Python kernel and click **Run All**.

It usually finishes in about a minute. The SQLite database runs in memory by default so no extra files are created. If you want to save the database file, change `SAVE_DB_FILE = False` to `True` in the first code cell.

## Backup option: Google Colab

If you have problems running it locally, you can run it in Google Colab instead:

1. Go to https://colab.research.google.com and upload `DMAS_Final_Project.ipynb`.
2. Open the **Files** tab on the left side.
3. Create a new folder named `db`.
4. Upload both CSV files from your `db` folder into that Colab `db` folder.
5. Click **Runtime -> Run all**.

## If something goes wrong

If Python says a CSV file is missing, check that both files are inside the `db` folder right next to the notebook with their exact original names. If the dashboard tabs in Section 7 look empty after reopening the file, just click **Run All** again.

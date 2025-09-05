# CSV Plotter with Pandas & Matplotlib

This project provides a simple Python script to load the cleaned data of Stations 1-3 from Trial 1 into Pandas DataFrames and graph the data using Matplotlib.  

---

## Features
- Load CSV files into Pandas DataFrames.
- Plot data columns as line plots.
- Compare multiple CSV files on the same graph.

---

## Requirements
Make sure you have Python installed (>= 3.8 recommended).  
Install the required libraries with:

```bash
pip install pandas matplotlib
```

---

## Usage

### 1. Place your CSV files in the project directory (or note their paths).

Example file structure:
```
project/
│── main.ipyb
│── data1.csv
│── data2.csv
│── data3.csv
```

### 2. Edit the script to match your data
Inside `main.ipyb`, replace the CSV file paths and column names with your own:

```python
df1 = pd.read_csv("data1.csv")
df2 = pd.read_csv("data2.csv")
df3 = pd.read_csv("data3.csv")

plt.plot(df1['Value'], label="CSV 1")
plt.plot(df2['Value'], label="CSV 2")
plt.plot(df3['Value'], label="CSV 3")
```

### 3. Run the script
```bash
python main.ipyb
```

### 4. Example Output
You will see a Matplotlib graph comparing the three datasets.

---

## Notes
- On Windows, use **raw strings** (`r"C:\path\to\data.csv"`) or forward slashes (`"C:/path/to/data.csv"`) for file paths.
- All CSVs should contain a numeric column with the same name if you want to compare them directly.
- You can modify the plotting section to show different columns, scatter plots, or separate figures.

---

## License
This project is released under the MIT License. Feel free to use and modify it.

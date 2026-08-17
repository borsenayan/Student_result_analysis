 Student Result Analysis

A simple data analysis project that explores student marks using Python, Pandas, NumPy, Matplotlib, and Seaborn.

 📁 Files

| File | Description |
|------|--------------|
| `Student_result.ipynb` | Jupyter notebook containing the full analysis |
| `student_mark.csv` | Dataset with student records |

 📊 Dataset

The dataset (`student_mark.csv`) contains **30 student records** with the following columns:

| Column | Description |
|--------|-------------|
| `Student_ID` | Unique ID for each student |
| `Name` | Student name |
| `Gender` | Male / Female |
| `Age` | Student's age |
| `Math` | Marks in Math |
| `Science` | Marks in Science |
| `English` | Marks in English |
| `Attendance` | Attendance percentage |

🔧 Libraries Used

- NumPy – numerical operations
- Pandas – data loading and manipulation
- Matplotlib – data visualization
- Seaborn – statistical plots

 🚀 What the Notebook Does

1. Load & Inspect Data
   - Reads the CSV file into a DataFrame
   - Checks shape, info, summary statistics (`describe()`), and missing values

2. Feature Engineering
   - Calculates `Total` marks (Math + Science + English)
   - Calculates `Percentage` (Total / 3)

3. Analysis
   - Sorts and displays top-performing students by percentage
   - Computes average marks per subject (Math, Science, English)

4. Visualization
   - Bar plot of each student's percentage
   - Histogram showing the distribution of percentages

 ▶️ How to Run

1. Install the required libraries:
   bash
   pip install numpy pandas matplotlib seaborn
  
2. Update the CSV file path in the notebook if needed (currently set to a local Windows path):
   python
   df = pd.read_csv("student_mark.csv")
   
3. Open the notebook and run all cells:
   bash
   jupyter notebook Student_result.ipynb
   

 📈 Sample Insights

- Identifies the top-performing students based on overall percentage
- Shows average performance across subjects
- Visualizes how student percentages are distributed across the class

📝 Note

Make sure the CSV file (`student_mark.csv`) is placed in the same folder as the notebook (or update the file path accordingly) before running.

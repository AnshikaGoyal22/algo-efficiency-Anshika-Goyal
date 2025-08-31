# Algorithm Efficiency Mini Project

- **Name:** Anshika Goyal  
- **Course:** BCA    


## Project Overview
This project implements and analyzes the efficiency of 7 algorithms:
1. Fibonacci (Naive Recursion & Dynamic Programming)  
2. Bubble Sort  
3. Insertion Sort  
4. Selection Sort  
5. Merge Sort  
6. Quick Sort  
7. Binary Search  

The goal is to compare their execution time and memory usage for different input sizes and to visualize the results with plots.



## How to Run
1. Clone the repository and go into the folder.  
2. Create and activate virtual environment:  
   ```bash
   python -m venv .venv
   .\.venv\Scripts\activate   # Windows
   source .venv/bin/activate  # Mac/Linux
3.Install dependencies:
pip install -r requirements.txt
4.Start Jupyter Notebook:
jupyter notebook
5.Open algo_analysis_notebook.ipynb and run all cells.

Results & Observations

Fibonacci: Naive recursion grows very slow; DP version is fast.

Sorting: Bubble, Insertion, and Selection are slow (O(n²)); Merge and Quick Sort are much faster (O(n log n)).

Binary Search: Very efficient (O(log n)), but needs sorted array.

Plots are saved in the images/ folder.

# Retail Sales Analysis Project

This repository contains a synthetic dataset and a Jupyter Notebook that demonstrates exploratory data analysis (EDA) and predictive modeling using Python. The project is designed to showcase data analysis skills relevant for roles like Business Analyst, Program Manager, and Data Analyst.

## Repository Contents

- `dataset.csv`: A CSV file containing 500 synthetic retail sales records. Each record includes:
  - **OrderID**: Unique identifier for the order.
  - **OrderDate**: Date of the order (YYYY-MM-DD).
  - **CustomerSegment**: Customer type (Consumer, Corporate, Home Office, or Small Business).
  - **Region**: Sales region (East, West, South, or Central).
  - **ProductCategory**: Category of the product (Furniture, Office Supplies, Technology).
  - **Sales**: Sales amount in USD.
  - **Quantity**: Number of items sold.
  - **Discount**: Discount applied to the sale.
  - **Profit**: Profit after discount and cost.

- `analysis.ipynb`: A Jupyter Notebook that loads the dataset and walks through data exploration and modeling. It includes:
  - Descriptive statistics and summary tables.
  - Visualizations showing distributions and relationships.
  - A simple linear regression model predicting profit based on sales, quantity, discount, and categorical variables.
  - Model evaluation metrics (Mean Squared Error and R-squared).
  - Commentary and conclusions.

- `requirements.txt`: A list of Python packages needed to run the notebook.

## Getting Started

1. **Clone the repository**:

   ```bash
   git clone <repository-url>
   cd <repository-directory>
   ```

2. **Create a virtual environment (optional but recommended)**:

   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows, use `venv\Scripts\activate`
   ```

3. **Install dependencies**:

   ```bash
   pip install -r requirements.txt
   ```

4. **Run the Jupyter Notebook**:

   ```bash
   jupyter notebook analysis.ipynb
   ```

   or if you prefer JupyterLab:

   ```bash
   pip install jupyterlab  # if not already installed
   jupyter lab analysis.ipynb
   ```

## Usage

The notebook is designed to be executed cell by cell. It first loads the dataset, displays sample rows, computes summary statistics, and generates plots. It then builds a linear regression model to predict profit based on the available features. You can modify the analysis, add new features, or try different models to extend the project.

## License

This project is released under the MIT License. Feel free to use, modify, and distribute it as part of your portfolio or learning materials.

Additional note: This repository includes a synthetic dataset and analysis notebook for demonstration purposes.

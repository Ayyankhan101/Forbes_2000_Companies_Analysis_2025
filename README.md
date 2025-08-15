# Forbes 2000 Companies Analysis

This project provides a comprehensive analysis of the Forbes Global 2000 list of the world's largest public companies, updated for 2025. It includes data cleaning, exploratory data analysis (EDA), clustering, and an interactive web-based dashboard for visualization.

## Table of Contents

- [About the Project](#about-the-project)
- [Getting Started](#getting-started)
  - [Prerequisites](#prerequisites)
  - [Installation](#installation)
- [Usage](#usage)
  - [Jupyter Notebook Analysis](#jupyter-notebook-analysis)
  - [Interactive Dashboard](#interactive-dashboard)
- [Data](#data)
- [Analysis and Findings](#analysis-and-findings)
- [Dashboard](#dashboard)
- [Contributing](#contributing)
- [License](#license)
- [Contact](#contact)

## About the Project

The goal of this project is to analyze the Forbes 2000 list to identify trends, uncover insights, and visualize the data in a meaningful way. The analysis covers key financial metrics such as sales, profit, assets, and market value. Additionally, it explores industry-specific trends and geographic distribution of these global giants.

## Getting Started

To get a local copy up and running, follow these simple steps.

### Prerequisites

This project uses Python and requires the following libraries:

- pandas>=2.0
- numpy>=1.24
- matplotlib>=3.6
- seaborn>=0.12
- scikit-learn>=1.3
- scipy>=1.10
- streamlit>=1.25

### Installation

1. Clone the repo:
   ```sh
   git clone https://github.com/your_username/forbes_2000_companies_analysis.git
   ```
2. Install the required packages:
   ```sh
   pip install -r requirements.txt
   ```

## Usage

### Jupyter Notebook Analysis

The `Analysis.ipynb` notebook contains the full data analysis pipeline, including:

- Data loading and cleaning
- Exploratory data analysis (EDA)
- K-Means clustering to segment companies
- Visualization of key findings

To run the notebook, start Jupyter Lab:
```sh
jupyter lab
```
Then, open `Analysis.ipynb` and run the cells.

### Interactive Dashboard

The `dashboard.py` script launches a Streamlit web application that provides an interactive way to explore the data.

To run the dashboard:
```sh
streamlit run dashboard.py
```

## Data

The primary dataset used is `Forbes_2000_Companies_2025.csv`, which contains the following columns:

- **Rank:** The company's rank in the Forbes 2000 list.
- **Company:** The name of the company.
- **Headquarters:** The location of the company's headquarters.
- **Industry:** The industry the company operates in.
- **Sales ($B):** The company's sales in billions of dollars.
- **Profit ($B):** The company's profit in billions of dollars.
- **Assets ($B):** The company's assets in billions of dollars.
- **Market Value ($B):** The company's market value in billions of dollars.

A cleaned version of the dataset, `forbes2025_clean.csv`, is also provided.

## Analysis and Findings

The analysis reveals several key insights:

- **Top Performers:** Identification of the top 10 companies by market capitalization.
- **Industry Profitability:** Analysis of median profit margins across different industries.
- **Geographic Distribution:** A breakdown of the number of Forbes 2000 companies by country.
- **Company Segmentation:** K-Means clustering was used to group companies into four distinct segments:
    - **Mid-Cap Industrials**
    - **Profitable Specialists**
    - **Mega-Caps**
    - **Asset-Heavy Utilities**

## Dashboard

The interactive dashboard provides a user-friendly interface to visualize the analysis results. Key features include:

- **KPIs:** High-level metrics on total sales, profit, assets, and market capitalization.
- **Top 10 Charts:** Bar charts showing the top 10 companies by market cap and the top 10 industries by median profit margin.
- **Cluster Analysis:** A t-SNE scatter plot to visualize the company clusters.

## Contributing

Contributions are what make the open-source community such an amazing place to learn, inspire, and create. Any contributions you make are **greatly appreciated**.

1. Fork the Project
2. Create your Feature Branch (`git checkout -b feature/AmazingFeature`)
3. Commit your Changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the Branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## License

Distributed under the MIT License. See `LICENSE` for more information.


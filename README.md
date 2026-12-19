# Machine Learning Lab

![Python](https://img.shields.io/badge/Python-3.x-3776AB?logo=python&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-Arrays-013243?logo=numpy&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-150458?logo=pandas&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-Machine%20Learning-F7931E?logo=scikitlearn&logoColor=white)
![Course](https://img.shields.io/badge/Course-CS--3105-blue)

Lab work for the **Machine Learning** course (CS-3105), Semester 5.

| | |
|:--|:--|
| **Name** | Syeda Khadija Hassan |
| **Roll No** | 2024-SE-09 |
| **Batch** | BS Software Engineering, 2024-28 |
| **University** | University of Azad Jammu & Kashmir, Muzaffarabad |

---

## About This Repository

This repository contains my Machine Learning lab submissions. Each lab is organized in its own folder with a Jupyter notebook, an associated dataset where required, and a README explaining the tasks and results.

## Labs

| Lab | Topic | Status |
|:--:|:--|:--:|
| [Lab 01](Lab01) | Python fundamentals: strings, lists, dictionaries, functions, conditionals | Done |
| [Lab 02](Lab02) | NumPy for numerical computing: array creation, reshaping, slicing, masking, broadcasting and `axis`, seeded random numbers, and real-world data analysis | Done |
| [Lab 03](Lab03) | Pandas for data manipulation and cleaning: indexing, filtering, missing values, text standardization, deduplication, type casting, and exploratory analysis | Done |
| [Lab 05](Lab05) | Simple linear regression for used-car price prediction using NumPy and scikit-learn, with train/test evaluation, residual analysis, and visualizations | Done |
| [Lab 06](Lab06) | Multiple linear regression using numeric and one-hot encoded categorical features, the normal equation, feature comparison, residual analysis, and predictions | Done |
| [Lab 07](Lab07) | AutoWorth used-car valuation system: model training and serialization, FastAPI REST deployment, interactive 3D showroom, and cloud hosting on Vercel | Done |

> New labs will be added to this table as they are completed.

## Repository Structure

```text
ML-Lab-2024SE09/
├── README.md
├── Lab01/
│   ├── README.md
│   └── Lab01.ipynb
├── Lab02/
│   ├── README.md
│   └── Lab02.ipynb
├── Lab03/
│   ├── README.md
│   ├── Lab03.ipynb
│   ├── pakistan_used_cars.csv
│   └── pakistan_used_cars_clean.csv
├── Lab05/
│   ├── READme.md
│   ├── Lab05.ipynb
│   ├── pakistan_used_cars_clean.csv
│   └── images/
├── Lab06/
│   ├── READme.md
│   ├── Lab06.ipynb
│   └── pakistan_used_cars_clean.csv
└── Lab07/
    ├── README.md
    ├── main.py
    ├── index.html
    ├── car_price_model.joblib
    ├── input_schema.json
    ├── metadata.json
    ├── requirements.txt
    ├── vercel.json
    └── public/
```

## Setup

1. Clone the repository:

   ```bash
   git clone https://github.com/hassankhadija06/ML-Lab-2024SE09.git
   cd ML-Lab-2024SE09
   ```

2. Install Jupyter and the libraries used by the labs:

   ```bash
   pip install notebook numpy pandas matplotlib scikit-learn
   ```

3. Open a lab notebook:

   ```bash
   jupyter notebook Lab06/Lab06.ipynb
   ```

Lab 01 needs only Python. Lab 02 needs NumPy and Matplotlib. Lab 03 needs Pandas and NumPy. Lab 05 and Lab 06 use NumPy, Pandas, Matplotlib, and scikit-learn. Lab 07 adds FastAPI, Pydantic, Uvicorn, and joblib for model serving and deployment.

## Tools Used

- Python 3
- Jupyter Notebook
- NumPy (Lab 02 onwards)
- Pandas (Lab 03 onwards)
- Matplotlib (Lab 02 onwards)
- scikit-learn (Lab 05 onwards)
- FastAPI and Pydantic (Lab 07)
- Uvicorn and joblib (Lab 07)
- HTML, CSS, JavaScript, and Google `model-viewer` (Lab 07)
- Vercel (Lab 07)
- Git and GitHub

## Author

**Syeda Khadija Hassan**, Roll No 2024-SE-09  
Department of Software Engineering, University of Azad Jammu & Kashmir, Muzaffarabad

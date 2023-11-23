This website collects material for the [core PhD course](https://sites.google.com/gssi.it/csgssi/ph-d-program/) **Introduction to Python Programming and Machine Learning** 
- held on A.Y. 2023/2024 by Andrea Vandin
- for the PhD Program in Computer Science at GSSI Gran Sasso Science Institute, L'Aquila, Italy

Use the right-sidebar to 
- find instructions on how to configure your machine
- access example datasets, 
- to get the jupyter notebooks used in class.

---

# SYLLABUS INFORMATION

**Course responsible**: 
- [Andrea Vandin](https://www.santannapisa.it/en/andrea-vandin) (andrea.vandin@santannapisa.it)
- The course has been originally co-designed by [Daniele Licari](https://www.linkedin.com/in/daniele-licari/), now at Bank of Italy
 
**Language**: English

**Duration**: 14h, two weeks [TDB] April 2024 - Calendar/schedule to be decided

### Brief course description
The course introduces students to data processing and Machine learning in Python. 
- __Part 1__: It first builds the necessary toolset by introducing popular Python libraries for data manipulation/visualization (NumPy, Pandas), applied to concrete applications (COVID/finance data). 
- __Part 2__: The toolset is then expanded (Scikit-Learn, Seaborn) and applied to a more complex case study on the classification of benign and malignant breast cancer. 
- __Closing part__: The course concludes by presenting a related research-oriented topic: Process Mining, including [python-based libraries](https://pm4py.fit.fraunhofer.de/) and industry-level [tools](https://fluxicon.com/disco/).

> __Dates and times are purely indicative to get an idea of the structure and pace__

**Part 1: _We first build our toolset_**
- Advanced Libraries for data manipulation/visualization
  - When
    - Class 1 09/04/2024, 10:00-12:00
    - Class 2 10/04/2024, 10:00-12:00
    - Class 3 11/04/2024, 10:00-12:00
  - Topics
    - JupyterLab/Google-Colab, Python, NumPy, Pandas
    - All presented with concrete simple applications on real datasets (e.g. official Italian COVID'19 data by Protezione Civile, Yahoo! Finance stock prices, text from online news...)

**Part 2: _We complete and apply our toolset on a case study_** 
- [Breast Cancer Wisconsin (Diagnostic) Data Set](https://archive.ics.uci.edu/ml/datasets/Breast+Cancer+Wisconsin+(Diagnostic)) 
  - When
    - 12/04/2024, 10:00-12:00
    - 15/04/2024, 15:00-17:00
    - 16/04/2024, 15:00-17:00
  - Topics   
	- Scikit-Learn, Seaborn
	- Exploratory Data Analysis (data pre-processing, outliers detection, ...)
	- Dimensionality Reduction (PCA)
	- Clustering (K-means)
	- Classification (of Benign and Malignant Breast Cancer)
    - Model evaluation and validation
  
**Closing lecture** 
- Advanced research-oriented topics: Process-oriented data science with [Process Mining](https://pm4py.fit.fraunhofer.de/)
  - When
    - 17/04/2024, 15:00-17:00
  - Topics
    - Tutorial of [Disco Fluxicon](https://fluxicon.com/disco/)
    - Tutorial of [PM4Py](https://pm4py.fit.fraunhofer.de/)



### Learning objectives
A student who has met the objectives of the course will be able to: 
- **describe** advanced Python libraries for data processing and machine learning, and **apply** such libraries to medium-complexity problems
- **describe** the pipeline of steps/problems common in data analysis and machine learning tasks
- **describe** and **use** techniques for process-oriented data science, and **combine** them with techniques for data analysis and machine learning
- **communicate** analysis results in a clear and precise manner using popular web-based IDEs

---

## How are we going to evaluate you?

### Oral examination based on a project report
* You will be given a simple _classic_ dataset
  * Would have you survived the Titanic sinking?
  * Or __you can propose a dataset of interest__ if any
* You will be asked to do a data-analysis project using techniques/methodologies from the course
* You can form groups of 2 or 3
* We will do an oral examination based on your project
* We also prepared some simple coding assignments to __boost your learning__ during Part 1
  * During the oral examination we might also take a look at your solutions

### Project description
- Consider the **Titanic** dataset available in our [dataset folder](https://github.com/EMbeDS-education/IPDPP-GSSI-20222023/wiki/Datasets) with a **description**
  - Or contact us if you want to propose a dataset of interest for your research.
  - Or contact us if you want to propose a [data analysis/machine learning/process mining] project of interest for your research.
- It contains information on 1309 passengers
  - 14 properties/attributes
  - 1 target variable on the survival of the passenger
- Your task is to analyze this dataset along the lines of what was done during the course
  - The final goal is to **obtain a classifier able to predict the survival probability of a hypothetical passenger**
  - BEWARE: 
    - Try first to understand the data. Read the provided description. 
    - You should prepare and submit a [jupyterLab notebook](https://jupyterlab.readthedocs.io/en/stable/) or a link to a Google Colab ([![Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/notebooks/intro.ipynb)) containing your analysis
      - **Properly commenting/motivating each step with suitable comments**
      - Similarly to what we do in the jupyterLab notebooks we use in our classes
    -  You are free to choose part of the techniques/tools seen during the course
      - **Motivate your choices**
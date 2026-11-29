###### \# AI-101 Machine Learning Assignment: Three Data Modalities

###### 

###### \*\*Student:\*\* Sukaina Batool | \*\*Roll No.:\*\* 70177752 | \*\*Section:\*\* A

###### \*\*Course:\*\* AI-101 Introduction to Artificial Intelligence, The University of Lahore, Department of Intelligent Systems (Fall 2026)

###### \*\*Instructor:\*\* Dr. Muhammad Awais

###### 

###### \## Tasks attempted

###### 

###### | Pool | Task | Notebook | Report |

###### |---|---|---|---|

###### | A (numerical) | A1: Breast Cancer Diagnosis | \[A1\_notebook.ipynb](A1\_Breast\_Cancer/A1\_notebook.ipynb) | \[70177752\_A1\_Report.pdf](A1\_Breast\_Cancer/report/70177752\_A1\_Report.pdf) |

###### | B (numerical + text) | B3: Predicting Star Ratings of Clothing Reviews | \[B3\_notebook.ipynb](B3\_Clothing\_Reviews/B3\_notebook.ipynb) | \[70177752\_B3\_Report.pdf](B3\_Clothing\_Reviews/report/70177752\_B3\_Report.pdf) |

###### | C (sequence-to-sequence) | C3: Image Captioning | \[C3\_notebook.ipynb](C3\_Image\_Captioning/C3\_notebook.ipynb) | \[70177752\_C3\_Report.pdf](C3\_Image\_Captioning/report/70177752\_C3\_Report.pdf) |

###### 

###### Bonus tasks: none attempted.

###### 

###### \## Main results (all numbers come from the notebooks)

###### 

###### \- \*\*A1:\*\* Logistic Regression, test accuracy 0.9737, malignant recall 0.9286, F1 0.9630, ROC-AUC 0.9960.

###### \- \*\*B3:\*\* Logistic Regression (chosen on validation), test macro-F1 0.4739; Linear SVM 0.4835; text-only 0.4790, structured-only 0.2003; 3-class macro-F1 0.6505.

###### \- \*\*C3:\*\* ResNet-50 encoder with beam search (k=3): BLEU-1 0.5958, BLEU-4 0.1971.

###### 

###### \## Repository structure

###### 

###### \- `A1\_Breast\_Cancer/`, `B3\_Clothing\_Reviews/`, `C3\_Image\_Captioning/`: one folder per task, each with the executed notebook, `figures/`, `report/` (PDF and LaTeX source) and `data/README.md`.

###### \- `AI\_DISCLOSURE.md`: statement about AI use.

###### \- `requirements.txt`: Python packages and versions.

###### 

###### \## How to run

###### 

###### Random seeds: A1 = 2365, B3 = 3035, C3 = 2026.

###### 

###### \*\*A1 and B3 (on a laptop, Python 3.11):\*\*

###### 

###### &#x20;   pip install -r requirements.txt

###### &#x20;   jupyter notebook

###### 

###### Open the notebook and use Run All. A1 loads its data from scikit-learn. For B3, first download the dataset as described in `B3\_Clothing\_Reviews/data/README.md` and put the CSV into that `data/` folder.

###### 

###### \*\*C3 (on Kaggle, free GPU):\*\* open the dataset page https://www.kaggle.com/datasets/adityajn105/flickr8k, click "New Notebook", set Settings > Accelerator > GPU and Settings > Internet > On, upload or paste `C3\_notebook.ipynb`, and run all cells (about 10 to 15 minutes in total on a Tesla T4).

###### 

###### \## Datasets

###### 

###### No data is stored in this repository. See the `data/README.md` file in each task folder.

# 

# 


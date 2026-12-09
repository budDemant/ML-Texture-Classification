# Texture Image Classification

This project demonstrates in Jupyter Notebook and using a standard image textures database, image classification using support vector machine learning through two different feature extraction methods: local binary patterns (LBP), and histogram of oriented gradients (HOG).

## The Dataset: *KTH-TIPS2-b*
![Imaged Materials](assets/kth-tips.PNG)

KTH-TIPS includes:
- 11 different materials
- 4 samples/material
- 108 pictures/sample
- 4,752 images total
- 3 samples for training, 1 for validation/test

## How It Works
1. **Load the KTH-TIPS2-b dataset**
   - loadData.ipynb accesses the locally stored texture images, sorted by material, and reads them into the Notebook
2. **Splitting the data**
   - *GroupShuffleSplit*: Split by sample, as opposed to a standard random train_test_split
   - E.g., current implementation trains on 3 samples, then validates/tests on the remaining sample
3. **LBP preprocessing and execution**
   - Convert images to grayscale
   - Compute normalized histogram (np.histogram?) of LBP codes (2D texture map --> 1D feature vector for scikit-learn)
4. **HOG preprocessing and execution**
   - Convert images to grayscale
   - Compute normalized histogram of oriented gradients
5. **Classifier training**
   - Fit HOG-based and LBP-based SVMs with split training data
   - Predict both SVM classifiers using split testing data
6. **Evaluation**
   - Overall classification accuracy score
   - Confusion matrix plot

## Technologies Used
Software | Recommended Version
-------- | -------------------
Python | 3.14.x
pip | 26.3
numpy | 2.5.5
scipy | 1.18.1
scikit-learn | 1.9.1 
scikit-image | 0.26.0
matplotlib | 3.11.2
notebook | 7.6.5
ipykernel | 7.4.0
pandas | 3.1.1

## Setup Instructions

### Prerequisites
- Python 3.14.x
- git
- venv

### 1. Clone the Repository
```bash
git clone https://github.com/budDemant/ML-Texture-Classification.git
cd ML-Texture-Classification
```

### 2. Create a Virtual Environment (Recommended)

A virtual environment keeps this project's dependencies isolated from other Python projects.

**Windows:**
```bash
python -m venv venv
venv\Scripts\activate
```
**macOS/Linux:**
```bash
python3 -m venv venv
source venv/bin/activate
```

### 4. Install Dependencies

Install the runtime dependencies:

```bash
python3 -m pip install --upgrade pip
pip install -r requirements.txt
```

Verify software installations

```bash
python3 -c "import numpy, scipy, sklearn, skimage, matplotlib, PIL; print('All dependencies installed successfully.')"
```


### 5. Download and Prepare the KTH-TIPS2-b Dataset

The KTH-TIPS2-b dataset is not included in the Git repository and must be downloaded separately.

https://www.csc.kth.se/cvap/databases/kth-tips/download.html

Locate the KTH-TIPS2-b dataset and download the color image archive (kth-tips2-b_col_200x200.tar).

Create a directory for the dataset in the project directory:

```bash
mkdir data && cd data
tar -xf kth-tips2-b_col_200x200.tar
```

### 6. Running Jupyter Notebook
Once all dependencies have been installed and while the virtual environment is active, launch Jupyter Notebook from the project folder directory:

```bash
jupyter notebook
```
## Results
![Results](results/baseline/baseline_confusion_matrices.png)
**Overall performance:** LBP + Linear SVM reached 57.15% accuracy. HOG + Linear SVM reached 23.23%. LBP performed substantially better.

**Common errors:** Cotton, linen, and wool had low recall for both methods. For example, Wool was mistaken for linen 5 times with LBP and 23 times with HOG.
 
## Potential Extensions
- **Improving the dataset:** The dataset has four physical samples per material; the many images from each sample don't equal many independent specimens. Adding more specimens from different sources and capture conditions could improve model accuracy.
- **Retaining color information:** The dataset images used are in color, but both feature extractors tested require grayscale conversion. It's possible that a different feature extractor taking advantage of the color data could be used to boost accuracy.

## License
MIT License

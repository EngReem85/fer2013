# FER2013 — Facial Expression Recognition

<div align="center">
  
![Python](https://img.shields.io/badge/Python-3.x-blue.svg)
![TensorFlow](https://img.shields.io/badge/TensorFlow-2.x-orange.svg)
![License](https://img.shields.io/badge/License-MIT-green.svg)

</div>

This project focuses on **facial expression recognition** using the **FER2013 dataset**. The goal is to build a deep learning model that can classify human facial expressions into seven emotion categories, enabling applications in sentiment analysis, human-computer interaction, and social robotics.

##  Sample Images from Dataset

![Dataset Samples](dataset_samples.png)

##  Class Distribution

![Class Distribution](Class%20distribution.png)

## 📁 Project Structure

```
fer2013/
├── data/                       # not in the repo: download the dataset here (see below)
│   ├── train/                  # training images, one folder per emotion
│   └── test/                   # test images, one folder per emotion
├── Fer2013 Dataset.py          # converts images to pixel values + labels (CSV and NPZ in data/)
├── emotion_recognition.py      # trains and evaluates the CNN
├── dataset_samples.png         # sample images from the dataset
├── Class distribution.png      # class balance
├── training curves.png         # training and validation loss/accuracy
├── Confusion Matrix.png        # per-class performance
├── Sample predictions.png      # example predictions on test images
└── README.md
```

##  Dataset

The **FER2013 dataset** contains thousands of facial images categorized into **seven emotions**:

| Emotion | Label |
|---------|-------|
| 😠 Angry | 0 |
| 🤢 Disgust | 1 |
| 😨 Fear | 2 |
| 😊 Happy | 3 |
| 😐 Neutral | 4 |
| 😢 Sad | 5 |
| 😲 Surprise | 6 |

The dataset is already split into **training** and **testing** sets for easy model evaluation.

### Download

The images are not stored in this repository. Download the FER2013 dataset from Kaggle ([msambare/fer2013](https://www.kaggle.com/datasets/msambare/fer2013)) and extract it so you have `data/train/<emotion>/` and `data/test/<emotion>/`.

##  Preprocessing

A custom Python script (`Fer2013 Dataset.py`) is used to:
1. Convert images into **pixel values** (numerical representation)
2. Assign a **numerical label** to each image based on its emotion category
3. Save the processed data as `data/fer2013_dataset_enhanced.csv` and `data/fer2013_arrays.npz` for training

##  Model Training

The `emotion_recognition.py` script loads the preprocessed data and trains a **deep learning model** (Convolutional Neural Network) to classify facial expressions.

### Training Progress

![Training Curves](training%20curves.png)

### Model Performance

![Confusion Matrix](Confusion%20Matrix.png)

### Sample Predictions

![Sample Predictions](Sample%20predictions.png)

##  Applications

This project demonstrates how AI can be applied in:

* **Sentiment analysis** — Understanding customer or user emotions from facial cues
* **Human-computer interaction** — Enabling more intuitive and responsive interfaces
* **Social robotics** — Helping robots perceive and react to human emotional states

##  Requirements

- Python 3.x
- Libraries: `numpy`, `pandas`, `tensorflow`/`keras`, `matplotlib`, `seaborn`, `opencv-python` (or `PIL`)

You can install dependencies using:
```bash
pip install numpy pandas tensorflow matplotlib seaborn opencv-python
```

##  Results

On the evaluation set shown in the confusion matrix (10,048 images), the CNN reaches about **65.5% accuracy** across the seven classes.

| Emotion | Recall | Precision |
|---------|-------:|----------:|
| Happy | 0.84 | 0.89 |
| Surprise | 0.79 | 0.71 |
| Neutral | 0.71 | 0.55 |
| Disgust | 0.66 | 0.48 |
| Angry | 0.62 | 0.56 |
| Sad | 0.49 | 0.58 |
| Fear | 0.39 | 0.56 |

Happy and Surprise are recognized best. Fear and Sad are the hardest: they are often confused with each other and with Neutral, a known difficulty with FER2013's small 48×48 grayscale images.

##  How to Use

1. **Clone the repository:**
   ```bash
   git clone https://github.com/EngReem85/fer2013.git
   cd fer2013
   ```

2. **Download the dataset** into `data/` (see *Download* above).

3. **Run preprocessing** to generate the CSV from the raw images:
   ```bash
   python "Fer2013 Dataset.py"
   ```

4. **Train the model:**
   ```bash
   python emotion_recognition.py
   ```

5. **Evaluate performance** using the generated plots:
   - `training curves.png` — Check training progress
   - `Confusion Matrix.png` — See per-class performance
   - `Sample predictions.png` — View test results


##  Author

**Reem Algethami** — [EngReem85](https://github.com/EngReem85)

---

<div align="center">
  
### ⭐ If you find this project useful, please give it a star! ⭐

</div>

---


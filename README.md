# Brain Tumor MRI Image Classification

## Project Overview
This project develops an automated system for classifying brain tumours from MRI images using deep learning. Using Convolutional Neural Networks (CNNs), the system distinguishes between four categories: **glioma, meningioma, pituitary tumour, and no tumour**. The goal is to improve the accuracy and efficiency of brain tumour diagnosis and to explore tools that could assist radiologists and medical professionals.

## Objectives
- **Model performance assessment:** evaluate and compare trained CNN models using accuracy, sensitivity, specificity, precision, recall and F1-score to identify the most reliable model.
- **Model comparison:** compare ResNet50, InceptionV3 and VGG16 (pretrained and trained from scratch) to determine which classifies brain tumours most accurately.
- **Data utilisation:** preprocess, train and test the models on the Brain Tumor MRI Dataset to optimise and evaluate their performance.

## Dataset
The [Brain Tumor MRI Dataset](https://www.kaggle.com/datasets/masoudnickparvar/brain-tumor-mri-dataset) (Kaggle) contains **7,023 MRI images** labelled into four classes: glioma, meningioma, pituitary tumour and no tumour. Images were resized to 224×224 pixels and augmented to improve model robustness. The data is split into training, validation and test sets.

## Project Structure
- `data/` – MRI dataset, divided into training, validation and test subdirectories
- `notebooks/` – Jupyter notebooks for preprocessing, training and evaluation
- `models/` – trained models: ResNet50, InceptionV3, and pretrained and from-scratch versions of VGG16
- `scripts/` – Python scripts for preprocessing (`preprocess.py`), training (`train.py`) and evaluation (`evaluate.py`)
- `README.md` – project overview and instructions
- `requirements.txt` – Python dependencies

## Model Architectures
Four CNN architectures were implemented in Keras:
- **ResNet50:** a deep residual network that uses skip connections to train very deep networks.
- **InceptionV3:** captures diverse spatial features using convolutional filters of several sizes in parallel.
- **VGG16 (pretrained):** a simple, widely used 16-layer architecture, initialised with ImageNet weights.
- **VGG16 (from scratch):** the same architecture trained without pretrained weights, to compare against transfer learning.

## Preprocessing
- **Resizing:** all images resized to 224×224 pixels
- **Normalisation:** pixel values scaled to [0, 1]
- **Data augmentation:** rotation, zoom and horizontal flipping to expand the dataset and improve generalisation

## Training
Models were trained using the **SGD optimiser (learning rate 0.001)** and categorical cross-entropy loss, for 100 epochs with a batch size of 16. Validation data was used to monitor training and prevent overfitting.

## Evaluation
Performance was evaluated on the test set using accuracy, sensitivity, specificity, precision, recall and F1-score. Confusion matrices were generated to visualise predictions and identify patterns of misclassification.

## Results
| Model | Test accuracy |
|---|---|
| **InceptionV3** | **98%** |
| VGG16 (from scratch) | 91.23% |
| ResNet50 | 91% |
| VGG16 (pretrained) | 86.16% |

InceptionV3 achieved the highest accuracy. Interestingly, VGG16 trained from scratch outperformed its pretrained version, suggesting that transfer learning does not always help on medical images.

## Limitations and Future Work
- The models were trained and tested only on a public Kaggle dataset, so performance on scans from real hospitals and different MRI scanners is unknown.
- The models give predictions but no explanation of which image regions influenced them. Future work will add explainability methods such as Grad-CAM and test the models on multi-institution data such as BraTS.

## Installation
1. Clone the repository
2. Navigate to the project directory
3. Set up a virtual environment (optional but recommended)
4. Install the dependencies: `pip install -r requirements.txt`
5. Download the dataset from Kaggle and place it in `data/`

## Usage
Run `preprocess.py` to prepare the dataset, `train.py` to train the CNN models, and `evaluate.py` to evaluate their performance.

## License
This project is licensed under the MIT License. See the LICENSE file for details.

## Acknowledgements
This project was completed as part of my MSc in Data Science at the University of Hertfordshire. The Brain Tumor MRI Dataset is publicly available on Kaggle.

# 🌸 Flower Classification using Deep Learning

A flower classification project built using TensorFlow and Keras to identify five different types of flowers. The project explores traditional Convolutional Neural Networks (CNNs) and Transfer Learning using MobileNetV2.

## Dataset

The dataset contains 3,670 flower images across five categories.

- Daisy
- Dandelion
- Roses
- Sunflowers
- Tulips

| Dataset | Images |
|---------|--------|
| Training (80%) | 2,936 |
| Validation (20%) | 734 |
| Total | 3,670 |

[Download Dataset](https://storage.googleapis.com/download.tensorflow.org/example_images/flower_photos.tgz)

## Model Development

### 1. Baseline CNN
Built a convolutional neural network from scratch to extract image features and classify flowers.

### 2. Improved CNN
Modified the architecture to preserve more spatial information and improve classification performance.

### 3. Transfer Learning
Implemented MobileNetV2 pretrained on ImageNet to extract image features. The pretrained layers were frozen, and a custom classification layer was trained.

## Results

| Model | Validation Accuracy |
|-------|--------------------:|
| Baseline CNN | 48.77% |
| Improved CNN | 62.26% |
| MobileNetV2 | **89.78%** |

```mermaid
xychart-beta
    title "Model Performance Comparison"
    x-axis ["Baseline CNN", "Improved CNN", "MobileNetV2"]
    y-axis "Validation Accuracy (%)" 0 --> 100
    bar [48.77, 62.26, 89.78]
```

Transfer learning improved validation accuracy by 41.01 percentage points compared to the baseline CNN.

## Final Model Architecture

| Layer | Output Shape |
|-------|-------------|
| Input | 180 × 180 × 3 |
| Resizing | 224 × 224 × 3 |
| Rescaling | 224 × 224 × 3 |
| MobileNetV2 | 7 × 7 × 1280 |
| Global Average Pooling | 1280 |
| Dropout (0.25) | 1280 |
| Dense | 5 |

## Training Details

| Parameter | Value |
|-----------|-------|
| Optimizer | Adam |
| Learning Rate | 0.001 |
| Loss Function | Sparse Categorical Crossentropy |
| Batch Size | 32 |
| Epochs | 10 |
| Trainable Parameters | 6,405 |
| Training Accuracy | 93.56% |
| Validation Accuracy | 89.78% |
| Validation Loss | 0.3433 |

## Technologies Used

- Python
- TensorFlow
- Keras
- NumPy
- Matplotlib
- Jupyter Notebook

## How to Run

1. Clone the repository.

```bash
git clone https://github.com/Kaushal7725/flower-classifier.git
cd flower-classifier
```

2. Install the required dependencies.

```bash
pip install tensorflow numpy matplotlib jupyter pillow
```

3. Download and extract the dataset into the project directory.

4. Open the Jupyter Notebook.

```bash
jupyter notebook main.ipynb
```

5. Run the cells sequentially.

## Key Learnings

- Image preprocessing and normalization
- Convolutional Neural Networks
- Feature extraction and pooling
- Transfer learning using pretrained models
- Model evaluation and performance comparison
- Saving and loading trained models
- Image classification on custom images

## Author

[Kaushal Gharat](https://github.com/Kaushal7725)

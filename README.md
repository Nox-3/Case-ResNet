# Image Classification with ResNet-18

## Overview
This project implements a ResNet-18 convolutional neural network for image classification using the CIFAR-10 dataset. The ResNet (Residual Network) architecture is known for its skip connections that enable training of very deep networks.

## 🚀 Features
- Implementation of ResNet-18 architecture from scratch using PyTorch
- Training on CIFAR-10 dataset
- GPU support (if available)
- Training metrics monitoring
- Data augmentation for better generalization

## 📂 Project Structure
```
Case-ResNet/
├── Case-ResNet.ipynb     # Main notebook
├── README.md            # This file
└── data/                # Dataset folder (created automatically)
```

## 🛠️ Installation
1. Clone the repository:
   ```bash
   git clone [REPOSITORY_URL]
   cd Puc-Minas---Projetos/Case-ResNet
   ```

2. Install dependencies:
   ```bash
   pip install torch torchvision matplotlib
   ```

## 🚦 How to Use
1. Run the Jupyter notebook:
   ```bash
   jupyter notebook Case-ResNet.ipynb
   ```
2. Execute all cells sequentially
3. The dataset will be downloaded automatically on first run

## 📊 Expected Results
- Test set accuracy: ~90%
- Training time: ~30 minutes on GPU

## 🧠 Architecture
ResNet-18 consists of:
- Initial convolutional layer
- 4 stages with residual blocks
- Global average pooling
- Final fully connected layer

## 📈 Monitoring
The training displays:
- Loss every 100 batches
- Test set accuracy after each epoch

## 📚 Additional Resources
- [ResNet Original Paper](https://arxiv.org/abs/1512.03385)
- [PyTorch Documentation](https://pytorch.org/docs/stable/index.html)

## 👨‍💻 Author

Project developed by Lucas for study and learning purposes.

## 📄 License

This project is for academic use for educational purposes.

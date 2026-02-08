# 🧠 PyTorch CNN Digit Classifier (MNIST)

**Repository:** [https://github.com/arkdey-in/DL_Torch_MNIST](https://github.com/arkdey-in/DL_Torch_MNIST)

A Deep Learning project implementing a Convolutional Neural Network (CNN) from scratch using **PyTorch**. The model is trained on the classic **MNIST dataset** (handwritten digits) and achieves high accuracy using a custom architecture.

The code is optimized for performance, utilizing **MPS (Metal Performance Shaders)** acceleration on macOS (M1/M2 chips) and CUDA on NVIDIA GPUs.

##  Features
- **Custom CNN Architecture:** Implements Convolutional, ReLU, and MaxPool layers manually.
- **Hardware Acceleration:** Auto-detects `mps` (Mac) or `cuda` (Windows/Linux) for faster training.
- **Data Pipeline:** Uses `Torchvision` and `DataLoader` for efficient batch processing.
- **Evaluation Metrics:** Calculates and displays real-time loss and final accuracy percentage.

##  Tech Stack
- **Framework:** PyTorch
- **Dataset:** MNIST (via Torchvision)
- **Architecture:** CNN (2 Conv Layers, 2 Fully Connected Layers)

##  Project Structure
```text
├── main.py              # Main training and evaluation script
├── requirements.txt     # Dependencies
└── README.md            # Documentation
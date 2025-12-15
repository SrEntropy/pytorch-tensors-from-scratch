# pytorch-tensors-from-scratch

Neural networks built entirely from scratch with **PyTorch tensors** — no `nn.Module`, no autograd.  
This project implements forward propagation, backpropagation, manual gradient updates, and training loops to demystify how deep learning works under the hood.

---

## Features
- Manual initialization of weights and biases
- Forward pass with ReLU and softmax activations
- Custom cross‑entropy loss (index‑based)
- Explicit backpropagation with matrix operations
- Parameter updates via gradient descent
- Training loop with mini‑batches
- Accuracy and loss tracking with plots
- Confusion matrix evaluation for MNIST classification

---

## Project Structure
- `tensor_nn.ipynb` → Colab notebook for experiments
- `tensor_nn.py` → Core class implementation
- `images/` → Saved plots (loss/accuracy curves, confusion matrices)

---

## Getting Started

### Requirements
- Python 3.9+
- PyTorch
- Matplotlib
- scikit‑learn
- HuggingFace `datasets`

### Installation
```bash
pip install torch matplotlib scikit-learn datasets

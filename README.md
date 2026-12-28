# CIFAR-10 image classification with a CNN
CNN that classifies images of the CIFAR-10 dataset.

## Dataset
CIFAR-10, 10 classes, 60,000 images, 32 x 32 pixels.

## How to run
1. Run `pip install -r requirements.txt` in the terminal.
2. Open `notebooks/CIFAR10_run_all_check.ipynb` and choose "Run All".

There are two notebooks:
- `CIFAR10_finalassignment_MvH.ipynb` is the final assignment. The analysis is based on the results in this notebook.
- `CIFAR10_run_all_check.ipynb` contains the same code and shows that all cells run from top to bottom without errors.
The results can differ slightly per run, because training on a GPU is not fully deterministic.

## Results
Results from `CIFAR10_finalassignment_MvH.ipynb`
- Test accuracy of baseline model: 71%
- Test accuracy of dropout model: 74.05%

## Files
```
cifar10:
├── models/
    ├──cifar10_cnn_dropout.pth
├── notebooks/
    ├── CIFAR10_finalassignment_MvH.ipynb
    ├── CIFAR10_run_all_check.ipynb
├── report/
├── .gitignore
├── README.md
└── requirements.txt
```
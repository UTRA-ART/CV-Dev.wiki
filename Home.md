Welcome to the Computer Vision and Machine Learning Wiki.

# Getting Started
If you're just getting started, we suggest setting up your environment and then completing the guided tutorials below.

## Setting up your Environment
This project uses [PyTorch](https://pytorch.org/) 1.5 with [Python](https://www.python.org/) 3.7 for model development and [OpenCV](https://opencv.org/) 2.4.0 for image processing.

Even if you are comfortable setting up the environment yourself, we **strongly suggested using a package manager such as [Anaconda](https://www.anaconda.com/products/individual)** since it supports multiple environments simultaneously.

### Install Anaconda
Anaconda is a package manager that is ubiquitous in data science.

Download and install Anaconda for Python 3.7, and create a new development environment called `utra-art-cv` using
```
conda create --name utra-art-cv
```
_If you are on Windows, you will need to be on an Anaconda shell._

Activate the new environment by running
```
conda activate utra-art-cv
```
_When developing for this project, you should always ensure that your environment is set to_ `utra_art_cv`_, and run the above command if not._

### Install NumPy and SciPy
NumPy (a portmanteau of the words "numerical" and "Python") and is a numerical computational library for Python.

Install [NumPy](https://numpy.org/) 1.18.0 by running
```
conda install numpy==1.18.0
```
You can verify the installation by running
```
python -c "import numpy; print(numpy.__version__)"
```
SciPy (a portmanteau of the words "scientific" and "Python") expands on NumPy with numerical algorithms commonly used in practical sciences and engineering.

Install [SciPy](https://scipy.org/) 1.18.0 by running
```
conda install scipy
```
You can verify the installation by running
```
python -c "import scipy; print(scipy.__version__)"
```

### Install Matplotlib
Matplotlib is a library for creating data visualizations in Python.

Install [Matplotlib]() by running
```
conda install -c conda-forge matplotlib
```

### Install PyTorch
PyTorch is a machine learning library for Python.

Install PyTorch 1.5 by running the command given [here](https://pytorch.org/get-started/locally/). Select "Conda" for the package, "Python" for the language, and "None" for CUDA.

_If your system has an [NVidia CUDA Enabled GPU](https://developer.nvidia.com/cuda-gpus#compute), training can be accelerated using CUDA, in which case you should select version 10.1._ 

## Guided Tutorials
These tutorials are aimed at anyone new to the fields of Computer Vision and/or Machine Learning. We only cover the basics, but if you're interested, we've also provided links where you can learn more.

It is highly recommended that these tutorials are completed in order, and before starting, you should make sure that you are comfortable with basic linear algebra and vector calculus.

1. [The Theory of Machine Learning](https://htmlpreview.github.io/?https://github.com/UTRA-ART/ML-Base-Model/blob/master/tutorials/introML1.html): common terminology, and mathematical theory.

2. [Linear Classifiers](): classification models in PyTorch

3. [Image Understanding](): representation of digital images, convolution and filtering in OpenCV.

4. [Convolutional Neural Networks](): CNNs in PyTorch


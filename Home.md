Welcome to the Computer Vision and Machine Learning Wiki. Please direct any questions, comments and/or issues to the author, [Chandra Gummlauru](https://github.com/chandra-gummaluru).

# Getting Started
If you're just getting started, we suggest setting up your environment and then completing the guided tutorials below.

## Setting up your Environment
Install the [Anaconda](https://www.anaconda.com/products/individual) package manager and create a new development environment called `utra-art-cv` using
```
conda create --name utra-art-cv
```
_If you are on Windows, you will need to be on an [Anaconda shell](https://docs.anaconda.com/anaconda/install/verify-install/#conda)._

Activate the new environment by running
```
conda activate utra-art-cv
```
_When installing packages and/or developing for this project, you should always ensure that your environment is set to_ `utra_art_cv`_, and run the above command if not._

Install the following libraries<sup>1</sup> (make sure you are using the `utra-art-cv` environment):
| Library    | Version | Install Command (via Anaonda)
|------------|---------|--------------------------------------------------|
| [NumPy](https://numpy.org/)        | 1.18.5  | `conda install numpy==1.18.5` |
| [SciPy](https://scipy.org/)        | 1.5.0   | `conda install scipy==1.5.0`  |
| [Matplotlib](https://opencv.org/) | 3.2.2   | `conda install -c conda-forge matplotlib==3.2.2` |
| [OpenCV](https://opencv.org/)      | 4.3.0   | `conda install -c conda-forge opencv==4.3.0` |
| [PyTorch](https://pytorch.org)     | 1.5.1   | see [here](https://pytorch.org/get-started/locally/)<sup>2</sup>. |

<sup>1</sup>_If you ever need to install different versions of these libraries for other purposes, you can always set up a second environment._

<sup>2</sup>_If your system has an [NVidia CUDA Enabled GPU](https://developer.nvidia.com/cuda-gpus#compute), training can be accelerated using CUDA, in which case you should select CUDA v10.1._ 

You can verify your installation by running the following:
```
python -c "import numpy;import scipy;import matplotlib;import cv2;import torch;print('NumPy v' + numpy.__version__);print('SciPy v' + scipy.__version__);print('Matplotlib v' + matplotlib.__version__);print('OpenCV v' + cv2.__version__);print('Pytorch v' + torch.__version__);"
```
You should see the following output:
```
NumPy v1.18.5
SciPy v1.5.0
Matplotlib v3.2.2
OpenCV v4.3.0
Pytorch v1.5.0
```

## Guided Tutorials
These tutorials are aimed at anyone new to the fields of Computer Vision and/or Machine Learning. We only cover the basics, but if you're interested, we've also provided links where you can learn more.

It is highly recommended that these tutorials are completed in order, and before starting, you should make sure that you are comfortable with basic linear algebra and vector calculus<sup>3</sup>.

1. [Machine Learning Theory](https://github.com/UTRA-ART/CV-Dev/blob/master/tutorials/tut1.ipynb): common terminology, and mathematical theory.

2. [Linear Classifiers](): classification models in PyTorch

3. [Image Understanding](): representation of digital images, convolution and filtering in OpenCV.

4. [Convolutional Neural Networks](): CNNs in PyTorch

<sup>3</sup>_I highly recommend [3Blue1Brown](https://www.3blue1brown.com/)'s Essence of [Linear Algebra](https://www.youtube.com/playlist?list=PLZHQObOWTQDPD3MizzM2xVFitgF8hE_ab) and [Calculus](https://www.youtube.com/playlist?list=PLZHQObOWTQDMsr9K-rj53DwVRMYO3t5Yr) series for a refresher on these topics._
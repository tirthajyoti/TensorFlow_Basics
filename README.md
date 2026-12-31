# TensorFlow_Basics

* [Basic TensorFlow operations.](https://github.com/tirthajyoti/TensorFlow_Basics/blob/master/TensorFlow%20Basic%20syntax%20and%20constructs.ipynb)
* [Creating own opetration classes to mimic TensorFlow mechanics.](https://github.com/tirthajyoti/TensorFlow_Basics/blob/master/Manually%20building%20NN%20by%20defining%20Class%2C%20Graph%2C%20Operation.ipynb)
* Building simple single and multi-layer perceptrons using Numpy arrays and marices.
* Basic convolutional networks using TensorFlow
* Basic recurrent neural networks using TensorFlow
* Google colab Notebooks (based on the ***["Introduction to TensorFlow for Artificial Intelligence, Machine Learning, and Deep Learning"](https://www.coursera.org/learn/introduction-tensorflow/home/info)*** course from [deeplearning.ai](https://www.deeplearning.ai/) on the **[fashion MNIST dataset](https://github.com/zalandoresearch/fashion-mnist)**


## Reproducible notebook execution

Use Python 3.12 or 3.13 in an isolated environment. From the repository root:

```bash
python -m pip install -r requirements-dev.txt
python -m pytest -q
python scripts/run_notebooks.py --ci
```

Use `python -m notebook` for interactive exploration. GitHub Actions executes
all notebooks in new kernels and uploads outputs as artifacts; checked-in
notebooks intentionally have no stale execution outputs. See MODERNIZATION_REPORT.md.

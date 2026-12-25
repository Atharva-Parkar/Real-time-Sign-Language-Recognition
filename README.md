# ASL fingerspelling recognition from images

This project compares two convolutional neural networks on **static handshape images** from Sign Language MNIST. The second network reached **96.57% test accuracy**, 4.25 percentage points above the first in the saved evaluation.

[Open the notebook](Real_time_Sign_Language_Recognition_Data_Preprocessing_and_Model_Selection.ipynb) · [Read the project report](SignLanguageRecognitionReport.pdf) · [See the alphabet reference](american_sign_language.png)

## What the experiment measures

Each example contains a letter label and 784 grayscale values. The notebook reshapes the pixels into 28 × 28 images, trains each network for 50 epochs and evaluates both on the supplied test set.

| Saved evaluation | Accuracy | Cross-entropy loss |
| --- | ---: | ---: |
| CNN 1 | 92.32% | 0.344 |
| CNN 2 | 96.57% | 0.225 |

The confusion matrix shows which letters the second network confuses. The benchmark covers isolated, static letters. J and Z require motion. The scores do not establish performance on live video, continuous signing or sentence translation.

## Reproduce the comparison

1. Get [Sign Language MNIST](https://www.kaggle.com/datasets/datamunge/sign-language-mnist) and extract `sign_mnist_train.csv` and `sign_mnist_test.csv`. The dataset is distributed separately.
2. Place both CSVs and the included `american_sign_language.png` beside the notebook.
3. Install the dependencies below and run the notebook in order. The architecture diagrams also require the Graphviz system package. You can skip those diagram cells without affecting training.

```sh
python -m pip install tensorflow numpy pandas matplotlib seaborn scikit-learn pydot jupyterlab
python -m jupyter lab Real_time_Sign_Language_Recognition_Data_Preprocessing_and_Model_Selection.ipynb
```

Training is stochastic. The table reports the saved run, so reruns may differ.

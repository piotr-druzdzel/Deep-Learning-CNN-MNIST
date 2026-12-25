# Reading handwritten digits with a small CNN

**Two convolutional networks learn to read the 70,000 digits of MNIST. One has 1.2 million parameters, the other 35 thousand, and they are equally good.**

![Left: validation accuracy per epoch of both networks, meeting at about 99.2 %. Right: 18 digits the large network got wrong with high confidence.](images/mnist-cnn.png)

## What it shows

| Network | Parameters | Test accuracy | Errors in 10,000 |
|:--|--:|--:|--:|
| Two convolutions, one dense layer | 1,199,882 | 99.02 % | 98 |
| Two convolutions with pooling after each | 34,826 | 99.07 % | 93 |

- **Size is not what counts here.** Pooling after each convolution and dropping the dense layer removes 97 % of the parameters and costs nothing: a difference of 5 errors in 10,000 is noise.
- **Confidence is informative.** The large network is at least 99 % sure about 95 % of the images and right on 99.88 % of those. The rest could go to a person.
- **Many of the remaining mistakes are hard for people too**, as the gallery shows. The most common one is a 4 read as a 9 (12 times).

The code is in [CNN_MNIST_with_Keras.ipynb](CNN_MNIST_with_Keras.ipynb); it trains both networks in about a minute on a MacBook.

## Run it

```bash
pip install -r requirements.txt
jupyter lab
```

## Source

Both architectures come from the Keras examples, see [Simple MNIST convnet](https://keras.io/examples/vision/mnist_convnet/). MNIST is by Y. LeCun, C. Cortes and C. Burges and is downloaded by Keras.

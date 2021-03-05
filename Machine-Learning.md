
## Basic Terms

### Normalize 

Normalize means to scale the data in a uniform way so it fits within a preferred range - usually between 0 and 1.

For example if you have a black and white image that you are trying to classify the only actual color is brightness (or a grayscale) and thus you may need to over-illuminate and make all images closer to white than they actually should be so that subsequent analysis is clearer. 

### Gradient

A gradient is an un-attached vector. It tells you where to move by how much. It just does not know what to move yet.

### Loss Function 

A loss function is a function which tells you how much the value you got by performing calculations on the input data differs from the expected value - the one you should have got. There are many types of loss functions.

### Weights

Each neuron in each layer of a neural network has a weight for each of the connections to every neuron in the next layer it is connected to (not every neuron from the previous layer is necessarily connected to every neuron on the next layer). A layer tensor could either refer to a) the tensor containing all the weights of the layer or b) the layer's activation map, which is the previous layer's outputs multiplied by their respective weights. Both are described in a form of a tensor, so a matrix really.

### Tensor 

A tensor is a generalization of vectors and matrices and is easily understood as a multidimensional array.

- https://towardsdatascience.com/quick-ml-concepts-tensors-eb1330d7760f

## Use Cases for Machine Learning Techniques

### Regression / Estimation​

The Regression / Estimation technique is used for predicting a continuous value. For example, predicting things like the price of a house based on its characteristics, or to estimate the Co2 emission from a car’s engine. 

### Classification

A classification technique is used for predicting the class or category of a case, for example, if a cell is benign or malignant, or whether or not a customer will churn.

### Clustering

A form of classification whereby similar "Clustering" groups having similar characteristics are identified, for example, can find customers have similar tastes or purchasing behavior (customer segmentation).

### Associations

Association technique is used for finding items or events that often co-occur, for example, grocery items that are usually bought together by a particular customer

### Anomaly Detection

Anomaly detection is used to discover abnormal and unusual cases, for example, it is used for credit card fraud detection.

### Sequence Mining or Prediction

Sequence mining is used for predicting the next event, for instance, the click stream in websites.

### Dimension Reduction

Dimension reduction is used to reduce the size of data.

### Recommendation Systems

Classify people’s preferences using others who have similar tastes, and recommend new items to them, such as books or movies.

## Models By Domain

- https://github.com/nicknochnack/machine-learning-by-industry

## Libraries for Machine Learning

### AWS Rekognition

- https://aws.amazon.com/rekognition/
- https://docs.aws.amazon.com/rekognition/latest/dg/detect-labels-console.html
- https://medium.com/zenofai/object-detection-in-react-native-app-using-aws-rekognition-ebd39b1270c2

### PyTorch

- https://pytorch.org/
- https://github.com/spinningideas/resources/wiki/PyTorch

### TensorFlow

- https://www.tensorflow.org/
- https://github.com/spinningideas/resources/wiki/Tensor-Flow

### ONNX.js

- https://github.com/microsoft/onnxjs

### Python Libraries

#### Scikit-Learn

Collection of algorithms and tools for machine learning that includes most of the classification, regression, and clustering algorithms, and it’s designed to work with Python numerical and scientific libraries: Numpy and SciPy. 

#### Numpy

Numpy package is a math library to work with N-dimensional arrays in Python. It enables you to do computation efficiently and effectively.

#### SciPy

#### Matplotlib

Library for data visualization and making graphs and plots including 2D plotting as well as 3D plotting.

## Education and Learning Resources

- https://atcold.github.io/pytorch-Deep-Learning/
- [dive into deep learning](https://d2l.ai/index.html)
- https://www.deeplearningbook.org/
- [Andrew Ng's courses](https://www.coursera.org/instructor/andrewng)
- http://neuralnetworksanddeeplearning.com 
- [aladdin persson](https://www.youtube.com/channel/UCkzW5JSFwvKRjXABI-UTAkQ)
- [abhishek thakur](https://www.youtube.com/c/AbhishekThakurAbhi/playlists)
- [venelin valkov](https://www.youtube.com/user/VulkovVenelin)

## Learning Workbenches

### Google Colab

- https://neptune.ai/blog/how-to-use-google-colab-for-deep-learning-complete-tutorial

### Books

- https://github.com/ahkarami/Great-Deep-Learning-Books
- https://www.oreilly.com/library/view/programming-pytorch-for/9781492045342/

## Examples

### Recommendation Engines

- https://betterprogramming.pub/building-a-recommendation-engine-with-pytorch-d64be4856fe7

### Tic Tac Toe

- https://github.com/jamesq9/Tic-Tac-Toe-Machine-Learning-Using-Reinforcement-Learning
- https://adamklecz.wordpress.com/2017/10/30/tic-tac-tensorflow/
- [Google Colab Gist](https://gist.github.com/spinningideas/167374fd8edfbd1a01fb3f2461ce64d1)
- https://github.com/mahowald/tictactoe
- https://playtictactoe.org/

#### Data

- https://github.com/aaditkapoor/tic-tac-toe-ml-project/blob/master/data.csv
- https://archive.ics.uci.edu/ml/machine-learning-databases/tic-tac-toe/

#### PyTorch

- [PyTorch DQN TicTacToe](https://mahowald.github.io/pytorch-dqn/)
- [PyTorch Evolution Strategies TicTacToe](https://github.com/Zeta36/pytorch-es-tic-tac-toe)

##### Tensorflow

- [JS TicTacToe](https://github.com/GantMan/tictactoe-ai-tfjs) + https://www.tensorflowtictactoe.co/
- [Jupyter notebook](https://github.com/fcarsten/tic-tac-toe)
- https://github.com/jamesq9/Tic-Tac-Toe-Machine-Learning-Using-Reinforcement-Learning

### PyTorch

- https://github.com/search?q=react+pytorch
- [React, PyTorch, Netlify](https://github.com/ahmedbesbes/cartoonify)
- https://github.com/Yolantele/pytorch-react-classifier

## Hosting

- https://github.com/ahkarami/Deep-Learning-in-Production

## Data Sets

- https://www.kaggle.com/datasets
- https://pub.towardsai.net/best-datasets-for-machine-learning-data-science-computer-vision-nlp-ai-c9541058cf4f
- https://en.wikipedia.org/wiki/List_of_datasets_for_machine-learning_research

### Music

- https://www.kaggle.com/datasets?search=music
- https://www.kaggle.com/andradaolteanu/gtzan-dataset-music-genre-classification
- https://www.kaggle.com/neisse/scrapped-lyrics-from-6-genres
- https://www.kaggle.com/uciml/msd-audio-features
- https://www.kaggle.com/imsparsh/musicnet-dataset
- https://www.kaggle.com/yamaerenay/spotify-dataset-19212020-160k-tracks




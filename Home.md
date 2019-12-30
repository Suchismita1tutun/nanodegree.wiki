# CNN Architectures

## AlexNet(2012)
* Introduced Relu activation function which prevented vanishing gradient problem. They used Relu activation after every convulational layer and fully connected layer.
* Introduced dropout to solve the overfittig problem taht may occur if the data is too homogeneous
* Introduced data augmentation which  significantly increased the diversity of data available for training models, without actually collecting new data, thus enabling convolutional neural networks to classify objects even when they are placed in different orientations.
* It was a deeper network with 8 layers — 5 convolutional and 3 fully-connected layer and total having 60M parameters.

#### Architecture Diagram
![AlexNet](https://github.com/Suchismita1tutun/nanodegree/blob/master/cnn%20architectures/alex-net.png)
#### Publication : https://papers.nips.cc/paper/4824-imagenet-classification-with-deep-convolutional-neural-networks

## VGGNet(2014)
* The only differenece is that this network stacks more layers onto AlexNet, and use smaller size filters (2×2 and 3×3).
* Visual Geometry Group (VGG) invented the VGG-16 which has 13 convolutional and 3 fully-connected layers . This network has a total of 130M parameters and takes upto 500MB of storage space.They also designed another deeper variant VGG-19 which is 19 layer deep and trained on more than a million images from the ImageNet database.

#### Architecture Diagram
![VGGNet19](https://github.com/Suchismita1tutun/nanodegree/blob/master/cnn%20architectures/vggnet.jpg)
#### Publication : https://papers.nips.cc/paper/4824-imagenet-classification-with-deep-convolutional-neural-networks

## GooglelNet
* The most improvement was adding more convulational filter of different size at a single layer. Covulation with diffrent filter sizes are processed on the same input at each layer . Then  it takes the output from all those convulation operations and concanates those together. This allow the model to take advantage of multilayer feature extraction at each layer.
* The idea of the inception layer is to cover a bigger area, but also keep a fine resolution for small information on the images. So the idea is to convolve in parallel different sizes from the most accurate detailing (1x1) to a bigger one (5x5). 
* GoogleNet was among the first designers to use batch normalisation
* This network was designed in two phases.
 * Inception-v1 (2014) which is 22 layers deep and having 5M parameters.
 * Inception-v1 (2015) which is 22 layers deep and having 24M parametes.
* Take a look at this link https://leonardoaraujosantos.gitbooks.io/artificial-inteligence/googlenet.html

#### Architecture Diagram
* **GoogleNet-Inception-v1**
<img src="https://github.com/Suchismita1tutun/nanodegree/blob/master/cnn%20architectures/googlenet-inception-v1.png" width="300" height="300">

* **GoogleNet-Inception-v3**
<img src="https://github.com/Suchismita1tutun/nanodegree/blob/master/cnn%20architectures/googlenet-inception-v3.png" width="300" height="300">

#### Publication 
* https://arxiv.org/abs/1409.4842
* https://arxiv.org/abs/1512.00567

## RestNet-50 (2015)
* In CNN stacking more layers does not always lead to better performance.It is good upto a certain point after which if you add more layers it will drop the performance. There is an optimal limit to the no of layers we should add. They introduced a new neural network layer — The Residual Block. The most important modification to understand is the ‘Skip Connection’, identity mapping. This identity mapping does not have any parameters and is just there to add the output from the previous layer to the layer ahead.This element wise addition improved gradient propagation.This made backpropagation easier and further solved vanishing gradient problem

*  This network was designed even deeper CNNs (up to 152 layers) without compromising model’s generalisation power.

#### Architecture Diagram
<img src="https://github.com/Suchismita1tutun/nanodegree/blob/master/cnn%20architectures/restnet.png" width="300" height="300">

#### Publication 
https://arxiv.org/abs/1512.03385

## DenseNet
* DenseNet architecture is a logical extension of ResNet.
* DenseNet proposed connecting entire block of layers to one another
* Increasing use of connections between different layers of the network helps for producing diverse features
* Computational trick (Relu,Dropout,batch normalization) have been also introduced alongside them and had a great impact in improving performance.

#### Architecture Diagram
<img src="https://github.com/Suchismita1tutun/nanodegree/blob/master/cnn%20architectures/densenet1.png" width="300" height="300">

#### Publication
https://arxiv.org/pdf/1608.06993v3.pdf








# RESEARCH

## GENERAL
* Git Crash Course: https://www.atlassian.com/git/tutorials/syncing
* GitHub Folder Structure Conventions: https://github.com/kriasoft/Folder-Structure-Conventions

## IMAGE RECOGNITION
* Setting up a Keras Deep Learning Framework Model: https://hackernoon.com/gentle-guide-to-setup-keras-deep-learning-framework-and-build-a-travel-recommendation-engine-part-88d2ed4274d9
* Tutorial object detection algorithm: https://blog.algorithmia.com/deep-dive-into-object-detection-with-open-images-using-tensorflow/
* How neural networks work in context to image recognition: https://medium.com/@ageitgey/machine-learning-is-fun-part-3-deep-learning-and-convolutional-neural-networks-f40359318721
* CNNs for Image Generation: A Paper: https://cs231n.github.io/convolutional-networks/
* Transfer Learning: https://towardsdatascience.com/dog-breed-classification-hands-on-approach-b5e4f88c333e
* More Transfer Learning: https://deeplearningsandbox.com/how-to-use-transfer-learning-and-fine-tuning-in-keras-and-tensorflow-to-build-an-image-recognition-94b0b02444f2
* Image Pre-processing: https://becominghuman.ai/image-data-pre-processing-for-neural-networks-498289068258
* Selecting Optimizers: https://medium.freecodecamp.org/how-to-pick-the-best-learning-rate-for-your-machine-learning-project-9c28865039a8
* Adam: A method for stochastic optimization: https://arxiv.org/abs/1412.6980v8
### DATA SETS
* https://github.com/openimages/dataset
* http://deeplearning.net/datasets/
* https://www.kaggle.com/datasets?sortBy=relevance&group=featured&search=image
* http://imagenet.stanford.edu/index

### PYTHON
* Convert Images to CSV files: https://stackoverflow.com/questions/49070242/converting-images-to-csv-file-in-python
* ANN Visualizer: https://github.com/Prodicode/ann-visualizer

## SELECTING A CNN DESIGN
Summary of article at: https://hackernoon.com/a-comprehensive-design-guide-for-image-classification-cnns-46091260fb92 

Three main metrics to optimize when selecting a CNN for image classification - accuracy, speed, and memory consumption.

All available networks (e.g. AlexNet and Inception) come with their own tradeoffs. These networks may also be modified by pruning, adding more layers, or using different network training techniques.

It is recommended to use either Inception or ResNet style designs, as they are newer than the other networks and offer a relaxed tradeoff between speed and accuracy. ResNet for accuracy and Inception for speed.

Adding more layers will usually increase accuracy at the expense of speed and memory. Also consider the law of diminishing returns.

The recommended activation function to use is ReLU.

The recommended kernel size is 3x3.

It is almost imperative to use data augmentation, as it almost guarantees better accuracy and free extra data. The type of data augmentation depends on the application. E.g. It makes no sense to have upside down trees and roads for a self-driving car application.

The best training optimizer is usually SGD, but it is recommended to follow the same 'style' as the activation function.

Class balancing is ensuring that there isn't a large gap between two or more classes. This is done by using data augmentation, higher weights, and repeating training examples that are in the minority class, and under-sampling examples in the majority class.

When using Transfer Learning, a choice needs to be made regarding which network layers you will keep and which you will retrain. The more similar your data is to the data that the network was trained on (usually ImageNet), the less layers you should be re-training [In our case, our images are similar].

## MOBILE
* Android Developer Guide: https://developer.android.com/guide/

## TESTING
* For Angular: https://angular.io/guide/testing , https://codecraft.tv/courses/angular/unit-testing/overview/
* Jasmine and Karma for Angular: https://codecraft.tv/courses/angular/unit-testing/jasmine-and-karma/
* For Android Studio: https://developer.android.com/training/testing/
* For NodeJS: https://hackernoon.com/a-crash-course-on-testing-with-node-js-6c7428d3da02
* NodeJS: https://mochajs.org/#installation

## DESIGN
* CSS Positioning Guide: https://medium.com/@jacobgreenaway12/taming-the-css-beast-master-positioning-5882bad14458
* Flex Layout Responsive API: https://github.com/angular/flex-layout/wiki/Responsive-API
* Material AngularJS Layout: https://material.angularjs.org/latest/layout/options

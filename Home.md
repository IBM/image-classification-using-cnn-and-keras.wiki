# Short Name

Image Classification using CNN and Keras

# Short Description

Documents Image classification using Convolutional Neural Networks and Keras

# Offering Type

Artificial Intelligence

# Introduction

If you are interested in clickstream analysis with compelling interactive visualization, this code pattern is for you. This code pattern uses Scala in a Jupyter Notebook to ingest and analyze clickstream data. The data is fed into IBM Db2 Event Store which is optimized for event-driven data processing and analytics. Brunel is used to create interactive charts to visualize customer behavior.

If you are interested in high performing image classification methodology, this code pattern is for you. This code pattern uses Python Keras libraries in Jupyter notebook. Machine learning model is created, using data fed into Object Storage, which the classifies images as per training.

# Author

By Vishal Chahal, Manjula Hosurmath, Muralidhar Chavan, Neha Sethia

# Code

* https://github.com/IBM/image-classification-using-cnn-and-keras

# Demo

* N/A

# Video

* https://www.youtube.com/watch?v=ZKsIIKYDXUw

# Overview

Many organisations process application forms, such as loan applications, from it's customers. Along with the application forms, customers provide supporting documents needed for processing applications. Some of these supporting documents could be identity proof document, address proof document. Generally application forms, along with supporting documents, are scanned and captured into the organisation's systems for further processing of applications. When the system is fed with a set of all these scanned documents, it needs to identify the form document so that it can process it further. This code pattern shows how to classify images and identify application form document among them.

In this code pattern, we have considered applications for Purchase Agreement and Rental Agreement. Typical documents that are submitted for these applications are PAN (Permanent Account Number) card, Driving License, Cheque leaf, Passport and the application form itself. This code pattern identifies the application form document from all the other types of documents.

We will use Python, Jupyter notebook, CNN in Keras libraries and IBM Cloud Object Storage


# Flow

![WKSCreateProject](https://github.com/IBM/image-classification-using-cnn-and-keras/blob/master/images/Architecture.png)

1. User uploads test images to IBM Cloud Storage.
2. User adds Cloud Object Storage credentials, in Jupyter notebook, for the test images uploaded. User runs the notebook.
3. Notebook pulls images from Cloud Object Storage and classifies the images using trained machine learning model.


# Included components
* [IBM Watson Studio](https://console.bluemix.net/catalog/services/watson-studio): Analyze data using RStudio, Jupyter, and Python in a configured, collaborative environment that includes IBM value-adds, such as managed Spark.

* [IBM Cloud Object Storage](https://console.bluemix.net/catalog/infrastructure/cloud-object-storage): An IBM Cloud service that provides an unstructured cloud data store to build and deliver cost effective apps and services with high reliability and fast speed to market.

# Featured technologies
* [Jupyter Notebooks](http://jupyter.org/): An open-source web application that allows you to create and share documents that contain live code, equations, visualizations and explanatory text.
* [Artificial Intelligence](https://www.computerworld.com/article/2906336/emerging-technology/what-is-artificial-intelligence.html): Intelligence demonstrated by machines, in contrast to the natural intelligence displayed by humans.
* [Machine Learning](https://searchenterpriseai.techtarget.com/definition/machine-learning-ML): Uses statistical techniques to give computer systems the ability to "learn" with data
* [Python](https://www.python.org/): An interpreted high-level programming language for general-purpose programming

# Blog

* http://developer.ibm.com/code/?p=37788&preview=1&_ppp=99a074a66f

Image processing has very wide applications and is applicable to almost all domains. With the availability of cognitive services, it can be augmented to build solutions that are of far reaching consequences. Some of the areas where it is applicable are Medicine, video analysis, pattern recognition, robot vision, remote sensing among a host of other areas. And since image processing is a compute intensive process, algorithms and methodology used can be critical.

One of the use cases of image processing can be in processing application forms where various documents like Driving license, passport, cheque leaf etc.. are submitted along with application forms which are scanned and stored. These images need to be classified as per their classes for taking actions further. The application forms so identified will need to be read and information identified. The use case can further be extended, e.g. answering natural language questions from application form documents, identifying objects, making robots understand what they see etc..

Convolutional Neural Networks (CNN) using Keras libraries in python can be used to classify images. CNNs are low compute, pre-trained models and hence will take lesser time and resources compared to other image classification techniques. Specific machine learning model is required to be built and trained on a set of data before using image classification. Then, given a set of images, the machine learning model will list classify images accordingly.

The code pattern hosted at https://github.com/IBM/image-classification-using-cnn-and-keras demonstrates the use of CNN and Keras used for image classification. This code pattern is a part of composite code pattern that showcases extensibility of image classification use case to information extraction from images capability. You can visit the code pattern to understand how to build and run image classifier using CNN and Keras.


# Links
* [**Convolutional Neural Network**](https://en.wikipedia.org/wiki/Convolutional_neural_network)
* [**Keras Documentation**](https://keras.io/)
* [**Watson Studio**](https://www.ibm.com/cloud/watson-studio)
* [**Object Storage**](https://www.ibm.com/cloud/watson-studio)
* [**IBM Visual Recognition Service**](https://www.ibm.com/cloud/watson-visual-recognition)

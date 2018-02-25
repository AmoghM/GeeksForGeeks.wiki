# Distant Supervision for category extraction via Piecewise Convolution Neural Network (PCNN) using PyTorch
### What is Distant Supervision?
* Distant Supervision is a technique which employs the use of weakly labeled training dataset. Most of the machine learning architecture is trained via supervised learning technique. This technique requires the availability of large quantity of labeled dataset to ensure good accuracy, precision, and recall score. Such an approach is not only expensive in terms of time and money if the dataset is absent, but also the absence of large dataset with correctly labeled classes can yield poorly trained model.
* Distant supervision alleviates the issue of having good quality dataset by using the limited amount of labeled data. 

### How does the Distant Supervision works?
* In distant supervision, the machine trains itself on a small amount of dataset and generates examples presumed to be correct for retraining. After several iterations, the machine learns itself owing to the yield of large training example. The performance of the machine though depends on the number of instances classified incorrectly.

### What is category extraction?
* Using distant supervision technique, we can train the machine to automatically detect categories by providing few labeled examples. For example,

| Sentence                                                             | Entity        | Category |
| -------------------------------------------------------------------- | ------------- | ---------|
| 2018's New York fashion week was dominated by the pacific-blue color | pacific-blue  | Color    |
| Taffeta is one of the most widely used fabric for wedding dress      | Taffeta       | Material |

In the above examples, we feed the machine with such labeled data to detect the entities present the sentence to classify the correct category.

### What is PCNN?
PCNN is a variant of Convolution Neural Network where instead of having one pooling layer on the entire feature map, we use three pooling layer by inherently breaking the sentence into three parts across the position of entities in it. The internal context includes the characters inside the two entities, and the external context involves the characters around the two entities [[1]](http://www.emnlp2015.org/proceedings/EMNLP/pdf/EMNLP203.pdf).

### PCNN Architecture-
![](http://i67.tinypic.com/jh57v7.png)

(_source_: _[Zeng, Daojian, et al. "Distant supervision for relation extraction via piecewise convolutional neural networks.](http://www.emnlp2015.org/proceedings/EMNLP/pdf/EMNLP203.pdf)_)

### PCNN Diagramatic implementation using PyTorch
![](http://i65.tinypic.com/6dth0g.jpg)
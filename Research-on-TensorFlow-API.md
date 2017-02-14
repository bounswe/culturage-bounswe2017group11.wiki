# What is API?

An API (Application programming interface) is, as the full name refers, an interface consisting of tools methods, protocols, structures etc. for constructing application softwares. 

An API provides convenient ways to programmers for using some services etc. By making use of abstraction APIs enable programmers to build programs without needing to know inner workings of the server, database, computer hardware…

# TensorFlow API
![](https://upload.wikimedia.org/wikipedia/commons/thumb/a/a4/TensorFlowLogo.png/330px-TensorFlowLogo.png)
## Brief History of TensorFlow

Starting in 2011, Google Brain (a deep learning research project at Google) built **DistBelief** as their first-generation, proprietary, machine learning system. More than 50 teams at Google and other Alphabet companies have deployed DistBelief's deep learning neural networks in Google's commercial products.

Google assigned computer scientists, to simplify and refactor the codebase of DistBelief into a faster, more robust application-grade library, which became **TensorFlow**.

## The Internal Structure of TensorFlow

A TensorFlow computation is described by a directed graph, which is composed of a set of nodes. The graph represents a dataflow computation, with extensions for allowing some kinds of nodes to maintain and update persistent state and for branching and looping control structures within the graph in a manner similar to Naiad. Clients typically construct a computational graph using one of the supported frontend languages (C++ or Python).

In a TensorFlow graph, each node has zero or more inputs and zero or more outputs, and represents the instantiation of an operation. Values that flow along normal edges in the graph (from outputs to inputs) are tensors, arbitrary dimensionality arrays where the underlying element type is specified or inferred at graph-construction time. Special edges, called control dependencies, can also exist in the graph: no data flows along such edges, but they indicate that the source node for the control dependence must finish executing before the destination node for the control dependence starts executing.

## Where to Use TensorFlow

Tensorflow has used in various [applications](https://www.tensorflow.org/resources/uses). Some of them is constructed by Google.

### 1. RankBrain
When you search some keyword in Google, you will see ranked results. The first result is probably the most relevant result. In the backend of the google search engine, there is a unique search algorithm and in the last years, google improved this algorithm via using Tensorflow which is a neural network library.

### 2. Inception Image Classification Model
Google uses Tensorflow for image classification model. It has higher accuracy than old State-of-Art solution. It has won the 2014 Imagenet image classification challenge. For more information, here is the Arxiv paper. https://arxiv.org/abs/1409.4842

### 3. Google Translate
If you've used Google Translate in the last months, you can see that the results is better for English-Turkish and some other languages. Google uses Tensorflow too in this model and Google is using some intermediary language.

## Examples Codes 

```
import tensorflow as tf

# Create a Constant op that produces a 1x2 matrix.
# The op is added as a node to the default graph.
#
# The value returned by the constructor represents the output of the Constant op.
matrix1 = tf.constant([[3., 3.]])

# Create another Constant that produces a 2x1 matrix.
matrix2 = tf.constant([[2.],[2.]])

# Create a Matmul op that takes 'matrix1' and 'matrix2' as inputs.
# The returned value, 'product', represents the result of the matrix multiplication.
product = tf.matmul(matrix1, matrix2)

# TensorFlow does not actually run any computation
# until the session is created and the run function is called.

# Launch the default graph.
sess = tf.Session()

# The call 'run(product)' thus causes the execution of three ops in the
# graph: the two constants and matmul.

# The output of the matmul is returned in 'result' as a numpy `ndarray` object.
result = sess.run(product)
print(result)
# ==> [[ 12.]]

# Close the Session when we're done.
sess.close()
```
**Good Examples:** [https://github.com/aymericdamien/TensorFlow-Examples](https://github.com/aymericdamien/TensorFlow-Examples)

## General Feedbacks About TensorFlow

TensorFlow is preferred due to having faster compile time than the other deep learining tools, better computational graph visiualization and subgraph execution. Fly execution of sub components making its way into workflow easily. Furthermore, having rapid deployment feature makes able models can to be deployed easily on a variety of devices.

On the other hand, due to lack of Windows support who develops in Windows and lack of Symbolic loops, tensorflow is disliked. Moreover, it is been claimed that tensorFlow performs nontrivially worse than its competitors, in both speed and memory usage and Google is working on fixing this.

## Our Thoughts About TensorFlow

If we want to learn machine learning algorithms, one of the best tools for this purpose would be TensorFlow algorithm. If we don’t want to use any library in our project, it will be like using a smartphone without installing any extra apps. For this reason, TensorFlow gives us great advantage especially for someone who wants to improve himself/herself about voice and image processing.

All in all, anyone familiar with Python or C++ can easily import TensorFlow to their projects and continue with it. It seems user friendly and guides are available on the TensorFlow webpage. Also thanks google for open sourcing software that sits at the heart of its company. 
## Getting Started

Install `Anaconda`: https://www.continuum.io/downloads

The reason Anaconda is recommended, rather than the native version of Python your computer, is that Anaconda makes it easy to create and manage virtual environments. No need to worry about this too much when you are just starting out. Trust us that it will come in handy later  :)  

## Python 3 or Python 2?

Python 3! Why? Because Python 3 handles different encodings much better than Python 2. [Click here to read more](http://pythoncentral.io/encoding-and-decoding-strings-in-python-3-x/). 

It also has more deep learning libraries, more libraries in general, and Python 2 is officially ending support soon. There's really not any good reason to use Python 2 anymore. 


## Jupyter Notebooks 
[Jupyter Notebooks](http://jupyter.org/) is one way to make programming in Python more interactive. You can start a Jupyter Notebook session on your local computer by typing `jupyter notebook` in the terminal, which will connect to your local host.  

If you would like to use the Jupyter notebooks on a remote server, you can use SSH tunneling.

`ssh -L 8888:localhost:8888 <user>@<server>`

then you just connect to localhost:8888

Or you could do `ssh -L 80:<server>:8888 <user>@<server>` and you don't have to specify the port, just type "localhost" in the browser.
 

## Python tutorials


## Libraries for NLP
[NLTK: Natural Language Toolkit](http://www.nltk.org/)
*  A good library for Python beginners

[SpaCy](https://spacy.io/)
*  Faster than NLTK and more advanced, but less stable.

[Py-processors](https://github.com/myedibleenso/py-processors)
* Based on [this Scala library](https://github.com/clulab/processors) developed by the CLU Lab at the University of Arizona. Has special capabilities for working with biomedical text. 


## Libraries for Machine Learning 
[Scikit Learn](http://scikit-learn.org/stable/)
* Basic machine learning algorithms. 

[Gensim](https://radimrehurek.com/gensim/)
* Do topic modeling, train word2vec or doc2vec, and more

## Libraries for Deep Learning

[Keras](https://keras.io/)
* [Cheat Sheet](https://www.datacamp.com/community/blog/keras-cheat-sheet)

[PyTorch](http://pytorch.org/)

[TensorFlow](https://www.tensorflow.org/)
 
## Libraries for Linear Algebra
[Numpy](http://www.numpy.org/)
* Very common library used for NLP/ML
* [Cheat Sheet](https://www.datacamp.com/community/blog/python-numpy-cheat-sheet)

## Libraries for Data Visualization 
[Plotly](https://plot.ly/python/)
* It works inside Jupyter Notebooks as well!

## Other resources
[Cheat Sheet of Machine Learning and Python (and Math) Cheat Sheets](https://unsupervisedmethods.com/cheat-sheet-of-machine-learning-and-python-and-math-cheat-sheets-a4afe4e791b6)
* A cheat sheet of cheat sheets for ML libs in Python, as well as math cheat sheets

[English Stopwords and Python libraries](https://martinapugliese.github.io/english-stopwords/?utm_content=bufferbeb96&utm_medium=social&utm_source=twitter.com&utm_campaign=buffer)
* Python libraries to help you clean your data of stopwords 

[Tales of Data Science](https://github.com/martinapugliese/tales-science-data)
* Jupyter Notebooks for all areas of data science
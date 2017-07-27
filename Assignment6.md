Assignment 6

1. 1. Pick any dataset from the dataset sheet in class sheet and make one prediction model using your imagination –Linear regression.–Logistic regression

Data:
![](https://github.com/VinuthnaGummadi/Python/blob/master/PhytonProject/Assignment6/Documentation/2.JPG)

Output with multiple linear
![](https://github.com/VinuthnaGummadi/Python/blob/master/PhytonProject/Assignment6/Documentation/1.JPG)

2. Solve T Shirt size problem as illustrated in class using any of the clustering methods.

Tried solving and clustering the values and below is the output:

![](https://github.com/VinuthnaGummadi/Python/blob/master/PhytonProject/Assignment6/Documentation/3.JPG)

3. Explain and give an example of any of the clustering techniques below:•Spectral •Hierarchical

Hierarchial Clustering Technique:
It is defined as several different ways of measuring distance (or dissimilarity as the case may be) between the rows or between the columns of the data matrix, depending on the measurement scale of the observations.

Example:
import numpy as np from scipy.cluster.hierarchy import linkage, dendrogram import matplotlib.pyplot as plt value = np.array([[2,2],[2.1,2.1],[4,4],[5,5],[6,6.5], [4.5,5]]) plt.scatter(value[:,0], value[:,1], s=50) linkage_matrix = linkage(value, "ward") dendogram = dendrogram(linkage_matrix, truncate_mode='none') plt.title("Hierarchical clustering") plt.show()

output:
![](https://github.com/VinuthnaGummadi/Python/blob/master/PhytonProject/Assignment6/Documentation/4.JPG)
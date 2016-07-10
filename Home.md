<img src="https://github.com/AdeuAndreu/ADHD_Project/blob/master/images/C4expA.png" alt="Drawing" width="200" height="200" />



# 1.Introduction

* Explain ADHD 
* Methods: el casco, preprocess data(tranformada fourier,bandas,bandpower ratio)
* Source of the data: Starlab, proyecto Europeo

# 2.Outline

# 3.Visualizacion general:
Verde: 0 seguramente sano 
Rojo: 1 seguramente enfermo
Nombrar lo de las epochs
MeanBandPower VS Band/ 2d superficie BandPower VS Band/3d Surface All sujects/Pairplot Correlaciones c4 para A,B y C / Matriz correlaciones

# 4.Clustering
* Explicar tipos de clustering que se han hecho
* Efecto normalización
* Explicar mayority
* Figuras: Dendrograma/ PCA/PCA eigenstates 


# 4.2. Hierarchical Clustering

<img src="https://github.com/AdeuAndreu/ADHD_Project/blob/master/images/clustering/expA_dendrogram.png" alt="Drawing" width="2000" height="400" />

<img src="https://github.com/AdeuAndreu/ADHD_Project/blob/master/images/clustering/expB_dendrogram.png" alt="Drawing" width="2000" height="400" />


<img src="https://github.com/AdeuAndreu/ADHD_Project/blob/master/images/clustering/expC_dendrogram.png" alt="Drawing" width="2000" height="400" />

# 4.3. Spectral Clustering

In contrast with the previous types, spectral clustering takes advantage of the idea of connectivity. As its name indicates, connectivity exploits the idea of how well connected are the sample points; in other words, how similar are they. For this reason, computing the similarity matrix (sometimes also called affinity matrix) is essential and represents the first step. This matrix contains the distances between one sample point and the other ones. Since the distance of one point and itself is zero, the elements of the diagonal of the affinity matrix are zero. Afterwards, this matrix is eigen-decomposed via spectral methods and the clustering is performed to the resulting eigenvectors. All these technical operations are performed by the Scikit-Learn. However, as it occurs with many clustering methods, the number of clusters is an input and the election justified.

<img src="https://github.com/AdeuAndreu/ADHD_Project/blob/master/images/clustering/expA_eigenvalues.png" alt="Drawing" width="200" height="200" /> <img src="https://github.com/AdeuAndreu/ADHD_Project/blob/master/images/clustering/expB_eigenvalues.png" alt="Drawing" width="200" height="200" /> <img src="https://github.com/AdeuAndreu/ADHD_Project/blob/master/images/clustering/expC_eigenvalues.png" alt="Drawing" width="200" height="200" />

In practice, a good heuristic procedure to infer the number of clusters is precisely counting the number of different from zero eigenvalues. This is for the ideal case, but note that in Experiment A, the largest eigenvalue is approximately 30, while the second one is around -6. The value of the third is -3, one order of magnitude less than the largest one, so all the remaining eigenvalues, including this one, are neglected for the clustering. As it can be observed from the other plots, this reasoning is analogous for experiments B and C, and the number of clusters is assumed to be 2: kids with and without ADHD.

# 5.Visualizacion con el clustering
Poner las gráficas con el mayority: Grafica 2d, grafos...

# 6.Supervised learning:
Superficie 2d con los dos PCA comparando los distintos metodos

***

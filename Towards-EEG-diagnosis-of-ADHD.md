by Ainhoa Hermoso, Andrés Rojas, Carles Panadès, Cecilia Girón, Mirta Rodriguez

Supervisor: Laura Igual

In collaboration with Starlab Neuroscience Research. 

# 1. Introduction

ADHD (Attention-Deficit/Hyperactivity Disorder) is a mental disorder characterized by inattention, hyperactivity and impulsivity at higher levels than the ones considered as typical for a given level of development. Children with ADHD often have difficulties in school due, at least in part, to an inability to sit still for long periods of time, to follow classroom rules, and to attend to assignments. In addition, their behavior may be off-putting to peers, possibly resulting in social rejection.  The exact causes of ADHD are not known. Some studies support the idea that children with ADHD have slightly smaller brains, especially in frontal cortical areas (~5%), which are involved in executive functions (e.g., impulse control) and coordination of movements. Other researchers strongly suggest that one possible biomarker for ADHD is the increased EEG power in the theta band at rest. In fact, electroencephalography (EEG) was one of the first techniques used to examine systematically the cortical activity of the human brain. Essentially EEG technique is a monitorization of the electric brain signals in the form of electric potential recorded from 20 to 256 electrodes attached to a human scalp.

<img src="https://github.com/AdeuAndreu/ADHD_Project/blob/master/images/visualization/Figure1_EEGChannelImage_v2.png" alt="Drawing" width="700" height="350" />

The EEG potential fluctuations arise from the synchronous firing of large collections of neurons. Because the electrical potentials are recorded on the scalp, far from the cortical region or patch from which the signals originate, only electrical source potentials that are highly synchronous or spatially consistent are detectable in the scalp EEG signals. EEG scalp channel data sum these changing cortical source processes with excellent time resolution (1-10 ms), but relatively poor spatial resolution. Non-brain source processes (from eye movements, scalp muscles, line noise, etc) also contribute to scalp EEG signals. These voltage traces of EEG signals are a superposition of many periodic signals and the ranges of the associated frequencies are categorized as follows:

- Delta band: from 1 to 4 Hz.
- Theta band: from 4 to 8 Hz.
- Alpha band: from 8 to 13 Hz.
- Beta band: from 13 to 30 Hz.
- Gamma band: from 30 to 40 Hz. 

<img src="https://github.com/AdeuAndreu/ADHD_Project/blob/master/images/visualization/Figure2_EEGsignal.png" width="600" height="300" />

In order to extract information from the overall EEG signal, Fourier Transforms and related spectral methods are usually employed to obtain the relative weight of each frequency band. These frequency bands often dominate particular human brain states. For example, frequencies lower than about 1 or 2 Hz is dominant during deep sleep and in many coma and anaesthesia states. Additionally, different combinations of these rhythms may be associated with behavioral or cognitive state, brain location, or by other criteria. In our particular case, the ADHD-patients show an increase in the frontocentral theta band activity and the theta to beta (θ/β) power ratio during rest, compared to non-ADHD controls. It is likely, therefore, to use these measures to characterize neurophysiological differences between and within ADHD and non-ADHD subjects and lead to more precise clinical diagnosis. The aim of the present work is to make a quantitative analysis of the EEG data of several ADHD and non-ADHD subjects, and to develop a mathematical tool that classifies them in healthy or putative ADHD subjects.

In order to achieve this goal, Starlab company has provided totally-anonymized data of several subjects (with and without ADHD,n=335) performing three different tasks: 1) attentional task, 2) close eyes resting state, and 3) open eyes resting state task. For each subject, the mean (over different time epochs) band power, as well as the mean band power ratio between two unknown frequencies is provided for 8 electrodes (Fp1, F3, C3, Fz, Cz, Fp2, F4 and C4) and 7 frequency bands (Theta2+Alpha, Theta, Alpha, Global Beta, Top Beta, Bottom Beta and Gamma). This means that for each patient, 64 features are given. Later, in a second subset of data, band power and band power ratio for each time epoch were provided.

# 2. General Visualization
## 2.1. Band Powers

For the sake of acquiring a deeper knowledge of the provided data, it is desirable to visualize some general parameters of the data. Firstly, as it can be observed in the following figure, the power of each frequency-band interval for all the subjects in each different experiment has been plotted. In each electrode, the subjects have been ordered by their decreasing value in the theta band: the largest variability between subjects is shown for smaller band-frequencies, especially in theta band. Unexpectedly, a clear inverse correlation between the theta peak and alpha peak for some of the electrodes (F3, C3 and C4) in Experiment B has been found: when the theta peak decreases between subjects the alpha peak shows an increase. Similarly but with a smaller effect has been observed for electrode C3 in the Experiment C.

<img src="https://github.com/AdeuAndreu/ADHD_Project/blob/master/images/visualization/Figure3_BandPowerAllSubjects.png"/>

In order to appreciate the similarities or differences between experiments, the mean power across subjects for each band and electrode are plotted in two different ways but with equal information. The similarity between experiment A and C is clear, with Experiment A showing a slightly higher peak for the theta band in electrodes CZ and FZ. Experiment B showed a smaller power for most of the electrodes and bands. This result is of great assistance to identify each spectrogram with the three different task conditions.  Note that A and C are similar but with a higher peak in theta for experiment A. Then, it has been determined that experiment A must be the attentional task, whilst experiment B the open eyes resting state task, thus following that experiment C is the close eyes resting state task.

<img src="https://github.com/AdeuAndreu/ADHD_Project/blob/master/images/visualization/Figure5MeanBandPower2D.png"/>

<img src="https://github.com/AdeuAndreu/ADHD_Project/blob/master/images/visualization/Figure4MeanPower.png"/>

We also analyzed the temporal dependency of the mean power and power ratio (not shown) across subjects for all the bands and electrodes. No systematic temporal fluctuations between subjects were found (as you can see the standard error bar is quite small) for the three experiments, the signal was quiet stable in all the different cases.
 So for simplicity, we decided that for the next steps we were going to use the overall power and power ratio. This generalization is regularly done in EEG studies.

<img src="https://github.com/AdeuAndreu/ADHD_Project/blob/master/images/visualization/Figure8_MeanPowerEphocsExpAll.png"/>

For detailed procedure look at the notebook [Visualization Pre and Post clustering](https://github.com/AdeuAndreu/ADHD_Project/blob/master/VisualizationPre%26Post.ipynb)
and [Visualization Epochs](https://github.com/AdeuAndreu/ADHD_Project/blob/master/VisualizationEpochs.ipynb)
## 2.2. Correlations
For each electrode, histogramas and scatterplots have been plot to visualize correlations between bands and bandpower. Thus, some interesnting relationships can already been seen, in particular with the band power values. Even more, when comparing these plots between experiments, results are very similiar. This leads to further study whether correlations between bands stand independent of the label (healthy or sick) assigned to a subject (section 4).

Experiment A and electrode C4
<img src="https://github.com/AdeuAndreu/ADHD_Project/blob/master/images/pairplots/Experimento_A/C3Experimento%20A.png" alt="Drawing"/>
Experiment B and electrode C4
<img src="https://github.com/AdeuAndreu/ADHD_Project/blob/master/images/pairplots/Experimento_B/C3Experimento%20B.png" alt="Drawing"/>
Experiment C and electrode C4
<img src="https://github.com/AdeuAndreu/ADHD_Project/blob/master/images/pairplots/Experimento_B/C3Experimento%20B.png" alt="Drawing"/>


# 3. Clustering

In principle, the main objective of the present work is the classification of the patients in two categories: children with and without ADHD. Since no prior information about the patients is known, from the Data Science point of view, this is a problem of Unsupervised Learning. Such method contains all kinds of techniques that try to summarize and give insight into the main features of the data. Among them, the most famous is the cluster analysis. The core idea behind clustering is the partition of data into groups under some kind of similarity criteria when no predefined categories/classes are available.

There is a wide variety of clustering methods and each one of them possesses pros and cons depending on the nature of the data. In the present section, five different clustering techniques are reviewed briefly and applied in an effort to classify the patients:

- K-means Clustering.
- Hierarchical Clustering.
- Spectral Clustering.
- Self-organizing Map.
- Gaussian Mixture Models.

Besides clustering the data, it is also crucial to do a proper representation. For instance, in our case, the number of features is 64, so it is impossible to make a plot of the full feature space. For this reason a dimensionality reduction technique is necessary and the Principal Component Analysis (PCA) is the choice. This a statistical procedure that decomposes a multivariate set of data in a set of successive orthogonal components that explain a maximum amount of the variance. In a nutshell, representations in a two-dimensional PCA-space suffice to visualize the patients and the results of the clustering, which are labelled with 0 or 1 in all the subsequent plots.

## 3.1. K-means Clustering

The K-means Clustering is the simplest, as well as the most widespread method for clustering. Essentially, the algorithm clusters data by trying to separate samples in groups of equal variance. The resulting clusters tend to be convex and spherical, which is not necessarily true. In addition, and  as it occurs with many clustering methods, the number of clusters has to be prescribed beforehand. Since we are interested in classifying the data in two clusters (ADHD/no-ADHD patients), this is not a problem, but it is important to measure the performance of the clustering. This is where the Silhouette Coefficient comes into play.

The Silhouette Coefficient is calculated using the mean intra-cluster distance and the mean nearest-cluster distance. Any distance metric can be employed, and the Euclidean distance is chosen. The score is bounded between -1 (bad performance) and +1 (good performance). For Experiment A, the highest value of the Silhouette Coefficient is 0.27 and corresponds to two clusters, and then it decreases monotonically as the number of clusters increases. The same tendency is observed for experiments B and C, whose values are 0.23 and 0.22, respectively.


<img src="https://github.com/AdeuAndreu/ADHD_Project/blob/master/images/clustering/expA_kmeans++.png" alt="Drawing" width="200" height="200" /> <img src="https://github.com/AdeuAndreu/ADHD_Project/blob/master/images/clustering/expB_kmeans++.png" alt="Drawing" width="200" height="200" /> <img src="https://github.com/AdeuAndreu/ADHD_Project/blob/master/images/clustering/expC_kmeans++.png" alt="Drawing" width="200" height="200" />

In principle, the score is higher when clusters are dense and well-separated, which relates to a standard concept of a cluster. The top figures represent the results from the K-means clustering for the three experiments in the space of the two main PCA components. For Experiment A, the data is sparse, but well-separated, while in the other two cases (B and C), it is the opposite. This explains the fact that the values of the Silhouette Coefficients are not that high, despite the algorithm is capable of separating both sets quite efficiently.

## 3.2. Hierarchical Clustering

Besides being an interesting clustering technique, hierarchical clustering might be potentially really useful for the purpose of diagnosis. In hierarchical clustering, algorithms build nested clusters by merging or splitting them successively. This hierarchy of clusters is represented with a tree diagram called dendrogram. In fact, this is an appropriate method of clustering because of its interpretability and, in our scenario, it can be observed how patients are grouped.

Nevertheless, there is a wide variety of options for the hierarchical clustering. For instance, the linkage criterion determines the distance between sets of observations as a function of the pairwise distances between observations. Since not much is known about the patients, the hierarchical clustering is performed with the Ward criterion, which is considered to be the "default" option in the literature. In this case, the criterion for choosing the pair of clusters to merge at each step is based on the optimal value of an objective function. Again, many choices are possible here, and for the sake of comparison, the sum of squared differences is employed. In this sense, this option (Ward linkage criterion using the Euclidean distance) is similar to the k-means objective function but tackled with a hierarchical approach.

<img src="https://github.com/AdeuAndreu/ADHD_Project/blob/master/images/clustering/expA_dendrogram.png" alt="Drawing" width="2000" height="400" />

The upper figure represents the resulting dendrogram for Experiment A. A common practice for this clustering method is checking the Cophenetic Correlation Coefficient. This compares the actual pairwise distances of all the samples to those implied by the hierarchical clustering. The closer the value is to 1, the better the clustering preserves the original distances. This is not our case, because it has a value of 0.54. This is only normal considering the nature of our data, as well as its sparsity and fluctuations. At first glimpse, it is clear that the hierarchical clustering does a good job classifying the data and is able to separate the patients in two clusters. Note that the distance necessary for these two classes to be formed is around 25 and it is not until approximately 50 that they would merge.

<img src="https://github.com/AdeuAndreu/ADHD_Project/blob/master/images/clustering/expB_dendrogram.png" alt="Drawing" width="2000" height="400" />

For experiments B and C, the Cophenetic Correlation Coefficient is 0.45 and 0.41, for the same reasons explained in the previous paragraph. Furthermore, Experiment C is quite similar to Experiment A, which is not the exact case for Experiment B. The latter exhibits that the first cluster is formed around 35, while the other one approximately at 45, which merges with a not-so-well-connected branch (in cyan).

<img src="https://github.com/AdeuAndreu/ADHD_Project/blob/master/images/clustering/expC_dendrogram.png" alt="Drawing" width="2000" height="400" />

Whatever the case, hierarchical clustering provides a good classification of all the patients in two separated categories.

<img src="https://github.com/AdeuAndreu/ADHD_Project/blob/master/images/clustering/expA_hierarchical.png" alt="Drawing" width="200" height="200" /> <img src="https://github.com/AdeuAndreu/ADHD_Project/blob/master/images/clustering/expB_hierarchical.png" alt="Drawing" width="200" height="200" /> <img src="https://github.com/AdeuAndreu/ADHD_Project/blob/master/images/clustering/expC_hierarchical.png" alt="Drawing" width="200" height="200" />

## 3.3. Spectral Clustering

In contrast with the previous types, spectral clustering takes advantage of the idea of connectivity. As its name indicates, connectivity exploits the idea of how well connected are the sample points; in other words, how similar are they. For this reason, computing the similarity matrix (sometimes also called affinity matrix) is essential and represents the first step. This matrix contains the distances between one sample point and the other ones. Since the distance of one point and itself is zero, the elements of the diagonal of the affinity matrix are zero. In order to be consistent with the previous clusterings, the Euclidean distance is again considered. Afterwards, this matrix is eigen-decomposed via spectral methods and the clustering is performed to the resulting eigenvectors. All these technical operations are performed by the Scikit-Learn. However, as it occurs with many clustering methods, the number of clusters is an input that has to be prescribed.

<img src="https://github.com/AdeuAndreu/ADHD_Project/blob/master/images/clustering/expA_eigenvalues.png" alt="Drawing" width="200" height="200" /> <img src="https://github.com/AdeuAndreu/ADHD_Project/blob/master/images/clustering/expB_eigenvalues.png" alt="Drawing" width="200" height="200" /> <img src="https://github.com/AdeuAndreu/ADHD_Project/blob/master/images/clustering/expC_eigenvalues.png" alt="Drawing" width="200" height="200" />

In practice, a good heuristic procedure to infer the number of clusters is precisely counting the number of different from zero eigenvalues. This is for the ideal case, but note that in Experiment A, the largest eigenvalue is approximately 30, while the second one is around -6. The value of the third is -3, one order of magnitude less than the largest one, so all the remaining eigenvalues, including this one, are neglected for the clustering. As it can be observed from the other plots, this reasoning is analogous for experiments B and C, and the number of clusters is assumed to be 2: kids with and without ADHD.

<img src="https://github.com/AdeuAndreu/ADHD_Project/blob/master/images/clustering/expA_spectral.png" alt="Drawing" width="200" height="200" /> <img src="https://github.com/AdeuAndreu/ADHD_Project/blob/master/images/clustering/expB_spectral.png" alt="Drawing" width="200" height="200" /> <img src="https://github.com/AdeuAndreu/ADHD_Project/blob/master/images/clustering/expC_spectral.png" alt="Drawing" width="200" height="200" />

## 3.4. Self Organising Maps 

Self Organised Maps (SOM) is a type of neural network that use competitive learning to represent input data in a different representational space, normally in 2D. It is commonly used for representing data in lower dimensions as well as for clustering problems, and it is different from well known Artificial Neural Networks in the way that the learning stage of the representations is not perform using algorithms such as: back-propagation and gradient descent, but using competitive learning of the activation neurons.
  
Another good reason why SOMS are commonly used in unsupervised clustering problems, is because the activation of the neurons in the learning process take into account the activation of the neighborhood neurons during the learning stage, this means that points of data that are close to each other tend to intrinsically fire the same group of neurons that are close to each other. Thus, preserving a good topological property in the clustering. 

SOM are well known to perform clustering task very accurate providing the capability of carrying out a good clustering for convex data, in contrast to classical methods such as: Kmeans and GMM.  Although, SOM are capable of providing good clustering representations, this representations provide high accuracy only with enough number of neurons for mapping the data. As a consequence, the computations of the SOM can be very expensive when compared with other clustering methods. 

Four our unsupervised learning, we did not hava a huge data set that could have given us a computational draw back. For this reason we could train SOM with a faire among of neurons that provided a good cluster performance similar to the one achieved with the Hierarchical clustering. 


#### Example of SOM Mapping for different number of clusters

This is an example of how SOM carry out the clustering for different values of K in experiment B of our data.  
<img src="https://github.com/AdeuAndreu/ADHD_Project/blob/master/images/UnsupervisedLearning/somAMappingOfTheNet.png" alt="Drawing" width="1000" height="300" />

### Clustering results for A B C

<img src="https://github.com/AdeuAndreu/ADHD_Project/blob/master/images/UnsupervisedLearning/somAPatientsClustering.png" alt="Drawing" width="220" height="220" /> <img src="https://github.com/AdeuAndreu/ADHD_Project/blob/master/images/UnsupervisedLearning/somBPatientsClustering.png" alt="Drawing" width="220" height="220" /> <img src="https://github.com/AdeuAndreu/ADHD_Project/blob/master/images/UnsupervisedLearning/somCPatientsClustering.png" alt="Drawing" width="220" height="220" />

<img src="https://github.com/AdeuAndreu/ADHD_Project/blob/master/images/UnsupervisedLearning/somABarPlot.png" alt="Drawing" width="220" height="220" /> 
<img src="https://github.com/AdeuAndreu/ADHD_Project/blob/master/images/UnsupervisedLearning/SomBBarPlot.png" alt="Drawing" width="220" height="220" /> 
<img src="https://github.com/AdeuAndreu/ADHD_Project/blob/master/images/UnsupervisedLearning/somCBarPlot.png" alt="Drawing" width="220" height="220" />

All the details of this procedure can be found in the following notebook:
<a href="https://github.com/AdeuAndreu/ADHD_Project/blob/master/UnsupervisedLearning/uLearning%20Self%20Organised%20Maps%20SOM.ipynb">Self Organising Maps</a>

## 3.5. Gaussian Mixtures Models 

GMM is a model—based approach in which clustering takes place in the model space, which is representative of the observed patterns by the generative model for each class. The GMM models the data by its generative phenomenon. The metric used in GMM is not Euclidean distance but Mahaianobis distance, which scales the observations to unit variance and zero mean. This distance is the probabilistic distance between a sample observation and a given data point. Therefore, the measure applied for clustering is the likelihood of a point within a given gaussian probability distribution.  It is of great interest to highlight that GMM is widely use in unsupervised clustering for showing great better clustering performance in con comparison with other conventional model—free approaches methods such as: Fuzzy c-means and the already widely known Kmeans. 

The key parameter to achieve most appropriate clustering is the type of gaussian distribution that is used, which in SKLearn are of the following types: Full, Tied, Spherial and Diag.  <a href="http://scikit-learn.org/stable/modules/mixture.html#gmm"> As shown in this examples.</a>

In our case, we performed a grid search that showed the "tied" gaussian to perform best with our data.

### Clustering results with GMM for A B C

<img src="https://github.com/AdeuAndreu/ADHD_Project/blob/master/images/UnsupervisedLearning/gmmAPatientsClustering.png" alt="Drawing" width="220" height="220" /> 
<img src="https://github.com/AdeuAndreu/ADHD_Project/blob/master/images/UnsupervisedLearning/gmmBPatientsClustering.png" alt="Drawing" width="220" height="220" /> <img src="https://github.com/AdeuAndreu/ADHD_Project/blob/master/images/UnsupervisedLearning/gmmCPatietsClustering.png" alt="Drawing" width="220" height="220" />

<img src="https://github.com/AdeuAndreu/ADHD_Project/blob/master/images/UnsupervisedLearning/gmmABarPlot.png" alt="Drawing" width="220" height="220" /> 
<img src="https://github.com/AdeuAndreu/ADHD_Project/blob/master/images/UnsupervisedLearning/gmmBBarPlot.png" alt="Drawing" width="220" height="220" /> 
<img src="https://github.com/AdeuAndreu/ADHD_Project/blob/master/images/UnsupervisedLearning/gmmBBarPlot.png" alt="Drawing" width="220" height="220" />

All the details of this procedure can be found in the following notebook:
<a href="https://github.com/AdeuAndreu/ADHD_Project/blob/master/uLearning_GaussianMixtureModels.ipynb"> Gaussian Mixture Models</a>

More references to this method can be found in <a href="https://books.google.es/books?id=lB7OBQAAQBAJ&pg=PA116&lpg=PA116&dq=gmm+y+fuzzy+kmeans&source=bl&ots=e87GLSECCY&sig=h_MwREROBQ3iTX21lyJxt496qaI&hl=es&sa=X&ved=0ahUKEwibi6qyo-vNAhXKtxQKHaRxBp8Q6AEIMDAC#v=onepage&q=gmm%20y%20fuzzy%20kmeans&f=false"> the book data mining for medical imaging </a>

## 3.6. Summary of Cluster Analysis


After this not-so-short excursion through some clustering methods, the main conclusion is that clustering is subjective because the classification strongly depends on the technique. For example, K-means and GMM methods are by far the fastest ones, while intrinsically tend to look for clusters of similar size, which is an important assumption here. According to the bibliography, Spectral Clustering works well for samples of medium size and a small number of clusters, which is quite appropriate for our dataset, but as occurs with K-means and GMM looks for clusters of even size. Actually, this statement comes to light in the following figure.

<img src="https://github.com/AdeuAndreu/ADHD_Project/blob/master/images/UnsupervisedLearning/somALLpatientsClustering.png" alt="Drawing" width="200" height="200" />
<img src="https://github.com/AdeuAndreu/ADHD_Project/blob/master/images/UnsupervisedLearning/gmmALLpatientsClustering.png" alt="Drawing" width="200" height="200" /> 
<img src="https://github.com/AdeuAndreu/ADHD_Project/blob/master/images/UnsupervisedLearning/kmeansAllpatients.png" alt="Drawing" width="200" height="200/>
<img src="https://github.com/AdeuAndreu/ADHD_Project/blob/master/images/UnsupervisedLearning/hierarchichalAllPatients.png" alt="Drawing" width="200" height="200" />
<img src="https://github.com/AdeuAndreu/ADHD_Project/blob/master/images/UnsupervisedLearning/hierarchichalAllPatients.png" alt="Drawing" width="200" height="200" />
<img src="https://github.com/AdeuAndreu/ADHD_Project/blob/master/images/UnsupervisedLearning/spectralAllPatients.png" alt="Drawing" width="200" height="200" />
<img src="https://github.com/AdeuAndreu/ADHD_Project/blob/master/images/UnsupervisedLearning/barPlots_all_methods.png"/>



For each clustering, this figure exhibits the sum of labels 0 and 1 for the different experiments. In other words, a simple way to observe the ratios between children diagnosed with ADHD and without it. In another direction, it is clear that the hierarchy-based clustering, as well as the SOM, do not have such constraints and classify the data in clusters of difference size.

After this discussion, the reader might think that we are back to square one and ask, "Sorry Mr. Data-Geek, but which one is the best?". If we do not know anything about the data, the answer is as naive as obvious: "All of them, of course". Perhaps the reader does not like it, but there is no such thing as a perfect argument to decide the cluster. However, something has to be done in order to provide labels to the Supervised Learning. Therefore, the class of each sample (0 or 1) is decided according to what is voted by the majority of methods. To put it simple, let us assume that the Hierarchical, Spectral and K-means vote for 1, whereas the GMM and SOM bet at 0, then it is settled by the majority, and is 1. 

This approach mimic the ensemble learning method, which is well known in machine learning as a good generalisation of the classification task.  In unsupervised ensemble learning, one obtains predictions from multiple sources or classifiers, yet without knowing the reliability and expertise of each source, and with no labeled data to assess it. The task is to combine these possibly conflicting predictions as to obtain a good generalisation of the clustering problem.  More robust and sophisticated ensemble learning classifiers take into account probabilistic weight of each classifier as to approximate more accurate classifications. 

Later on, in the last stages of this capstone project, more information has been given to the authors. Apparently, the ratio of children without ADHD is larger than the other group, between two or three times. Consequently, the SOM and the hierarchical clustering might be the perfect choice. In the end, the hierarchical clustering has been chosen for two reasons. On the one hand, because of its tradition in medical and biological sciences. On the other hand, it allows to observe at first glance the similarity between patients and how they are being grouped sequentially. Summing up, the results from the hierarchical clustering are used for the Visualizations (Section 4) and the decision of the majority voting for the labels in the Supervised Learning (Section 5).

# 4. After clustering Visualization
Once the clustering is done, it's interesting to visualize differences between ADHD and healthy labeled subjects using several indicators that are explained bellow. Keeping in mind that medical diagnosis of the different subjects is totally unknown for this project, this visualization will help to evaluate if the clustering results are consistent with what has been mentioned in the previous literature. In this section, just for simplicity we are going to use the labels provided by the hierarchical clustering in order to see if the results obtained for the two subgroups matched with the expected results of ADHD patients or healthy subjects.

## 4.1. Difference per electrode and band
An interesting fact that can be visualized is which differences between features values for healthy and ADHD patients are more significant. For this aim two indices have been plot. The first one shows the absolute normalized power differences between both subsets and gives a first and easy clue to decide which bands and electrode lead to a greater disparity. The second one shows such variability in detail plotting the relative percentage differences.
### 4.1.2 The absolute normalized differences 
The following figures shows the mean absolute difference between values of each patient's set, thus the size of each band depends on the value of such index - the greater the value is the bigger the feature point would be plot.

For experiments A and B the greatest differences can be seen in bands _Theta2+Alpha1_, _Gamma_ and _Beta Global_ for electrodes every electrode. Even more for the experiment B, _Theta_ does not show significant differences between the two clusters. 

<img src="https://github.com/AdeuAndreu/ADHD_Project/blob/master/images/brain/diffAyB.png" alt="Drawing" />

In the other hand, _Gamma_ is the band with bigger differences and _Theta_ doesn't show contrast between patients in experiment C.

<img src="https://github.com/AdeuAndreu/ADHD_Project/blob/master/images/brain/diffLabels_expC.png" alt="Drawing" align="middle"/>

### 4.1.2. The relative percentage differences
In the next figure we present the relative percentage difference, increase(positive values) or decrease (negative values) percentage, of ADHD subjects with respect to healthy subjects, red or blue respectively, for all the bands and for each electrode signaled by black dot.

<img src="https://github.com/AdeuAndreu/ADHD_Project/blob/master/images/visualization/Figure10_MeanBandDifferencePercentage.png"/>

For the A and B  experiments similar behavior is  exposed: the biggest  proportional increase for ADHD subjects is presented  for _Theta2+Alpha1_ and the biggest decrease is exhibited for the _Beta_Alta_ and _Gamma_ bands. This result goes in line with the previous literature in where ADHD is most consistently associated with increased frontocentral _theta_ band activity and increased _theta_ to _beta_ (θ/β) power ratio. Unexpectedly,  in the experiment C we have  a completely opposite proportional effect: the _Theta2+Alpha1_  and _Alpha_ decrease  and _Beta_Alta_ and _Gamma_ increase. This effect could be due to an error in the analysis or in the clustering (the ground truth of the clustering was unknown), or might be a result generated by the task conditions; however we didn’t find any previous study validating this effect.

Accordingly, the same analysis done for the power ratio show an increase for most of the electrodes  for A and B experiments and a decrease for the experiment C. The more relevant increase or decrease happens in the F3, C3 and Cz electrodes. This last electrode has been typically used in the previous literature's diagnosis experiments, because as we  previously mentioned the biggest change in the power happens in frontocentral area.

<img src="https://github.com/AdeuAndreu/ADHD_Project/blob/master/images/visualization/Figure11_MeanBandRatioDifferencePercentage.png"/>
For summary of all previous figures showing the relative percentage difference we have created a summary figure that just shows in a simpler way the same results.
<img src="https://github.com/AdeuAndreu/ADHD_Project/blob/master/images/visualization/Figure12_MeanBandDifferencePercentageAllExp2D.png"/>

For detailed procedure look at the notebook [Visualization Pre and Post clustering](https://github.com/AdeuAndreu/ADHD_Project/blob/master/VisualizationPre%26Post.ipynb) 

## 4.2. Graph Pearson Correlations

The behavior of the correlations between ADHD and no-ADHD patients has been studied separately first, and then contrasted in an attempt to observe relevant differences. With this aim in mind, graph plots have been used. The nodes of these graphs are all the combinations between electrodes and bands and the edges are coloured according to their Pearson correlation coefficient. In addition, in order to perform a proper comparison between both labelled patients, a third graph for each experiment is plotted using the absolute difference between correlations for each set. 

Next figures represent this index for all possible correlations in the left and just the ones greater than 0.8 (absolute value) in the right so patters can be found easily. For all three experiments it's pretty clear that patients and control subjects have different correlation patterns

#### Experiment A
<img src="https://github.com/AdeuAndreu/ADHD_Project/blob/master/images/graphs/graphExpA.png" />
#### Experiment B
<img src="https://github.com/AdeuAndreu/ADHD_Project/blob/master/images/graphs/graphExpB.png"/>
#### Experiment C
<img src="https://github.com/AdeuAndreu/ADHD_Project/blob/master/images/graphs/graphExpC.png" alt="Drawing" />

### 4.2.1. Connectivity absolute differences
Another index that can determine how different are correlation patterns and where are the differences between each case is the connectivity of the previous correlation graph. Each node of the graph has a connectivity index associated that measures how "_important_" is that node in terms of the correlation level that has with the other nodes: the greater the Pearson correlation in absolute terms between a node and the others the greater their connectivity is. Like when computing differences in the features values (section 4.1), the absolute differences are first computed for a general idea where to look for, and then differences are plot for each electrode or case.
<img src="https://github.com/AdeuAndreu/ADHD_Project/blob/master/images/brain/connectivityDiff_All.png" alt="Drawing" />

So far, as seen in previous figures, depending on the experiment and subject bands have different behaviours. For instance, while experiment A (most left picture above) shows differences mainly in C3, Fz - Gamma and F3, Cz, C4 - Alpha, experiment C still has differences in same electrodes for band alpha but in addition one can see that F3 - Theta2+Alpha1, F4 - Theta, C4 - Gamma and C4-Beta Global are the ones leading to the greatest connectivity difference between healthy and sick patients. For experiment C greatest differences are in C3, F4 - Beta Global and Fz, Cz, C3 and C4 - Gamma. Also, for experiments A and C the band Theta does not show significant differences in any electrode. As an example , in the following figure the connectivity maps for the _Theta_ and _Beta_Global_ bands for the tho subset of sujects are shown:

<img src="https://github.com/AdeuAndreu/ADHD_Project/blob/master/images/visualization/Figure14_ConectivityExpBTheta%26BethaGlobal.png" alt="Drawing" /> 

All the details of section 4 can be found in the following notebooks:
<a href="https://github.com/AdeuAndreu/ADHD_Project/blob/master/Visualization_clusters.ipynb">Visualization after clustering Notebook I (head plots and graphs)</a> and [Visualization Pre and Post clustering](https://github.com/AdeuAndreu/ADHD_Project/blob/master/VisualizationPre%26Post.ipynb)

# 5. Supervised learning

After performing several unsupervised methods (see section 3) in order to gather knowledge of the possible classification of subjects between ADHD and healthy patients, we carried out the training of a supervised learning algorithm. Our main motivation was to provide a predictive model of ADHD patients that could possibly be tested as a case study.  An additional motivation was to shed light to the finding of the most relevant features for detecting Biomarkers of the ADHD disease and to support the findings in the correlations of our data analysis. Although our supervised learning does not have well known target labels and it takes into account the output labels from our unsupervised methods (see section 3.6), it brings out an approach to identify most relevant features as well as a methodology to score the value of our unsupervised clustering within the context of our ADHD study. Contrary to the visualization results shown above in section 4, the support feature importance of our classifier did not provide clear evidence of the relevance of one particular feature, and we have not found conclusive results in this direction.

## 5.1 Random Forest
A Random Forest consists of a collection or ensemble of simple tree predictors, each capable of producing a response when presented with a set of predictor values. For classification problems, this response takes the form of a class membership, which associates, or classifies, a set of independent predictor values with one of the categories present in the dependent variable. Alternatively, for regression problems, the tree response is an estimate of the dependent variable given the predictors. The Random Forest algorithm was developed by Breiman.

A Random Forest consists of an arbitrary number of simple trees, which are used to determine the final outcome.  For classification problems, the ensemble of simple trees vote for the most popular class. In the regression problem, their responses are averaged to obtain an estimate of the dependent variable. Using tree ensembles can lead to significant improvement in prediction accuracy (i.e., better ability to predict new data cases).

We have performed Random Forest regression using all the available features for each subject measured during experiment B. We have used as classification label the results of the Hierarchical Clustering showed in section 3.2 above. This choice has been made based on our knowledge on the overall uneven distribution of ADHD and healthy patients. 

Results for the learning curve for the supervised learning are shown in the figure below. As expected, both training and cross validation scores are quite high for this method.
<img src="https://github.com/AdeuAndreu/ADHD_Project/blob/master/images/supervisedlearning/B-experiment-HIE/Learning%20curve%20Random%20Forest-ExpB.png">

In order to evaluate the accuracy of the Random Forest learning algorithm we have calculated the k-folds cross-validation, which consists on partitioning the data sample into n_folds complementary subsets. We have analysed the variation of the accuracy, f1-score, precision and recall as a function of the number of subsets n_folds.
<img src="https://github.com/AdeuAndreu/ADHD_Project/blob/master/images/supervisedlearning/B-experiment-HIE/kfolds-RandomForestExpB.png">

Precision is calculated using : True Positives/(True Positives + False Positives), this measure reflects how relevant is the classifier to correctly classify a random input.

Recall is calculated using : True Positives/(True Positives + False Negatives), this measure tells how complete is the classifier to correctly classify a randomly selected input. Another interpretation for precision and recall is as follows. Precision is the average probability of relevant classification. Recall is the average probability of complete classification.  

F1-measure is a measure that combines precision and recall is the harmonic mean of precision and recall, the traditional F-measure or balanced F-score: 2*Precision*Recall/Precision + Recall.  The F1-measure is of interest because it provides a metric that weights the precision and the recall of the classifier and so it provides an overall relevant score for relevance and completeness.

The following figure shows one particular realization of the Random Forest supervised learning algortihm. On the right-hand panel we show the main PCA projections of the subject data classified as ADHD and non-ADHD with the hierarchical clustering results.  Darker and thinner dots represent training and test subjects of the learning algorithm respectively. Left hand panel shows results of the supervised learning algorithm on the test subjects. Black crosses represent subjects with erroneous predictions. 

<img src="https://github.com/AdeuAndreu/ADHD_Project/blob/master/images/supervisedlearning/B-experiment-HIE/RandomForest-ExpB.png">


## 5.2 Support Vector Machines
SVM are supervised learning models with associated learning algorithms that analyze data used for classification and regression analysis. Given a set of training examples, each marked for belonging to one of two categories, an SVM training algorithm builds a model that assigns new examples into one category or the other, making it a non-probabilistic binary linear classifier. An SVM model is a representation of the examples as points in space, mapped so that the examples of the separate categories are divided by a clear gap that is as wide as possible. New examples are then mapped into that same space and predicted to belong to a category based on which side of the gap they fall on.

SVMs are of special interest in clustering problems because they maximize the margin around the separating hyperplane.  This means that in contrast to other supervised methods, SVMs find the linear function or hyper plane that best separate the training data. In fact, the decision function of the SVMs is fully specified by a subset of training samples, the support vectors.

The learning curve and the k-folds cross-validation for the SVC linear method have been calculated. A particular realization of the SVC algorithm, shown below, shows similar F1-score as for the Random Forest method. 

<img src="https://github.com/AdeuAndreu/ADHD_Project/blob/master/images/supervisedlearning/B-experiment-HIE/Learning%20curve%20SVC%20Linear-Exp%20B.png" alt="Drawing" width="300"/>
<img src="https://github.com/AdeuAndreu/ADHD_Project/blob/master/images/supervisedlearning/B-experiment-HIE/SVCLinear-ExpB.png" alt="Drawing" width="300"/>


The procedure for our supervised learning can be found in the following Notebook <a href="https://github.com/AdeuAndreu/ADHD_Project/blob/master/SupervisedLearning/Supervised_Learning_AD_plots-V3.ipynb">Supervised_Learning_AD_plots-V3</a>

# 6. Conclusions

We have performed a blind analysis of EEG data in order to determine whether data analysis techniques can help to provide increasing understanding of ADHD diagnosis. Our data consisted of EEG signal power measurements from 8 different electrodes located in different cortical areas averaged at 7 different frequency ranges, measured for 335 subjects (ADHD diagnosed and non-ADHD) in 3 different experiments classified as A, B  and C. In addition band power ratio and temporal dependency of the epochs were provided. The main results of our data analysis include:
* 2D visualization of the features have helped us distinguish between experiments and to assign A, B, C labels onto the tasks performed in each of them. 
* We have performed several different clusterization methods to distinguish between healthy and ADHD subjects, and compared metrics and distributions. Taking into account the known distribution between healthy and ADHD subjects, we have chosen the labels of the one with highest imbalance between classes.
* Training of supervised learning models using labels from supervised classification has been performed as a case study.
* Visualization of the relative differences between healthy/ ADHD show that the more significative changes happen in the bands theta and beta and power ratio shows that the relevant electrodes are C4,Cz,C3 .
* Pearson Correlation in Graphs show significant differences between healthy/ADHD

In summary, EEG signal characterization for ADHD diagnosis has been achieved.
***

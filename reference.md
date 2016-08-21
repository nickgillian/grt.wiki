#Gesture Recognition Toolkit

You can find the doxygen generated documentation for the GRT [here](http://www.nickgillian.com/archive/wiki/grt/doxygen). The links below provide a higher level description of the core classes in the GRT, including an overview of what the classes do, how they do it, the main advantages and disadvantages of using that class over a similar class, and some example code to demonstrate how to use the class.

##Graphical User Interface
* [GUI](http://www.nickgillian.com/wiki/pmwiki.php/GRT/GUI)

##Data Structures
* [[Vector|vector]]
* [[Matrix|matrix]]
* [[VectorFloat|vector_float]]
* [[MatrixFloat|matrix_float]]
* [[ClassificationData|classification_data]]
* [[TimeSeriesClassificationData|timeseries_classification_data]]
* [[TimeSeriesClassificationDataStream|timeseries_classification_data_stream]]
* [[RegressionData|regression_data]]
* [[UnlabelledData|unlabelled_data]]

###Classifiers
* [[Adaboost|adaboost]]
* [[Adaptive Naive Bayes Classifier (ANBC)|anbc]]
* [[Bootstrap Aggregator (BAG)|bag]]
* [[Decision Tree|decision_tree]]
* [[Dynamic Time Warping (DTW)|dtw]]
* [[Gaussian Mixture Models (GMM)|gmm]]
* [[Hidden Markov Models (HMM Discrete)|hmm_discrete]]
* [[Hidden Markov Models (HMM Continuous)|hmm_continuous]]
* [[K-Nearest Neighbors (KNN)|knn]]
* [[MinDist| mindist]]
* [[Random Forests | random_forests]]
* [[Support Vector Machine (SVM)|svm]]
* [[Softmax|softmax]]

###Regressifiers
* [[Linear Regression|linear_regression]]
* [[Logistic Regression| logistic_regression]]
* [[MLP|mlp]]
* [[Multidimensional Regression|md_regression]]

###Feature Extraction
* [[FFT|fft]]
* [[FFT Features|fft_features]]
* [[KMeans Quantizer|kmeans_quantizer]]
* [[Movement Index|movement_index]]
* [[Movement Trajectory Features|movement_trajectory]]
* [[PCA|pca]]
* [[Zero Crossing Counter|zero_crossing_counter]]

###Pre Processing
* [[Moving Average Filter|moving_average_filter]]
* [[Double Moving Average Filter|double_moving_average_filter]]
* [[Low Pass Filter|low_pass_filter]]
* [[High Pass Filter|high_pass_filter]]
* [[Derivative|derivative]]
* [[Dead Zone |dead_zone]]
* [[Savitzky-Golay Filter|savitzky_golay_filter]]

###Post Processing
* [[Class Label Filter|class_label_filter]]
* [[Class Label Change Filter|class_label_change_filter]]
* [[Class Label Timeout Filter|class_label_timeout_filter]]
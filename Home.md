<html>
<a id="top"></a>
<body>

<a name="h_python">

# Python:

* Python Weekly: A weekly newsletter featuring the latest Python news, articles, and resources.
* Real Python: A website with a variety of Python tutorials, articles, and courses for all levels of experience.
* PyCoder's Weekly: A weekly Python newsletter featuring the latest Python news, articles, and tutorials.
* Python.org: The official website for the Python programming language, featuring documentation, tutorials, and community resources.
* Python for Data Science Handbook: A free online book by Jake VanderPlas that provides an introduction to Python for data science.

</a>

<a name="R_python">

# R:

* R Weekly: A weekly newsletter featuring the latest R news, articles, and resources.
* R-bloggers: A website with a variety of R tutorials, articles, and courses for all levels of experience.
* RStudio Community: An online community of R users and developers, featuring forums, articles, and tutorials.
* CRAN: The official repository of R packages, featuring documentation, tutorials, and community resources.
* Advanced R: A free online book by Hadley Wickham that provides an advanced introduction to R programming.
* In addition to these resources, following relevant social media accounts, joining relevant forums or groups, and attending relevant conferences or events can also be helpful in staying up-to-date with the latest developments and resources in Python and R programming.

## R free books
* R for Data Science - This is a popular book by Hadley Wickham and Garrett Grolemund that provides an introduction to data science using R.
* Advanced R - This book by Hadley Wickham provides a more in-depth exploration of R programming, including object-oriented programming, functional programming, and performance tuning.
* ggplot2: Elegant Graphics for Data Analysis - This book by Hadley Wickham provides a comprehensive guide to creating graphics with ggplot2, a popular plotting package in R.
* Data Science with R - This book by Jeffrey Stanton provides an introduction to data science using R, with a focus on statistical analysis and machine learning.
* The R Inferno - This book by Patrick Burns provides a humorous and informative guide to the quirks and pitfalls of R programming.
* An Introduction to Statistical Learning with Applications in R - This book by Gareth James, Daniela Witten, Trevor Hastie, and Robert Tibshirani provides an introduction to statistical learning, with examples and exercises in R.
* Efficient Data Manipulation with R - This book by Matt Dowle provides a guide to manipulating large data sets in R, with a focus on the data.table package.
* Forecasting: Principles and Practice - This book by Rob J Hyndman and George Athanasopoulos provides an introduction to time series forecasting using R.
* Introduction to Probability and Statistics Using R - This book by G. Jay Kerns provides an introduction to probability and statistics, with examples and exercises in R.
* Applied Spatial Data Analysis with R - This book by Roger Bivand, Edzer Pebesma, and Virgilio Gómez-Rubio provides an introduction to spatial data analysis, with examples and exercises in R.
</a>

<a href="#top" style="position: fixed; bottom: 20px; right: 20px; padding: 10px; background-color: #333; color: #fff; text-decoration: none; display: none;">Back to Top</a>

<a name="h_Rshiny">

## How to organize R shiny app (modularized)

* In order to organize an R Shiny application, you can follow some best practices that can help to improve the user experience and make the application more maintainable. Here are some suggestions:

* Use a modular design approach: Organize the application into smaller, reusable components (modules) that perform specific tasks. This can help to simplify the code and make it easier to maintain and update.

* Separate the UI and server logic: Divide the application into two parts, the user interface (UI) and the server logic. This can help to keep the code organized and easier to understand.

* Use a consistent style: Use a consistent naming convention and coding style throughout the application. This can make the code more readable and easier to navigate.

* Document the code: Include comments and documentation throughout the code to explain what each part does and how it works. This can make it easier for others to understand and maintain the code.

* Use version control: Use a version control system (such as Git) to track changes to the code over time. This can help to avoid conflicts and make it easier to roll back changes if necessary.

* Test the application: Write unit tests and integration tests to ensure that the application works as intended. This can help to catch bugs and errors early in the development process.

* Regarding the organization of the code itself, here are some tips:

* Use a consistent folder structure: Organize the application into folders that represent different parts of the application, such as UI, server, data, and tests.

* Use descriptive file names: Give each file a descriptive name that reflects its purpose and content.

* Use functions and classes: Use functions and classes to group related code and perform specific tasks. This can help to keep the code organized and easier to understand.

* Use comments and documentation: Include comments and documentation throughout the code to explain what each part does and how it works. This can make it easier for others to understand and maintain the code.
</a>

<a href="#top" style="position: fixed; bottom: 20px; right: 20px; padding: 10px; background-color: #333; color: #fff; text-decoration: none; display: none;">Back to Top</a>

<a name="h_Rtest">

## R test - unit, integration, CI/CD

* Unit tests and integration tests are essential for ensuring the quality of your R Shiny application. Here are some steps you can follow to write and run tests for your app:

* Identify the critical functions and components of your app that require testing. This might include server functions, reactive expressions, and UI components.

* Write unit tests for each function and component. Unit tests should be small, focused tests that validate the behavior of a single function or component. You can use the testthat package in R to write unit tests.

* Write integration tests to validate the behavior of your app as a whole. Integration tests should cover the main use cases of your app and ensure that all components are working together correctly. You can use the shinytest package in R to write integration tests.

* Set up a continuous integration (CI) system to run your tests automatically whenever changes are made to your app. You can use tools like Travis CI or CircleCI to automate your testing process.

* Review the test results and fix any errors or failures that are identified. Be sure to rerun your tests after making changes to ensure that your app continues to work as expected.

### GPT Search 
* Python integration test and CI/CD  with real code example in Mac System
* connecting Github and VS Code Python code
* How to create a requirements.txt file in the project directory listing the necessary dependencies above described?
* How to setup macOS runner
* Self-hosted runner runs-on: self-hosted
</a>

<a href="#top" style="position: fixed; bottom: 20px; right: 20px; padding: 10px; background-color: #333; color: #fff; text-decoration: none; display: none;">Back to Top</a>

<a name="h_Rclass">

## R Class

* In R, you can use defined class types to define your own objects with specific attributes and methods. Here are some examples of when you might want to use defined class types:

* When you want to create complex data structures that are not easily represented as lists or data frames.
* When you want to enforce specific behaviors or constraints on an object.
* When you want to reuse code by defining functions that can be applied to different object types.
* When you want to encapsulate data and functionality into a single object.
* Some examples of defined class types in R include S3, S4, and reference classes. The choice of which class type to use depends on your specific needs and preferences.

* S3 classes are the simplest and most widely used class type in R. They are easy to define and use, and are often used to create objects with specific attributes that are easily manipulated using built-in R functions.

* S4 classes are more complex than S3 classes, and are typically used for more complicated objects that require stricter type checking and validation.

* Reference classes are the most advanced class type in R, and are typically used for creating complex objects with complex functionality and behaviors. They are similar to traditional object-oriented programming languages, and are often used in large-scale software development projects.

* In general, the decision of when to use functions vs classes in R depends on the complexity of your data and the functionality you want to build. For simpler tasks, functions may be sufficient. However, for more complex tasks that require data encapsulation and/or multiple related methods, classes may be a better option.

</a>

<a href="#top" style="position: fixed; bottom: 20px; right: 20px; padding: 10px; background-color: #333; color: #fff; text-decoration: none; display: none;">Back to Top</a>

<a name="h_ML"> 

# Machine Learning

Here are some daily machine learning resources you can follow:

* Machine Learning Mastery: A website that offers a variety of machine learning tutorials, courses, and resources for all levels of experience.
* Kaggle: A platform for machine learning competitions, datasets, and community forums.
* Towards Data Science: A platform for data science articles, tutorials, and community discussions.
* AI Weekly: A weekly newsletter featuring the latest artificial intelligence news, articles, and resources.
* Google AI Blog: A blog featuring the latest machine learning research and updates from Google.
* Additionally, following relevant social media accounts, joining relevant forums or groups, and attending relevant conferences or events can also be helpful in staying up-to-date with the latest developments and resources in machine learning. 
* Some relevant accounts to follow on social media include:

* @kdnuggets on Twitter
* @machinelearnflx on Twitter
* @DeepMindAI on Twitter
* @facebookai on Twitter
* @OpenAI on Twitter

Attending conferences and events like the NeurIPS, ICML, and MLconf can also be valuable in staying up-to-date with the latest research and trends in machine learning.
</a>

<a name="h_MLTheory">

## Mathematics and Statistics theories of ML

an overview of the mathematics and statistical theories that underpin various machine learning algorithms:

1. Linear Regression:

> * Mathematics: Linear algebra, matrix operations, optimization techniques (e.g., least squares).
> * Statistics: Ordinary least squares, hypothesis testing, confidence intervals.

2. Logistic Regression:

> * Mathematics: Similar to linear regression, but with a logistic or sigmoid activation function.
> * Statistics: Maximum likelihood estimation, odds ratios, logistic distribution.

3. Decision Trees:

> * Mathematics: Information theory, entropy, conditional probability, tree data structures.
> * Statistics: Gini impurity, information gain, chi-square test.

4. Random Forests:

> * Mathematics: Ensemble learning, averaging predictions from multiple decision trees.
> * Statistics: Bootstrap aggregating (bagging), random subspace method.

5. Support Vector Machines (SVM):

> * Mathematics: Linear algebra, convex optimization, kernel methods.
> * Statistics: Structural risk minimization, maximum margin, support vectors.

6. Naive Bayes:

> * Mathematics: Bayes' theorem, conditional probability, independence assumption.
> * Statistics: Probability theory, likelihood estimation, naive assumption.

7. K-Nearest Neighbors (KNN):

> * Mathematics: Distance metrics (e.g., Euclidean distance), k-d trees.
> * Statistics: Nearest neighbor search, majority voting, distance-based classifiers.

8. Neural Networks (including CNN and RNN):

> * Mathematics: Linear algebra, calculus, activation functions, backpropagation.
> * Statistics: Gradient descent, optimization algorithms, regularization techniques.

9. Clustering Algorithms:

> * Mathematics: Distance metrics, similarity measures, partitioning algorithms (e.g., K-means), density estimation.
> * Statistics: Clustering evaluation metrics (e.g., silhouette coefficient), clustering validity indices.

10. Reinforcement Learning:

> * Mathematics: Markov decision processes, dynamic programming, Bellman equations.
> * Statistics: Exploration-exploitation trade-off, value iteration, policy iteration.

In addition to these core theories, machine learning algorithms often rely on concepts from probability theory, statistical inference, hypothesis testing, and optimization. Understanding these mathematical and statistical foundations can help in developing a deeper understanding of the algorithms, their behavior, and their limitations.

It's worth noting that while a good grasp of these theories is valuable, many machine learning libraries and frameworks provide high-level implementations that abstract away the underlying mathematical details. Nonetheless, a solid understanding of the theories can assist in troubleshooting, algorithm selection, and customization for specific use cases.

</a>

<a href="#top" style="position: fixed; bottom: 20px; right: 20px; padding: 10px; background-color: #333; color: #fff; text-decoration: none; display: none;">Back to Top</a>

<a name="h_MLMathFormula">

## Mathematics formulas of ML algorithm

some mathematical formulas that are commonly associated with each machine learning algorithm:

1. Linear Regression:

* > Model: y = β₀ + β₁x₁ + β₂x₂ + ... + βₚxₚ
* > Cost Function (Ordinary Least Squares): J(β) = (1/2m) ∑(yᵢ - ŷᵢ)²

2. Logistic Regression:

* > Model: p = 1 / (1 + e^-(β₀ + β₁x₁ + β₂x₂ + ... + βₚxₚ))
* > Cost Function (Log Loss): J(β) = -(1/m) ∑[yᵢlog(ŷᵢ) + (1 - yᵢ)log(1 - ŷᵢ)]

3. Decision Trees:

* > Entropy: H(S) = -∑(pᵢlog₂(pᵢ))
* > Information Gain: IG(S, A) = H(S) - ∑((|Sᵥ|/|S|)H(Sᵥ))

4. Random Forests:

* > Ensemble Learning: ŷ = mode(ŷ₁, ŷ₂, ..., ŷₙ)

5. Support Vector Machines (SVM):

* > Decision Boundary: wᵀx + b = 0
* > Margin: 2/‖w‖

6. Naive Bayes:

* > Naive Bayes Rule: P(y|X) = (P(X|y)P(y)) / P(X)

7. K-Nearest Neighbors (KNN):

* > Distance Metric: d(x, xᵢ) = √(∑(xⱼ - xᵢⱼ)²)

8. Neural Networks:

* > Forward Propagation: a = σ(Wx + b)
* > Backpropagation (Gradient Descent): ΔW = α∂J/∂W, Δb = α∂J/∂b

9. Clustering Algorithms:

* > K-Means: J = ∑‖x - μᵢ‖²
* > DBSCAN: Core points, Border points, Noise points

10. Reinforcement Learning:

* > Value Iteration: V(s) = maxᵢ(R(s, a) + γ∑P(s' | s, a)V(s'))
* > Q-Learning: Q(s, a) ← (1 - α)Q(s, a) + α(R(s, a) + γmaxᵢQ(s', a'))

These formulas represent key concepts or calculations associated with each algorithm. They involve mathematical notation, such as summation (∑), logarithms (log), exponential (e), and vectors/parameters (β, w, b, x). Understanding these mathematical formulas helps in comprehending the underlying principles and algorithms employed in machine learning.

It's important to note that these formulas provide a general overview, and there may be additional variations or extensions of the formulas depending on specific implementations or modifications to the algorithms.

</a>

<a href="#top" style="position: fixed; bottom: 20px; right: 20px; padding: 10px; background-color: #333; color: #fff; text-decoration: none; display: none;">Back to Top</a>

<a name="h_MLMathStatsFormula">

## Math and Statistics formulas of ML

some mathematics and statistics formulas related to the theories underlying each machine learning algorithm:

1. Linear Regression:

* Mathematics: β = (XᵀX)⁻¹Xᵀy (Closed-form solution)
* Statistics: Standard error, t-statistics, p-values for coefficients

2. Logistic Regression:

* Mathematics: β = argmax(log-likelihood) (Maximum likelihood estimation)
* Statistics: Odds ratios, Wald test, likelihood ratio test

3. Decision Trees:

* Mathematics: Information gain, Gini impurity calculation
* Statistics: Chi-square test, p-values for split evaluation

4. Random Forests:

* Mathematics: Ensemble averaging of decision trees

5. Support Vector Machines (SVM):

* Mathematics: Convex optimization problem, Lagrange multipliers
* Statistics: Margin, support vectors, kernel functions

6. Naive Bayes:

* Mathematics: Bayes' theorem, conditional probability
* Statistics: Prior probabilities, posterior probabilities

7. K-Nearest Neighbors (KNN):

* Mathematics: Distance metrics (e.g., Euclidean distance, Manhattan distance)

8. Neural Networks:

* Mathematics: Forward propagation, activation functions (e.g., sigmoid, ReLU)
* Statistics: Backpropagation, gradient descent, weight initialization

9. Clustering Algorithms:

* Mathematics: Distance metrics (e.g., Euclidean distance), centroid calculation
* Statistics: Cluster evaluation metrics (e.g., silhouette coefficient, Dunn index)

10. Reinforcement Learning:

* Mathematics: Markov decision processes, Bellman equations
* Statistics: Value iteration, Q-learning, policy evaluation

These formulas represent the underlying mathematical and statistical concepts used in each machine learning algorithm. They involve various mathematical operations, optimization techniques, probability calculations, and statistical tests. Understanding these formulas helps in grasping the theoretical foundations and computational principles of each algorithm.

It's worth noting that the specific formulas and equations can vary depending on the specific variations or modifications of the algorithms, as well as the problem at hand.

</a>

<a href="#top" style="position: fixed; bottom: 20px; right: 20px; padding: 10px; background-color: #333; color: #fff; text-decoration: none; display: none;">Back to Top</a>

<a name="h_AIMLAlgApp">

## AI/ML algorithm and application

AI (Artificial Intelligence) and machine learning algorithms have revolutionized various fields by enabling automated data analysis, pattern recognition, and decision-making. Here are some common machine learning algorithms and their applications:

* Linear Regression: Used for predicting continuous numeric values based on input features. Applications include sales forecasting, housing price prediction, and demand estimation.

* Logistic Regression: Used for binary classification problems. Applications include spam detection, disease diagnosis, and sentiment analysis.

* Decision Trees: Used for classification and regression tasks. Decision trees are interpretable and can handle both categorical and numerical data. Applications include customer segmentation, credit risk assessment, and recommendation systems.

* Random Forests: An ensemble method that combines multiple decision trees to improve performance and reduce overfitting. Applications include fraud detection, stock market prediction, and image recognition.

* Support Vector Machines (SVM): Effective for both classification and regression tasks. SVMs work well with complex, high-dimensional data. Applications include text classification, image recognition, and bioinformatics.

* Naive Bayes: Based on Bayes' theorem, this algorithm is often used for text classification and spam filtering. Applications include document classification, sentiment analysis, and email filtering.

* K-Nearest Neighbors (KNN): Used for classification and regression tasks, KNN finds the k nearest data points to a given sample and makes predictions based on their labels. Applications include recommender systems, image recognition, and anomaly detection.

* Neural Networks: Modeled after the human brain, neural networks are versatile and powerful algorithms used for various tasks such as image recognition, natural language processing, speech recognition, and autonomous driving.

* Clustering Algorithms: These algorithms group similar data points together based on similarity measures. Applications include customer segmentation, image segmentation, and anomaly detection. Examples include K-means, DBSCAN, and hierarchical clustering.

* Reinforcement Learning: This algorithm learns by interacting with an environment and receiving feedback in the form of rewards or penalties. Applications include robotics, game playing, and autonomous systems.

These are just a few examples of machine learning algorithms, and there are many more available depending on the specific task and data characteristics. It's important to choose the appropriate algorithm based on the problem domain, dataset size, complexity, and available resources.

Additionally, AI and machine learning find applications in diverse fields such as healthcare, finance, e-commerce, cybersecurity, manufacturing, and more. The ability of machine learning algorithms to extract patterns, make predictions, and **automate decision-making processes** has transformed industries and continues to drive innovation.

</a>

<a href="#top" style="position: fixed; bottom: 20px; right: 20px; padding: 10px; background-color: #333; color: #fff; text-decoration: none; display: none;">Back to Top</a>

<a name="h_AIML_application">

## AI and Machine Learning Application

Applying and developing artificial intelligence and machine learning (**AI/ML**) approaches on **pharmaceutical research datasets** can offer valuable insights and facilitate **drug discovery and development** processes. Here are some commonly used AI/ML techniques and their applications in the context of pharmaceutical research datasets:

* **Classification**: Classification algorithms can be used to predict categorical outcomes or group samples based on their characteristics. For example, you can use classification models to predict compound activity (e.g., active or inactive), therapeutic class, or toxicity based on various features and descriptors of the compounds.

* **Clustering**: Clustering algorithms can identify groups or patterns within datasets without predefined labels. In pharmaceutical research, clustering can be applied to group compounds with similar properties or identify distinct clusters of patients based on molecular or clinical features.

* Machine Learning: **Machine learning algorithms**, such as random forests, support vector machines (SVM), or gradient boosting, can be employed for tasks such as **feature selection, regression, and prediction**. These algorithms can help build predictive models based on input features and target variables, enabling tasks such as **compound potency prediction or property estimation**.

* Deep Learning: **Deep learning techniques**, including convolutional neural networks (CNNs) and recurrent neural networks (RNNs), have gained popularity in pharmaceutical research. They can be utilized for tasks such as **image analysis, molecular structure prediction**, and **text mining from scientific literature**.

* ?Feature Engineering: Feature engineering involves extracting meaningful and informative features from raw data. In pharmaceutical research, it may involve transforming molecular structures into relevant descriptors or extracting relevant features from text data, such as identifying drug-drug interactions from biomedical literature.

* **Dimensionality Reduction**: Techniques like principal component analysis (PCA) or t-distributed stochastic neighbor embedding (t-SNE) can help reduce the dimensionality of high-dimensional datasets, enabling **visualization and interpretation **of complex data patterns.

* Model Interpretation: Interpretable machine learning methods, such as decision trees or rule-based models, can provide insights into the underlying relationships and decision-making processes of the models. This is particularly important in pharmaceutical research to gain trust, understand feature importance, and comply with regulatory requirements.

* To apply and develop AI/ML approaches on pharmaceutical research datasets, it is essential to have a strong understanding of the data, domain knowledge, and appropriate evaluation metrics. Additionally, keeping up with the latest advancements and research in AI/ML methods for pharmaceutical applications can help in selecting appropriate techniques and achieving meaningful results.
</a>

<a href="#top" style="position: fixed; bottom: 20px; right: 20px; padding: 10px; background-color: #333; color: #fff; text-decoration: none; display: none;">Back to Top</a>


<a name="h_HFace">

# **Hugging Face AI**

  1. **Computer Vision**

     *  Depth Estimation
     *  Image classification
     *  Object detection
     *  Image segmentation
     *  Image to image
     *  Unconditional Image generation
     *  Video classification
     *  Zero-shot image classification

  2. **NLP**

     *  [Transformers](https://huggingface.co/transformers/v2.11.0/index.html)

         - Transformers (formerly known as pytorch-transformers and pytorch-pretrained-bert) provides general-purpose architectures (BERT, GPT-2, RoBERTa, XLM, DistilBert, XLNet…) for **Natural Language Understanding** (NLU) and **Natural Language Generation** (NLG) with over 32+ pretrained models in 100+ languages and deep interoperability between TensorFlow 2.0 and PyTorch.

     *  Text classification
     *  Token classification
     *  Table question answering
     *  Question answering
     *  Zero-shot classification
     *  Translation
     *  Summarization
     *  Conversational
     *  Text Generation
     *  Text2Text generation
     *  Fill-mask
     *  Sentence Similarity



  3. **Audio**

     *  Text-to-speech
     *  Automatic speech recognition
     *  Audio to audio
     *  Audio classification
     *  Voice Activity Detection

  4. **Tabular**

     *  Tabular classification
     *  Tabular regression

  5. **Reinforcement Learning** (including Robotics)

     *  Reinforcement learning
     *  Robotics

  6. **Multimodal**

     *  Feature Extraction
     *  Text to image
     *  Image to text
     *  Text to video
     *  Visual Question Answering
     *  Document Question Answering
     *  Graph Machine Learning

</a>

<a name="h_AIDrug">

# AI Drug Discovery

[Exploration of databases and methods supporting drug repurposing: a comprehensive survey ](https://academic.oup.com/bib/article/22/2/1656/5735620?login=false)

[Reference of following figure](https://academic.oup.com/view-large/figure/232133843/bbaa003f2.tif)

![Drug discovery workflow](https://user-images.githubusercontent.com/4998267/235032124-83820e53-6125-4694-9e01-2142e3b44323.png)

</a>

<a name="h_omics_network">

## Network biology with multi-omics data

Articles related to the topics:

Weighted Gene Co-expression Network Analysis (WGCNA):

Langfelder, P., & Horvath, S. (2008). WGCNA: an R package for weighted correlation network analysis. BMC Bioinformatics, 9, 559.
Zhang, B., & Horvath, S. (2005). A general framework for weighted gene co-expression network analysis. Statistical Applications in Genetics and Molecular Biology, 4(1), Article 17.
OmicsFold:

Zhang, W., Li, F., Nie, L., & Gu, W. (2019). OmicsFold: a web server for pathway-based analysis of omics data. Nucleic Acids Research, 47(W1), W649-W655.
Autoencoders and deep learning methods:

Cho, H., Berger, B., & Peng, J. (2019). Compact integration of multi-modal omics data using canonical correlation analysis. PLOS Computational Biology, 15(3), e1006856.
Ma, J., Yu, M. K., Fong, S., Ono, K., Sage, E., Demchak, B., ... & Ideker, T. (2018). Using deep learning to model the hierarchical structure and function of a cell. Nature Methods, 15(4), 290-298.
Graph-based methods:

Ghazanfar, S., & Lee, Y. H. (2020). Net2Vec: Embedding Time-evolving Networks in Continuous Vector Space. IEEE Transactions on Knowledge and Data Engineering.
Yu, G., Wang, L. G., Han, Y., & He, Q. Y. (2012). clusterProfiler: an R package for comparing biological themes among gene clusters. OMICS: A Journal of Integrative Biology, 16(5), 284-287.
Integrative multi-omics analysis:

Chen, H., Boutros, P. C. (2011). VennDiagram: a package for the generation of highly-customizable Venn and Euler diagrams in R. BMC Bioinformatics, 12, 35.
Li, Y., Jiang, X., Huo, Z., Wang, Y., & Li, Z. (2021). Multi-omics data integration and analysis using systems genomics approaches: methods and applications. Genomics, Proteomics & Bioinformatics, 19(1), 4-22.
Please note that these are just a few examples, and there are numerous other articles and resources available on each of these topics. Searching these articles in online databases or using their titles as keywords in search engines can help you find more related research papers and articles.


</a>

<a name="h_NetworkDrugDiscovery">

## Network pipeline for drug discovery

A network pipeline for drug discovery typically involves the integration of various computational methods and network analysis techniques to identify potential drug targets, understand molecular interactions, and predict drug efficacy. Here is an overview of the steps involved in a network pipeline for drug discovery:

1. Data Collection and Integration:

> * Gather diverse biological data, including gene expression data, protein-protein interaction data, chemical compound data, and disease-related data.
> * Integrate the collected data into a unified network representation.

2. Network Construction:

> * Build biological networks, such as protein-protein interaction networks or gene regulatory networks, using the integrated data.
> * Apply network inference methods to predict interactions and relationships between molecules.

3. Network Analysis:

* Perform network topology analysis to identify central nodes, clusters, and network modules.
* Calculate network-based measures, such as centrality, connectivity, and community structure.

4. Drug Target Identification:

* Identify potential drug targets by integrating network analysis with disease-specific information.
* Prioritize candidate genes or proteins based on their network properties and relevance to the disease.

5. Virtual Screening and Drug Design:

* Utilize molecular docking or virtual screening techniques to identify small molecules or compounds that interact with the selected drug targets.
* Apply computational methods for lead optimization and drug design.

6. Pharmacological Profiling:

* Predict the pharmacological properties of identified drug candidates, such as drug-likeness, bioactivity, toxicity, and ADME (absorption, distribution, metabolism, and excretion) properties.
* Use computational tools and databases to assess the safety and efficacy profiles of the drug candidates.

7. Validation and Experimental Testing:

* Validate the predicted drug-target interactions and drug efficacy through in vitro or in vivo experiments.
* Collaborate with experimental biologists and chemists to evaluate the effectiveness of the identified drug candidates.

8. Iterative Refinement:

* Analyze the experimental results and feedback to refine the network pipeline, update the models, and improve the accuracy of predictions.
* Incorporate new data or knowledge to enhance the network analysis and drug discovery process.

It's important to note that drug discovery is a complex and iterative process, and the specific steps and techniques in the network pipeline may vary depending on the specific goals and requirements of the project. Additionally, the use of appropriate software tools, programming languages (such as Python or R), and libraries specific to network analysis and drug discovery is essential.

</a>

<a name="h_networkConstruction">

## Network Construction

Constructing a network involves representing the relationships between entities (such as genes, proteins, or chemicals) as nodes, and the interactions between them as edges. The construction process depends on the type of data you have and the specific network you want to create. Here are some common methods for constructing networks:


1. Protein-Protein Interaction (PPI) Networks:
> * Use experimentally determined protein-protein interaction data, such as those from high-throughput methods like yeast two-hybrid or affinity purification-mass spectrometry.
> * Utilize curated databases of protein-protein interactions, such as STRING, BioGRID, or IntAct.
> * Apply computational methods to predict protein-protein interactions based on sequence homology, domain-domain interactions, or other features.
2. Gene Co-expression Networks:
> * Use gene expression data, such as microarray or RNA-seq data, to measure the similarity or correlation between the expression profiles of genes.
> * Apply correlation-based methods, such as Pearson correlation or mutual information, to construct co-expression networks.
> * Set a correlation threshold to define the strength of co-expression and establish edges between highly correlated genes.
3. Regulatory Networks:
> * Use transcription factor binding site (TFBS) data and gene expression data to infer regulatory interactions.
> * Apply methods like motif analysis, ChIP-seq data analysis, or transcription factor binding motif scanning to identify potential regulatory interactions.
> * Combine transcription factor-gene interactions with gene expression data to construct regulatory networks.
4. Drug-Target Interaction Networks:
> * Utilize data from drug-target databases, such as DrugBank or ChEMBL, which provide information on the interactions between drugs and their target proteins.
> * Integrate data from other sources, such as protein structure information, ligand-protein docking, or similarity-based approaches, to expand the drug-target interaction network.
5. Co-occurrence Networks:
> * Use co-occurrence or co-abundance data, such as presence/absence patterns or frequency counts, to identify relationships between entities.
> * Apply statistical measures like mutual information, Jaccard similarity, or odds ratio to establish edges between entities that frequently co-occur or co-exist.
6. Literature-Based Networks:
> * Utilize text mining and natural language processing techniques to extract interactions or relationships between entities from scientific literature.
> * Apply named entity recognition, relationship extraction, or co-occurrence analysis to identify relevant information from textual data and construct networks.

These are just a few examples of network construction methods. Depending on your specific research question and the available data, you may need to adapt or combine different approaches. Various software packages and programming languages, such as Cytoscape, igraph (for R and Python), NetworkX (for Python), or Gephi, provide tools and libraries for network construction and analysis.

</a>

<a href="#top" style="position: fixed; bottom: 20px; right: 20px; padding: 10px; background-color: #333; color: #fff; text-decoration: none; display: none;">Back to Top</a>

<a name="h_CloudDS">

## Cloud platforms for Data Scientist

As a data scientist, you may be interested in learning about the various cloud platforms that offer big data and machine learning services. Here are some suggestions on which platform to start with for learning:

1. Azure: Azure offers a variety of big data and machine learning services, including Azure Databricks, Azure HDInsight, and Azure Machine Learning. These services allow you to build and manage big data solutions, run machine learning experiments, and deploy machine learning models to production. Azure also provides integration with other Microsoft technologies such as Power BI and SQL Server.
1. AWS: AWS offers a range of big data and machine learning services, including Amazon EMR, Amazon SageMaker, and Amazon Redshift. These services allow you to process and analyze large datasets, build and train machine learning models, and deploy them to production. AWS also provides integration with popular tools such as Jupyter Notebook and Apache Zeppelin.
1. Google Cloud: Google Cloud offers a variety of big data and machine learning services, including BigQuery, Cloud Dataproc, and Cloud AI Platform. These services allow you to manage and analyze large datasets, build and train machine learning models, and deploy them to production. Google Cloud also provides integration with popular machine learning libraries such as TensorFlow and scikit-learn.

All three cloud platforms offer extensive documentation, tutorials, and training materials for their big data and machine learning services. You may want to consider your existing skills, the types of projects you want to work on, and the community support available for each platform when making your decision.
</a>

<a name="h_ScSeq">

# Single cell sequencing

* Application: resolve problems that bulk sequencing cannot
  - heterogeneous samples
  - rare cell types
  - cell lineage relationships
  - mosaicism of somatic tissues, e.g. brain
  - analysis of microbes that cannot be cultured
  - disease evolution can be elucidated via ScSeq  
  
![Singe cell genome sequencing workflow](https://github.com/justin-mbca/ML/blob/main/Single_Cell_Genome_Sequencing_Workflow.pdf.jpg)

[[Singe cell genome sequencing workflow]](https://upload.wikimedia.org/wikipedia/commons/b/b8/Single_Cell_Genome_Sequencing_Workflow.pdf)

* [Multiple displacement amplification (MDA)](https://en.wikipedia.org/wiki/Multiple_displacement_amplification) is a widely used technique, enabling amplifying [femtograms](https://en.wikipedia.org/wiki/Orders_of_magnitude_(mass)#femtogram) of DNA from bacterium to [micrograms](https://en.wikipedia.org/wiki/Microgram) for sequencing.

[[List of single cell omics methods]](https://en.wikipedia.org/wiki/List_of_single_cell_omics_methods#List)

* Limitation
  - SNPs hard to be detected due to the scant amount of DNA extracted from Sc - coverage is low even after PCR.
  - CNV also poses the problem of identifying false CNVs that conceal the real CNVs. To solve this, when patterns can be generated from false CNVs, algorithms can detect and eradicate this noise to produce true variants.[[19]](https://en.wikipedia.org/wiki/Single-cell_sequencing#cite_note-Ning-19)
    * [Strand-seq](https://en.wikipedia.org/wiki/Single-cell_DNA_template_strand_sequencing) overcomes limitations of methods based on whole genome amplification for genetic variant calling: Since Strand-seq does not require reads (or read pairs) transversing the boundaries (or breakpoints) of CNVs or copy-balanced structural variant classes. The method does not detect variants smaller than 200kb in size, such as [mobile element insertions](https://en.wikipedia.org/wiki/Mobile_genetic_elements).

![Single cell RNAseq Workflow](https://github.com/justin-mbca/ML/blob/main/ScRNA-Seq_workflow.jpg)

## [Single-cell transcriptomics](https://en.wikipedia.org/wiki/Single-cell_transcriptomics)
  * The purpose of single cell transcriptomics is to determine what genes are being expressed in each cell.
  * To study gene dynamics, RNA splicing, and cell typing
    - Gene dynamics are usually studied to determine what changes in gene expression affect different cell characteristics. For example, this type of transcriptomic analysis has often been used to study embryonic development. 
    - RNA splicing studies are focused on understanding the regulation of different [transcript isoforms](https://en.wikipedia.org/wiki/Alternative_splicing). 
    - Single cell transcriptomics has also been used for cell typing, where the genes expressed in a cell are used to identify types of cells. The main goal in cell typing is to find a way to **determine the identity of cells that don't have known** [genetic markers](https://en.wikipedia.org/wiki/Genetic_marker).[[1]](https://en.wikipedia.org/wiki/Single-cell_analysis#cite_note-:0-1)

</a>

<a name="h_FinanceAccounting">

## Finance/Accounting Principles

As a **senior data analyst**, it's important to have a working fluency in finance/accounting principles and process mapping. Let's discuss each of these topics in more detail:

**Finance/Accounting Principles**:

* Generally Accepted Accounting Principles (GAAP): These are a set of accounting standards and guidelines used to prepare and present financial statements. They ensure consistency and comparability in financial reporting.
* Financial Statements: These are reports that provide information about the financial position (balance sheet), financial performance (income statement), and cash flows (cash flow statement) of a company.
* Financial Ratios: These are tools used to evaluate a company's financial performance, liquidity, solvency, and profitability. Examples include the current ratio, debt-to-equity ratio, and gross profit margin.
* Cost Accounting: This involves tracking and analyzing costs associated with producing goods or services. It helps companies understand their cost structure, make pricing decisions, and control expenses.
* Budgeting and Forecasting: This involves creating budgets and financial projections to plan and manage the financial resources of a company. It helps with setting financial goals and monitoring performance.
Process Mapping:

</a>

<a href="#top" style="position: fixed; bottom: 20px; right: 20px; padding: 10px; background-color: #333; color: #fff; text-decoration: none; display: none;">Back to Top</a>

<a name="h_ProcessMapping">

## Process Mapping

Process mapping involves visually representing the steps and flow of a process using diagrams or flowcharts. It helps identify inefficiencies, bottlenecks, and opportunities for improvement.
Value Stream Mapping: This is a type of process mapping that focuses on analyzing and improving the flow of materials and information through the value stream, from supplier to customer.
Process Improvement: Once a process is mapped, it can be analyzed to identify areas for improvement. Techniques like Lean Six Sigma can be used to eliminate waste, reduce cycle times, and enhance process efficiency.
Process Automation: Involves automating manual or repetitive tasks within a process using technology, such as robotic process automation (RPA). This can improve accuracy, speed, and productivity.
As a senior data analyst, understanding finance/accounting principles helps you interpret financial data and perform financial analysis. Process mapping allows you to identify opportunities for optimization and efficiency improvement within business processes.

If you have more specific questions or need assistance with any particular aspect, please feel free to ask!
</a>


<a name="h_ETL">

## ETL tool

* Overview of Apache NiFi

    * Put simply, NiFi was built to automate the flow of data between systems. While the term 'dataflow' is used in a variety of contexts, we use it here to mean the automated and managed flow of information between systems. This problem space has been around ever since enterprises had more than one system, where some of the systems created data and some of the systems consumed data. The problems and solution patterns that emerged have been discussed and articulated extensively. A comprehensive and readily consumed form is found in the Enterprise Integration Patterns [[eip]](https://nifi.apache.org/docs/nifi-docs/html/overview.html#eip).

    * NiFi Architecture

![NiFi Architecture](https://github.com/justin-mbca/ML/blob/main/NiFi%20Architecture.png)

* [Apache NiFi](https://nifi.apache.org/docs/nifi-docs/html/getting-started.html#for-linuxmacos-users)

  * Data flow 
    * Processor (component of data flow): Getfile, LogAttributes, Input and Output Ports, Funnels, Process Groups, and Remote Process Groups.
    * These Processors provide capabilities to ingest data from numerous different systems, route, transform, process, split, and aggregate data, and distribute data to many systems.
  * Function categories to be built from processors
   
    * Data Transformation
      * CompressContent: Compress or Decompress Content

      * ConvertCharacterSet: Convert the character set used to encode the content from one character set to another

      * EncryptContent: Encrypt or Decrypt Content

      * ReplaceText: Use Regular Expressions to modify textual Content

      * TransformXml: Apply an XSLT transform to XML Content

      * JoltTransformJSON: Apply a JOLT specification to transform JSON Content

    * Routing and Mediation
      * ControlRate: Throttle the rate at which data can flow through one part of the flow

      * DetectDuplicate: Monitor for duplicate FlowFiles, based on some user-defined criteria. Often used in conjunction with HashContent

      * DistributeLoad: Load balance or sample data by distributing only a portion of data to each user-defined Relationship

      * MonitorActivity: Sends a notification when a user-defined period of time elapses without any data coming through a particular point in the flow. Optionally send a notification when dataflow resumes.

      * RouteOnAttribute: Route FlowFile based on the attributes that it contains.

      * ScanAttribute: Scans the user-defined set of Attributes on a FlowFile, checking to see if any of the Attributes match the terms found in a user-defined dictionary.

      * RouteOnContent: Search Content of a FlowFile to see if it matches any user-defined Regular Expression. If so, the FlowFile is routed to the configured Relationship.

      * ScanContent: Search Content of a FlowFile for terms that are present in a user-defined dictionary and route based on the presence or absence of those terms. The dictionary can consist of either textual entries or binary entries.

      * ValidateXml: Validation XML Content against an XML Schema; routes FlowFile based on whether or not the Content of the FlowFile is valid according to the user-defined XML Schema.



    * Database Access
      * ConvertJSONToSQL: Convert a JSON document into a SQL INSERT or UPDATE command that can then be passed to the PutSQL Processor

      * ExecuteSQL: Executes a user-defined SQL SELECT command, writing the results to a FlowFile in Avro format

      * PutSQL: Updates a database by executing the SQL DDM statement defined by the FlowFile’s content

      * SelectHiveQL: Executes a user-defined HiveQL SELECT command against an Apache Hive database, writing the results to a FlowFile in Avro or CSV format

      * PutHiveQL: Updates a Hive database by executing the HiveQL DDM statement defined by the FlowFile’s content

    * Attribute Extraction
      * EvaluateJsonPath: User supplies JSONPath Expressions (Similar to XPath, which is used for XML parsing/extraction), and these Expressions are then evaluated against the JSON Content to either replace the FlowFile Content or extract the value into the user-named Attribute.

      * EvaluateXPath: User supplies XPath Expressions, and these Expressions are then evaluated against the XML Content to either replace the FlowFile Content or extract the value into the user-named Attribute.

      * EvaluateXQuery: User supplies an XQuery query, and this query is then evaluated against the XML Content to either replace the FlowFile Content or extract the value into the user-named Attribute.

      * ExtractText: User supplies one or more Regular Expressions that are then evaluated against the textual content of the FlowFile, and the values that are extracted are then added as user-named Attributes.

      * HashAttribute: Performs a hashing function against the concatenation of a user-defined list of existing Attributes.

      * HashContent: Performs a hashing function against the content of a FlowFile and adds the hash value as an Attribute.

      * IdentifyMimeType: Evaluates the content of a FlowFile in order to determine what type of file the FlowFile encapsulates. This Processor is capable of detecting many different MIME Types, such as images, word processor documents, text, and compression formats just to name a few.

      * UpdateAttribute: Adds or updates any number of user-defined Attributes to a FlowFile. This is useful for adding statically configured values, as well as deriving Attribute values dynamically by using the Expression Language. This processor also provides an "Advanced User Interface," allowing users to update Attributes conditionally, based on user-supplied rules.

    * System Interaction
      * ExecuteProcess: Runs the user-defined Operating System command. The Process’s StdOut is redirected such that the content that is written to StdOut becomes the content of the outbound FlowFile. This Processor is a Source Processor - its output is expected to generate a new FlowFile, and the system call is expected to receive no input. In order to provide input to the process, use the ExecuteStreamCommand Processor.

      * ExecuteStreamCommand: Runs the user-defined Operating System command. The contents of the FlowFile are optionally streamed to the StdIn of the process. The content that is written to StdOut becomes the content of hte outbound FlowFile. This Processor cannot be used a Source Processor - it must be fed incoming FlowFiles in order to perform its work. To perform the same type of functionality with a Source Processor, see the ExecuteProcess Processor.

    * Data Ingestion
      * GetFile: Streams the contents of a file from a local disk (or network-attached disk) into NiFi and then deletes the original file. This Processor is expected to move the file from one location to another location and is not to be used for copying the data.

      * GetFTP: Downloads the contents of a remote file via FTP into NiFi and then deletes the original file. This Processor is expected to move the data from one location to another location and is not to be used for copying the data.

      * GetSFTP: Downloads the contents of a remote file via SFTP into NiFi and then deletes the original file. This Processor is expected to move the data from one location to another location and is not to be used for copying the data.

      * GetJMSQueue: Downloads a message from a JMS Queue and creates a FlowFile based on the contents of the JMS message. The JMS Properties are optionally copied over as Attributes, as well.

      * GetJMSTopic: Downloads a message from a JMS Topic and creates a FlowFile based on the contents of the JMS message. The JMS Properties are optionally copied over as Attributes, as well. This Processor supports both durable and non-durable subscriptions.

      * GetHTTP: Downloads the contents of a remote HTTP- or HTTPS-based URL into NiFi. The Processor will remember the ETag and Last-Modified Date in order to ensure that the data is not continually ingested.

      * ListenHTTP: Starts an HTTP (or HTTPS) Server and listens for incoming connections. For any incoming POST request, the contents of the request are written out as a FlowFile, and a 200 response is returned.

      * ListenUDP: Listens for incoming UDP packets and creates a FlowFile per packet or per bundle of packets (depending on configuration) and emits the FlowFile to the 'success' relationship.

      * GetHDFS: Monitors a user-specified directory in HDFS. Whenever a new file enters HDFS, it is copied into NiFi and deleted from HDFS. This Processor is expected to move the file from one location to another location and is not to be used for copying the data. This Processor is also expected to be run On Primary Node only, if run within a cluster. In order to copy the data from HDFS and leave it in-tact, or to stream the data from multiple nodes in the cluster, see the ListHDFS Processor.

      * ListHDFS / FetchHDFS: ListHDFS monitors a user-specified directory in HDFS and emits a FlowFile containing the filename for each file that it encounters. It then persists this state across the entire NiFi cluster by way of a Distributed Cache. These FlowFiles can then be fanned out across the cluster and sent to the FetchHDFS Processor, which is responsible for fetching the actual content of those files and emitting FlowFiles that contain the content fetched from HDFS.

      * FetchS3Object: Fetches the contents of an object from the Amazon Web Services (AWS) Simple Storage Service (S3). The outbound FlowFile contains the contents received from S3.

      * GetKafka: Fetches messages from Apache Kafka, specifically for 0.8.x versions. The messages can be emitted as a FlowFile per message or can be batched together using a user-specified delimiter.

      * GetMongo: Executes a user-specified query against MongoDB and writes the contents to a new FlowFile.

      * GetTwitter: Allows Users to register a filter to listen to the Twitter "garden hose" or Enterprise endpoint, creating a FlowFile for each tweet that is received.

    * Data Egress / Sending Data
      * PutEmail: Sends an E-mail to the configured recipients. The content of the FlowFile is optionally sent as an attachment.

      * PutFile: Writes the contents of a FlowFile to a directory on the local (or network attached) file system.

      * PutFTP: Copies the contents of a FlowFile to a remote FTP Server.

      * PutSFTP: Copies the contents of a FlowFile to a remote SFTP Server.

      * PutJMS: Sends the contents of a FlowFile as a JMS message to a JMS broker, optionally adding JMS Properties based on Attributes.

      * PutSQL: Executes the contents of a FlowFile as a SQL DDL Statement (INSERT, UPDATE, or DELETE). The contents of the FlowFile must be a valid SQL statement. Attributes can be used as parameters so that the contents of the FlowFile can be parameterized SQL statements in order to avoid SQL injection attacks.

      * PutKafka: Sends the contents of a FlowFile as a message to Apache Kafka, specifically for 0.8.x versions. The FlowFile can be sent as a single message or a delimiter, such as a new-line can be specified, in order to send many messages for a single FlowFile.

      * PutMongo: Sends the contents of a FlowFile to Mongo as an INSERT or an UPDATE.

    * Splitting and Aggregation
      * SplitText: SplitText takes in a single FlowFile whose contents are textual and splits it into 1 or more FlowFiles based on the configured number of lines. For example, the Processor can be configured to split a FlowFile into many FlowFiles, each of which is only 1 line.

      * SplitJson: Allows the user to split a JSON object that is comprised of an array or many child objects into a FlowFile per JSON element.

      * SplitXml: Allows the user to split an XML message into many FlowFiles, each containing a segment of the original. This is generally used when several XML elements have been joined together with a "wrapper" element. This Processor then allows those elements to be split out into individual XML elements.

      * UnpackContent: Unpacks different types of archive formats, such as ZIP and TAR. Each file within the archive is then transferred as a single FlowFile.

      * MergeContent: This Processor is responsible for merging many FlowFiles into a single FlowFile. The FlowFiles can be merged by concatenating their content together along with optional header, footer, and demarcator, or by specifying an archive format, such as ZIP or TAR. FlowFiles can be binned together based on a common attribute, or can be "defragmented" if they were split apart by some other Splitting process. The minimum and maximum size of each bin is user-specified, based on number of elements or total size of FlowFiles' contents, and an optional Timeout can be assigned as well so that FlowFiles will only wait for their bin to become full for a certain amount of time.

      * SegmentContent: Segments a FlowFile into potentially many smaller FlowFiles based on some configured data size. The splitting is not performed against any sort of demarcator but rather just based on byte offsets. This is used before transmitting FlowFiles in order to provide lower latency by sending many different pieces in parallel. On the other side, these FlowFiles can then be reassembled by the MergeContent processor using the Defragment mode.

      * SplitContent: Splits a single FlowFile into potentially many FlowFiles, similarly to SegmentContent. However, with SplitContent, the splitting is not performed on arbitrary byte boundaries but rather a byte sequence is specified on which to split the content.

    * HTTP
      * GetHTTP: Downloads the contents of a remote HTTP- or HTTPS-based URL into NiFi. The Processor will remember the ETag and Last-Modified Date in order to ensure that the data is not continually ingested.

      * ListenHTTP: Starts an HTTP (or HTTPS) Server and listens for incoming connections. For any incoming POST request, the contents of the request are written out as a FlowFile, and a 200 response is returned.

      * InvokeHTTP: Performs an HTTP Request that is configured by the user. This Processor is much more versatile than the GetHTTP and PostHTTP but requires a bit more configuration. This Processor cannot be used as a Source Processor and is required to have incoming FlowFiles in order to be triggered to perform its task.

      * PostHTTP: Performs an HTTP POST request, sending the contents of the FlowFile as the body of the message. This is often used in conjunction with ListenHTTP in order to transfer data between two different instances of NiFi in cases where Site-to-Site cannot be used (for instance, when the nodes cannot access each other directly and are able to communicate through an HTTP proxy). Note: HTTP is available as a [Site-to-Site](https://nifi.apache.org/docs/nifi-docs/html/user-guide.html#site-to-site) transport protocol in addition to the existing RAW socket transport. It also supports HTTP Proxy. Using HTTP Site-to-Site is recommended since it’s more scalable, and can provide bi-directional data transfer using input/output ports with better user authentication and authorization.

      * HandleHttpRequest / HandleHttpResponse: The HandleHttpRequest Processor is a Source Processor that starts an embedded HTTP(S) server similarly to ListenHTTP. However, it does not send a response to the client. Instead, the FlowFile is sent out with the body of the HTTP request as its contents and attributes for all of the typical Servlet parameters, headers, etc. as Attributes. The HandleHttpResponse then is able to send a response back to the client after the FlowFile has finished being processed. These Processors are always expected to be used in conjunction with one another and allow the user to visually create a Web Service within NiFi. This is particularly useful for adding a front-end to a non-web- based protocol or to add a simple web service around some functionality that is already performed by NiFi, such as data format conversion.

    * Amazon Web Services
      * FetchS3Object: Fetches the content of an object stored in Amazon Simple Storage Service (S3). The content that is retrieved from S3 is then written to the content of the FlowFile.

      * PutS3Object: Writes the contents of a FlowFile to an Amazon S3 object using the configured credentials, key, and bucket name.

      * PutSNS: Sends the contents of a FlowFile as a notification to the Amazon Simple Notification Service (SNS).

      * GetSQS: Pulls a message from the Amazon Simple Queuing Service (SQS) and writes the contents of the message to the content of the FlowFile.

      * PutSQS: Sends the contents of a FlowFile as a message to the Amazon Simple Queuing Service (SQS).

      * DeleteSQS: Deletes a message from the Amazon Simple Queuing Service (SQS). This can be used in conjunction with the GetSQS in order to receive a message from SQS, perform some processing on it, and then delete the object from the queue only after it has successfully completed processing.

</a>

<a name="h_PowerBI">

## Power BI

* [Visualization types](https://learn.microsoft.com/en-us/power-bi/visuals/power-bi-visualization-types-for-reports-and-q-and-a)
</a>

<a href="#top" style="position: fixed; bottom: 20px; right: 20px; padding: 10px; background-color: #333; color: #fff; text-decoration: none; display: none;">Back to Top</a>




</html>
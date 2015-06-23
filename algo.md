# Data Mining Algorithms

## Data Mining
Data Mining is the analysis step of knowledge discovery in databases. More correctly refered to as Knowledge Discovery in Databases. Goal is to extract patterns and knowledge from a large set of data. Several goals in data mining exist, ranging from:

* Cluster Analysis
* Anomaly detection
* Association rule mining

Data mining does not cover the fields of data collection, data preparation, or the interpretation of the results- these all fall into different categories of computer science or information science. 

Most Data mining happens in steps:

1. Selection
2. Pre-Processing
3. Transformation
4. Data Mining
	* Anomaly detection (Outliers/change/deviation detection)
		* The identification of unusual data records 
	* Association Rule Learning (Dependency Modeling)
		* Finding relationships between variables (Apriori)
	* Clustering
		* Finding Groups that are similar without using known structures
	* Classification
		* Trying to fit new data into a pre-existing grouping
	* Regression
		* Attempts to find a least-error function of the data
	* Summation
		* Providing a more compact version of the data
5. Interpretation/evaluation. 
	* Validation is performed to look at data and verify it based on new knowledge


### Anomaly/Outlier/Change Detection
An attempt at finding data or items that do not conform to the standard observed patterns. This is normally used to detect Fraud, or defect. It is not the habit of Anomaly detection to look for rare events- but more a clustering of unexpected events. In this sense, the Anomaly detection may be implemented as a cluster analysis that is looking for micro clusters. 

* Unsupervised 
	* Assume that it is correct until a pattern emerges
* Supervised
	* Requires a training set
* Semi-Supervised 
	* Given a normal training set, and then find anomalies when new data is introduced. 

* Density Based Techniques
	* k-nearest neighbor
	* local outlier factor
* Subspace and correlation for high dimensional data
* Support vector machines
* Neural networks
* Cluster analysis looking for micro-clusters
* Deviations from a ruleset
* Fuzzy logic based outlier detection
* Ensemble techniques
	* feature bagging
	* Score normalization

### Association Rule Learning
A technique for finding interesting relationships between variables in a large database. For instance, if a customer buys two items, they may buy a third. This is the theory behind the Apriori algorithm as well. 

* Item vector: $I = {i_1, i_2, .... i_n}$
* Transaction Vector = $D = {i_1, i_2, .... i_n}$
	* Every transaction has a set of m Items as well

Support vector is the amount of times that this happens out of the entire set, and confidence is the % of the support of 1 item, over the support of the set. Lift is the union of the two supplies, divided by the two supplied multiplied separately. Conviction is the frequency that this rule is incorrect. 

Statistically sound associations means that we need to eliminate things with too low of a support level, because those are simply coincidence, and not actual rules. 

* Apriori
	* Breadth first search to count the support exploiting downward closure
* Eclat 
	* Depth-first search suitable for both sequential and parallel execution
* FP-growth 
	* Recursive tree algorithm
* AprioriDP
* Context Based Association Rule Mining Algorithm
* Node-set based algorithms
* GUHA Procedure ASSOC
* OPUS Search

Other types of association mining include:
* Multi-Relation Association Rules
	* Looking at more than just 1 set's connection to itself.
*  Context Based Association Rules
	* Using implied context- time of day, time of month, ect.

### Classification
This addresses the problem of fitting new data into an existing structure would fit into. Often classification is used as the continuation of clustering. 


### Cluster Analysis

### Decision Tree 

### Factor Analysis

### Genetic Algorithms

### Intention Mining

### Multi-linear Subspace learning

### Neural Networks 

### Regression Analysis

### Sequence Mining

### Structured Data Analysis

### Support Vector Machines

### Text Mining

### Online Analytical processing

## Social Media Mining

### Community Structure

### Network Measures

### Network Models

### Information Cascade

### Influence/Homophily

### Recommendation in social media

### Social Search

### Sentiment Analysis in social media

### Social Spammer Detection

### Trust in Social Media

### Distrust

### Vulnerability Management

## Data Analysis

## Geometric Data Analysis

### Topological Data Analysis

### Cluster Analysis

### Correspondence Analysis

### Multiple correspondence analysis

### Principal components analysis

## Regression analysis

### Choice modelling

### Generalized linear models

### Least Squares

### Non-parametric regression

### Statistical Outliers

### Regression and curve fitting software

### Regression Diagnostics

### Regression Variable Selection

### Regression w/ time series structure

### Robust Regression

## Machine Learning

### Bayesian Networks

### Classification algorithms

#### Decision trees

#### Ensemble learning

### Cluster analysis

#### Clustering criteria

#### Data Clustering algorithms

### Dimension reduction

### Ensemble learning

### Evolutionary Algorithms

#### Gene Expression Programming

#### Genetic Algorithms

#### Genetic Programming

### Inductive Logic Programming

### Kernel Methods for machine learning

### Markov Models

### Statistical Natural Language Processing

### Structured Prediction

 

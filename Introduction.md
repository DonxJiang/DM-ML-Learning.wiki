## 1. Introduction to Machine Learning
### 1.1 What is data mining?
**Data Mining ≈ Big Data ≈ Predictive Analytics ≈ Data Science**
#### 1.1.1 From wiki:
**Data mining** is the computational process of discovering patterns in large data sets ("big data") involving methods at the intersection of artificial intelligence, machine learning, statistics, and database systems. The overall goal of the data mining process is to extract information from a data set and transform it into an understandable structure for further use.
> NOTE: The goal is the extraction of patterns and knowledge from large amounts of data, not the extraction (mining) of data itself.

#### 1.1.2 From [Mining of Massive Datasets](http://www.mmds.org/)
DATA MINING is **Knowledge discovery from data.** DATA MINING is the discovery of “models” for data.
Data contains value and knowledge. But to extract the knowledge the data needs to be **Stored** and **Managed** And **ANALYZED** (data mining)

#### 1.1.3 Discover patterns and models that are:
- **Valid**:  hold on new data with some certainty
- **Useful**:  should be possible to act on the item 
- **Unexpected**:  non-obvious to the system
- **Understandable**: humans should be able to interpret the pattern

### 1.2 Data Mining Tasks and Problems
#### 1.2.1 Descriptive methods
**Clustering, Segementation and Summarisation**-Find patterns in the data: Find human-interpretable patterns that **describe** the data. 

#### 1.2.2 Predictive methods
**Classification and Regression**: Use some variables to **predict** unknown or future values of other variables. Example: Recommender systems

#### 1.2.3 Outlier/anomaly detection
**Find unusual patterns**
**WHY?**: A risk with “Data mining” is that an analyst can “discover” patterns that are meaningless. Statisticians call it **Bonferroni’s principle**.
> **Bonferroni’s principle**: that helps us avoid treating random occurrences as if they were real. 
Calculate the expected number of occurrences of the events you are looking for, on the assumption that data is random. If this number is significantly larger than the number of real instances you hope to find, then you must expect almost anything you find to be bogus, i.e., a statistical artifact rather than evidence of what you are looking for. This observation is the informal statement of Bonferroni’s principle.
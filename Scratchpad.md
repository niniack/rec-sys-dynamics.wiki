Receive input dataset and output recommendations for each user found in the dataset

Dataset:
* [See here](https://github.com/chihming/competitive-recsys)
* [MovieLens](https://grouplens.org/datasets/movielens/)

*** user-item interactions (ratings)**
* user information 
* item information
* text-based data, primarily because easier to decipher, eg. news headlines

Input:
* User ID

Output: 
* Recommendations presented in a ranked fashion; top n items ranked by given metric
* Items must be new to each user; unseen previously
* Receive recommendation given user ID
 
## Framework:
* Input pipeline 
* Algorithm for recommendations
* Output pipeline

### Input Pipeline (Prajna)
* Extract features from input dataset


### Algorithm for recommendations (Nishant)
* **Cosin similarity**
* 

### Output Pipeline (Mani)
* Post-processing 
* Dynamics of user interaction with recsys

# Questions to Discuss

Add/edit this page to ask and answer any questions we should discuss as a group

## Feb 22 (Monday)
### Algorithms (Nishant)

1. Should the initial fit calculate the similarity matrix between all users? And then subsequent changes to the matrix cause the relevant rows to be updated?

1. The cosin similarity algorithm will generate a list of users most similar to the given user. We can then do some rudimentary prediction of ratings for the given user. Given this, what is the threshold of rating at which we show an unrated movie as a recommendation? Is it all movies we predict the user would rate 3 and above? 4 and above? 5?

1. Users can be very similar to each other if they've only rated one movie. Should we have a threshold for number of movies rated in common before considering a similarity?

1. Should we use the mean-centered variation of the cosin-similarity algorithm?

### Dataset (Prajna)
1. Should we proxy genres as bias? (Larger goals: Establish bias in the MovieLens dataset while ensuring the user-item interactions have underlying trends) This needs a lot more thinking and dataset manipulation to identify what trends currently exist.

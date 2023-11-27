# Functions Description of the backend 

## [App.py](https://github.com/nihitmittal/MovieRecommender/blob/master/Code/recommenderapp/app.py)

1. ### rcmd()

Returns the list of recommended movies using the pre trained model

2. ### recommend()

Gathers all the information about the selected movie and relevant information about the recommended movies from the AJAX request and passes that information to recommend.html

3. ### similarity() 

Combines the list of recommended movies to a string so that the variable could be easily passed

4. ### get_suggestions()

It helps in autocompleting the movies in the search bar 

5. ### create_similarity()

Loads the pretrained model for sentiment analysis of the comments scrapped from IMBD 






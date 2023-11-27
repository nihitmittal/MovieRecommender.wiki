# The Delta 

This is a brief summary of all the changes that are made as a part of this project from the [older version](https://github.com/raghavnarula/MovieRecommender.git)

## Enhancements 

This lists the newly added features

### The Information about the selected Movie 

Initially there was no information present either for the selected movie or the recommended movies

<img width="1728" alt="image" src=https://github.com/nihitmittal/MovieRecommender/blob/master/asset/OlderVersion_recommended_Movies.jpeg>

Now,You will get the relevant information for both the selected and the recommended movies
 
<img width="1728" alt="image" src="https://github.com/nihitmittal/MovieRecommender/blob/master/asset/UpdatedUI1.png">

### Web Scrapping of the Comments

Initially, We were not able to see any comments if none of the users using the application had given comments

<img width="1728" alt="image" src=https://github.com/nihitmittal/MovieRecommender/blob/master/asset/OlderVersion_Comments.jpeg>

Now, We are doing a web scrapping of the comments from IMBD website

<img width="1728" alt="image" src="https://github.com/nihitmittal/MovieRecommender/blob/master/asset/UpdatedComments.jpg">

### Links to trailer 

We have added the feature where you will get the YouTube links to watch the trailer for both selected and recommended movie 


![Youtube Trailer](https://github.com/nihitmittal/MovieRecommender/blob/master/asset/links.gif)

### Improved UI

We have made a Clear, Intuitive UI Design as compared to the one already present 

Older Version:

![OlderVersion.gif](https://github.com/nihitmittal/MovieRecommender/blob/master/asset/OlderVersion.gif)

New Version:

![ImprovedUI](https://github.com/nihitmittal/MovieRecommender/blob/master/asset/Improved%20UI.gif)
### Improved Test Cases 

The test suite for the "rcmd" function covers:

1. *Title Variations Tests:*
   - Checks recommendations for "Toy Story" in different cases.

2. *Specific Movie Tests:*
   - Tests recommendations for specific movies or genres.

3. *Negative Testing - Edge Cases and Error Handling Tests:*
   - Handles cases like empty input, invalid queries, gibberish, unicode chars, case senstivity, duplicates and unexpected input.

4. *General Functionality Tests:*
   - Ensures consistent recommendations for varying case inputs.

Each test case uses assertions to compare the actual output with the expected output, ensuring the reliability of the recommender app.

## Bugs 

### Cross Platform Support

The former version of the application was supported only on Windows OS but now with the updated and enhanced version, the application is supported on every platform and browser.





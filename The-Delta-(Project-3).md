# The Delta 

This is a brief summary of all the changes that are made as a part of this project from the [older version](https://github.com/raghavnarula/MovieRecommender.git)

## Enhancements 

This lists the newly added features

### The Information about the selected Movie 

Initially there was no information present either for the selected movie or the recommended movies

![WhatsApp Image 2023-11-27 at 11 17 06](https://github.com/nihitmittal/MovieRecommender/assets/52000096/b4d0cbc1-d383-44b8-a401-20f58a60020a)

Now,You will get the relevant information for both the selected and the recommended movies
 
<img width="1728" alt="image" src="https://github.com/nihitmittal/MovieRecommender/assets/52000096/d50185ed-af90-44c2-b07a-e966197251a7">

### Web Scrapping of the Comments

Initially, We were not able to see any comments if none of the users using the application had given comments

![WhatsApp Image 2023-11-27 at 11 19 23](https://github.com/nihitmittal/MovieRecommender/assets/52000096/89364236-a3db-4d9d-bcf4-c0a2a6266a79)

Now, We are doing a web scrapping of the comments from IMBD website

<img width="1728" alt="image" src="https://github.com/nihitmittal/MovieRecommender/assets/52000096/5418294e-0308-4d59-af5b-9e8ffdbe31ca">

### Links to trailer 

We have added the feature where you will get the YouTube links to watch the trailer for both selected and recommended movie 

![Screen%20Recording%202023-11-27%20at%202 15 21%E2%80%AFAM](https://github.com/nihitmittal/MovieRecommender/assets/52000096/5ce9b9c3-36d6-48c6-ba9b-bc512bd919a1)

### Improved UI

We have made a Clear, Intuitive UI Design as compared to the one already present 

Older Version:

![OlderVersion](https://github.com/nihitmittal/MovieRecommender/assets/52000096/fccee461-24cf-42e4-8fda-0538b3b285e7)

New Version:

![ImprovedUI](https://github.com/nihitmittal/MovieRecommender/assets/52000096/7a25013c-611d-4c34-905c-3bfba198efbc)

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





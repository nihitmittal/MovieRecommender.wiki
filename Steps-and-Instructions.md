# Step 1: Git Clone the Repository
``` bash
git clone https://github.com/nihitmittal/MovieRecommender.git
```
(OR) Download the .zip file on your local machine from the following link
``` bash
https://github.com/nihitmittal/MovieRecommender
``` 
# Step 2: Install the required packages by running the following command in the terminal
``` bash
pip install -r requirements.txt
``` 
# Step 3: Run the following command in the terminal
``` bash
cd src/recommenderapp
python app.py
```
# Step 4: Open the URL in your browser:

``` bash
  http://127.0.0.1:5000/
``` 

For running the application, you need you generate you API Keys for YouTube from [here](https://developers.google.com/youtube/v3) and TMBD the movie DB used from [here](https://www.themoviedb.org/documentation/api) and place them in [recommend.js](https://github.com/nihitmittal/MovieRecommender/blob/master/Code/recommenderapp/static/recommend.js)
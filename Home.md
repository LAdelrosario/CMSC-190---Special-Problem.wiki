Progress #1

* Final initial tourist spots are chosen.   
These tourist spots are the ones that are famous in province of Rizal. Each tourist spot has a location attribute and a category attribute. The value of the location attribute is the municipality in which the tourist spot can be located. The category attribute can be one of the following: Shopping, Nature and Parks, Museums, Landmarks, and Church and Religious Sites.  
Here is  a more detailed view of the [Final tourist spots](https://docs.google.com/document/d/1bVyNNXLU6zE_hegj3BpbGW6GQwlwl9SpAaQSm5xk4wA/edit?usp=sharing)

* Register twitter API  
Done to access some of twitter's functionalities. Obtained the needed key to read and write twitter data.The following keys are obtained:  
Consumer Key (API Key)	BvzqbwEFROz9waqz9rUX4XJ89  
Consumer Secret (API Secret) BiCXhMljDYWj461ujNmsrauRRYqbjIneXBp3wkYCqXs8RdIsM8  
Access Token	1577343913-Mapw5OLHEcgmAR5rwoClDXa8gjwTmKM8QoFZdXP  
Access Token Secret	eTIFS3eHAjJ5KQlrGTUQs6xNKfX1L8uI8ClfvKDlgOZry  

* Install Dependecies

1. TextBlob  
This will be used for the classification of the tweets into either positive, negative, or neutral. It is a simple API which has numerous Natural Language Processing functions such as Sentiment Analysis. A key feature that will be used is the wordNet Integration.

Source:[Textblob](https://textblob.readthedocs.io/en/dev/)


1. Tweepy
A python library used to easily access twitter data. Oauth Authentication function is used to do this.

Source: [Tweepy](http://tweepy.readthedocs.io/en/v3.5.0/auth_tutorial.html)


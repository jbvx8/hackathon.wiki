**UMKC Hackathon Spring 2017<br>**
**Use Case U13: Food Game<br>**
**Team Code Crunchers:<br>**
Sandeep Pabolu, Nancy Yang, Jackie Batson, Akhila Katta<br><br>

[Source code here](https://github.com/jbvx8/hackathon/tree/master/Source)<br>
[Powerpoint here](https://github.com/jbvx8/hackathon/tree/master/Documentation)<br>
[Video here](https://www.youtube.com/watch?v=EY_TFPBQ30k&feature=youtu.be)<br><br>

## UI Design by Sandeep Pabolu:

## Image Analysis by Nancy Yang:

I created 3 categories for food (due to the training time, laptop RAM limitation). 
All the food picture are real pictures taken from actual fast food restaurant. Database downloaded from Pittsburgh Fast-Food Image Dataset.

3 food categories: hamburger, sub (submarine sadwich), and salad.

For training, at step 199, the accuracy reached 100%.
![](https://github.com/jbvx8/hackathon/blob/master/Source/Hackathon/TensorFlow/Screenshot%20from%202017-04-16%2016-35-38.png)

For identify food image, the result is (for an actual hamburger picture): 

hamburger (score = 0.98475)
sub (score = 0.01232)
salad (score = 0.00293)

Result screenshot:

![](https://github.com/jbvx8/hackathon/blob/master/Source/Hackathon/TensorFlow/Screenshot%20from%202017-04-16%2016-58-47.png)

Testing image:
![](https://github.com/jbvx8/hackathon/blob/master/Source/Hackathon/TensorFlow/img_1205thumb.jpg)

Food image categories screenshots:

Salad, 83 pictures.
![](https://github.com/jbvx8/hackathon/blob/master/Source/Hackathon/TensorFlow/Screenshot%20from%202017-04-16%2016-53-43.png)

Sub, 184 pictures.
![](https://github.com/jbvx8/hackathon/blob/master/Source/Hackathon/TensorFlow/Screenshot%20from%202017-04-16%2016-53-58.png)

Hamburger, 44 pictures.
![](https://github.com/jbvx8/hackathon/blob/master/Source/Hackathon/TensorFlow/Screenshot%20from%202017-04-16%2016-54-09.png)


## Nutrition Analysis by Jackie Batson:
This analysis begins after the user’s image has been identified by the TensorFlow model.  It assumes that we have a string name for the food, e.g. “cheeseburger”, from the model.  I subbed in example strings before image classification was done.  Here are some examples:<br><br>
![](https://github.com/jbvx8/hackathon/blob/master/Documentation/Screenshots/nutritionResultsApple.png)<br><br>

The input from the food classification output is “apple”, shown at the top.  A nutritional breakdown, including calories, is then shown, powered by the [Nutritionix API](https://developer.nutritionix.com/docs/v1_1).  I then analyzed the nutritional results, anything less than 5% daily value is low and greater than 20% dv is high.  Healthy foods are high in vitamins, calcium, and fiber and low in saturated fats, cholesterol, and sodium.  I decided that if a food had at least two healthy traits and more healthy than unhealthy traits, it is a healthy food.  If it has two or more unhealthy traits and more unhealthy than healthy traits, it is a junk food.  Otherwise, it is a neutral food.  Below are the results for "doughnut":<br><br>

![](https://github.com/jbvx8/hackathon/blob/master/Documentation/Screenshots/nutritionResultsDoughnut.png)<br><br>

I created a simple UI, any enhancements provided by Sandeep. <br><br>

## Review Analysis by Akhila Katta:
In this section I have used Four square Api to retrieve some of the top useful reviews about a particular food and  made sentiment analysis for that top reviews  and displayed is positive or negative. And also displayed the most  rated places for that particular food.
Sentiment analysis is done only on few of reviews and not on all the reviews provided by all the users so the sentiment analysis may change if all the reviews are considered.
[[https://github.com/jbvx8/hackathon/blob/master/Documentation/Screenshots/review.PNG]]



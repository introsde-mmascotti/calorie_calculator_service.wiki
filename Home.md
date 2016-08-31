#Calorie Calculator Service
This RESTful webservice calculates the BMR (basal metabolic rate) and the daily recommended calory intake using the Harris Benedict equation (see https://en.wikipedia.org/wiki/Harris%E2%80%93Benedict_equation).

##BMR

BMR = (10 * weight) + (6,25 * height) - (5 * age)

for men: BMR + 5  
for women: BMR - 161

##Recommended daily intake
Multiplies the obtained BMR value with a physical activity factor (PAL - factor). The PAL factor indicates how active a person is.

##How to invoke  
Base url on Heroku: ``` https://isdemm-calcalc.herokuapp.com ```  
All listed url parameters are mandatory; if one is missing a *400 - Bad request* is returned.  

```GET /harris-benedict/bmr?sex=f&weight=60&height=160&age=66 ```  
Calculates the BMR in kcal. The parameter in the url are the following:
* sex: ```f``` for women, ```m``` for man 
* weight: the weight in kg 
* height: the height in cm
* age: the age in years

```GET /harris-benedict/recommended_intake?sex=f&weight=60&height=160&age=66&activity=1.0 ```  
Calculates the recommended daily calory intake in kcal. The parameter in the url are the following:
* sex: ```f``` for women, ```m``` for man 
* weight: the weight in kg 
* height: the height in cm
* age: the age in years
* activity: the PAL factor (see "Step 2" in the [Wikipedia article](https://en.wikipedia.org/wiki/Harris%E2%80%93Benedict_equation))

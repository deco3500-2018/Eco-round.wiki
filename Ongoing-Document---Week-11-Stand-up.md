# Stand Up 2	

## The Concept 

Based on the previous work (including researches, discussions, and interviews) we have done, our group aim to help the victims to cope with the negative effects by the physical sexual harassment. The researches state that the sexual harassment happened on females in a high rate, as well as it happened mostly in the entertainment places. Hence, we narrowed down the target audience to females who experienced physical sexual harassment in entertainment places. 

After that, the primary idea is to design a product to help the victims cope with the negative impacts from sexual harassment. The design could be a mobile application to communicate with other victims. It could be a physical device that satisfies their needs if they experienced sexual harassment. The results of interviews help to have a design direction to design a physical device, since the victims were not willing to use social media, phone, websites after the sexual harassment. Also, the interviews figured out a large part of the victims felt shame to speak out to their friends and have mental shadows in a long time. Finally, we would like to design a special pillow called “hug pillow” to help the victims recovery mentally.

The pillow has both non-technological features and technological features. For the non-technological features, the texture, smell, color, and shape of the pillow would be considered. A kind of soft material that brings the great tactility, the peaceful and comfort lavender smell that makes the users calm down, the light purple color that provides an excellent visual experience, letter “J”-shaped with the curve that looks like someone is hugging the user and bring the sense of safety to users, will be selected in order to create a peaceful, ease, and safe environment for them, enhance the user experience in the meantime.

For technological features, there is a sensory inside the pillow to monitor heart beats. That is the most important part of the pillow. The frequency of heart beats will be predicated into one of the three levels: low heart beats, normal heart beats, and high heart beats. The different levels of heart beats impact the actions that the pillow takes. When the heart beats of user is quite low, the pillow judges the victim had only experienced slight sexual harassment and user is not so impacted by it. So the pillow will play light music automatically at the beginning, then the pillow start to heat for a “warm hug”. Also, the users have choice to listen to the other’s experiences in the similar levels as the users. They are not allow to listen to the other’s experiences of serious sexual harassment. When the heart beats of user is normal, the users are not 100% the victims. They might be the normal people. This is also the limitation of the design that we cannot recognise the user is the victim or not. In the situation, the users have their own choice to listen to the music, pillow vibrates to communicate with the users, as well as the heat up for a “warm hug”. They are free to choose any one or together. When the heart beats of user is quite high, the pillow judges the victim had experienced serious sexual harassment and the user is very impacted by it. It already resulted mental damage for the user. Firstly, the pillow will vibrate to provide massage for the users to help them relax. If they still cannot calm down, they are allowed to listen to the other’s experience, or listen to the light music. However, they are only allowed to listen to the similar serious level of the experience.



## Research On Different Form used for prototype   (Ingrid)
### Different Form 1 - Makey Makey
#### How can we use this ?
#### Strength
#### Limitation
### Different Form 2 - Arduino
#### How can we use this ?
#### Strength
#### Limitation
### Different Form 3 - ??? (research one more what we could use)
#### How can we use this ?
#### Strength
#### Limitation

## Usage of Arduino (Hayley)
### Description
Based on the research of various prototype techniques mentioned above, our group decided to use Arduino to implement the first round of prototype. As dissected in the workflow diagram from the last stand up as well as the concept section in the beginning, basically we need to achieve three main functions including heart beat detecting, vibration, sound effect and heating. For this round of prototype, we would like to include heart beat detecting and vibration as detecting users' heart beat is the starting point and vibration is a powerful way to comfort users.

### Heart beat detecting
- Description
We implemented this function by connecting the pulse sensor to Arduino. The following image is the sensor that we use.
![Pulse sensor](https://user-images.githubusercontent.com/42561134/46571135-431f4900-c95f-11e8-9a70-68a61492d5bd.JPG)

- Device Connection
"S" on pulse sensor connect to "A0" on Arduino;
"+" on pulse sensor connect to "5V" on Arduino;
"-" on pulse sensor connect to "GND" on Arduino.
![2]((https://user-images.githubusercontent.com/42561134/46571154-a7420d00-c95f-11e8-8b1c-61eb27c49832.JPG))
![1](https://user-images.githubusercontent.com/42561134/46571153-a5784980-c95f-11e8-94ee-edc115f65c2c.JPG)

- Corresponding Code
![code](https://user-images.githubusercontent.com/42561134/46571164-cb9de980-c95f-11e8-8aad-aa6989c48472.png)

- Testing Results
After it was launched, by using the serial plotter, there appeared a relatively steady line.
![r1](https://user-images.githubusercontent.com/42561134/46571182-0e5fc180-c960-11e8-9308-c7a1cfa60c58.png)
And by using serial monitor, the results showed like the following.
![r11](https://user-images.githubusercontent.com/42561134/46571194-30594400-c960-11e8-8aca-118579b9e55c.png)

When putting our finger on the sensor, by viewing through serial plotter and monitor, we received the following results.
![r2](https://user-images.githubusercontent.com/42561134/46571208-68f91d80-c960-11e8-9074-54e109c997c5.png)
![r22](https://user-images.githubusercontent.com/42561134/46571209-6ac2e100-c960-11e8-91f9-f87de71742b6.png)

* A short video for better illustration: https://www.youtube.com/watch?v=LdNGqE3xEb
### Vibration
- Description
- Device Illustration
- Corresponding Code
- Testing Results

## The Testing Approach  (Rossie)
### The Purpose
### Process
- Preparation
prepare questions, why those questions, what you are testing by asking questions.

- During (Dorothy)

Observation

- After


## Evaluation Analysis

results screenshot, analyse results

## Future Improvement

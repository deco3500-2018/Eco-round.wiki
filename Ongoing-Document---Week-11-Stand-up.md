# Stand Up 2	

## The Concept 

Based on the previous work (including researches, discussions, and interviews) we have done, our group aim to help the victims to cope with the negative effects by the physical sexual harassment. The researches state that the sexual harassment happened on females in a high rate, as well as it happened mostly in the entertainment places. Hence, we narrowed down the target audience to females who experienced physical sexual harassment in entertainment places. 

After that, the primary idea is to design a product to help the victims cope with the negative impacts from sexual harassment. The design could be a mobile application to communicate with other victims. It could be a physical device that satisfies their needs if they experienced sexual harassment. The results of interviews help to have a design direction to design a physical device, since the victims were not willing to use social media, phone, websites after the sexual harassment. Also, the interviews figured out a large part of the victims felt shame to speak out to their friends and have mental shadows in a long time. Finally, we would like to design a special pillow called “hug pillow” to help the victims recovery mentally.

The pillow has both non-technological features and technological features. For the non-technological features, the texture, smell, color, and shape of the pillow would be considered. A kind of soft material that brings the great tactility, the peaceful and comfort lavender smell that makes the users calm down, the light purple color that provides an excellent visual experience, letter “J”-shaped with the curve that looks like someone is hugging the user and bring the sense of safety to users, will be selected in order to create a peaceful, ease, and safe environment for them, enhance the user experience in the meantime.

For technological features, there is a sensory inside the pillow to monitor heart beats. That is the most important part of the pillow. The frequency of heart beats will be predicated into one of the three levels: low heart beats, normal heart beats, and high heart beats. The different levels of heart beats impact the actions that the pillow takes. When the heart beats of user is quite low, the pillow judges the victim had only experienced slight sexual harassment and user is not so impacted by it. So the pillow will play light music automatically at the beginning, then the pillow start to heat for a “warm hug”. Also, the users have choice to listen to the other’s experiences in the similar levels as the users. They are not allow to listen to the other’s experiences of serious sexual harassment. When the heart beats of user is normal, the users are not 100% the victims. They might be the normal people. This is also the limitation of the design that we cannot recognise the user is the victim or not. In the situation, the users have their own choice to listen to the music, pillow vibrates to communicate with the users, as well as the heat up for a “warm hug”. They are free to choose any one or together. When the heart beats of user is quite high, the pillow judges the victim had experienced serious sexual harassment and the user is very impacted by it. It already resulted mental damage for the user. Firstly, the pillow will vibrate to provide massage for the users to help them relax. If they still cannot calm down, they are allowed to listen to the other’s experience, or listen to the light music. However, they are only allowed to listen to the similar serious level of the experience.



## Research On Different Form used for prototype   (Ingrid)
### Different Form 1 - Makey Makey
![](https://cdn.sparkfun.com/r/600-600/assets/0/3/9/2/7/52e943cdce395f42108b4569.png)

The standard version of the Makey Makey consists of a mini-B USB cable, jumper wires, alligator clip cables and ''alligator-bait'' connectors. The Makey Makey is a two-sided circuit board. The first side has 6-inputs: the up/down/left/right arrow keys, the space bar and the mouse left click.

![](https://cdn.sparkfun.com/assets/b/0/0/9/1/52e94391ce395fb9278b4567.png)

The pins on the second side are all applicable to "jumper-wire' connectors. There are 12 more keys: W, A, S, D, F, and G on the keyboard side. The bottom header has six ground outputs, while the top header is an expansion header. There are also a few LEDs on the back to indicate if a mouse or keyboard key is pressed.

#### Getting started with Makey Makey
1. Windows/Mac/Linux Installation
To update driver software.
Details of Installation refers to https://learn.sparkfun.com/tutorials/makey-makey-quickstart-guide#installing-the-board
2. Makey Key-Making Materials
Some sort of conductive material such as fingers, bananas, and pencil scratchings are used as the computer input. Using either alligator or jumper wires to make a connection to a Makey Makey earth. Last, to activate the circuit by connecting between the conductive material and the ground input.
3. Adding more keys, Using the back
No further ground connections are necessary. Simply add more alligator clips to other Makey Makey inputs and connect another end of the alligator clip to a key material.
#### Strength
1. Accessibility
：It is an electronic invention kit which allows everyone to connect the conductive material to a computer program. This device is a good tool for beginners of experiencing invention.
2. HC Interaction
：It is very applicable to both physical and computer interaction. Highly used in term of human-computer interactive programs such as games.
3. Sensibility
：It's very sensitive for physical interactions even though the electric current is small.
4. Non-programing
:No programming knowledge needed.

#### Limitation
1. Non-statistics
: Since there is no need to install any software while using Makey Makey, some statistics based prototypes are not applicable to this tool.

### Different Form 2 - Arduino
#### How can we use this ?
#### Strength
#### Limitation
### Different Form 3 - Raspberry Pi
#### How can we use this ?
#### Strength
#### Limitation

## Usage of Arduino (Hayley)
### Description
Based on the research of various prototype techniques mentioned above, our group decided to use Arduino to implement the first round of prototype. As dissected in the workflow diagram from the last stand up as well as the concept section in the beginning, basically we need to achieve three main functions including heart beat detecting, vibration, sound effect and heating. For this round of prototype, we would like to include heart beat detecting and vibration as detecting users' heart beat is the starting point and vibration is a powerful way to comfort users.

### Heart beat detecting
- Description

We implemented this function by connecting the pulse sensor to Arduino. The following image is the sensor that we use.

![sensor](https://user-images.githubusercontent.com/42561134/46571295-ce99d980-c961-11e8-95ff-e477bf243629.JPG)

- Device Connection

"S" on pulse sensor connect to "A0" on Arduino;

"+" on pulse sensor connect to "5V" on Arduino;

"-" on pulse sensor connect to "GND" on Arduino.

![connect](https://user-images.githubusercontent.com/42561134/46571302-ff7a0e80-c961-11e8-82d5-fda77565a794.JPG)

- Corresponding key Code

  Serial.begin(9600);

  Serial.println(analogRead(A0));

- Testing Results

After it was launched, by using the serial plotter, there appeared a relatively steady line.

![r1](https://user-images.githubusercontent.com/42561134/46571182-0e5fc180-c960-11e8-9308-c7a1cfa60c58.png)

And by using serial monitor, the results showed like the following.

![r11](https://user-images.githubusercontent.com/42561134/46571194-30594400-c960-11e8-8aca-118579b9e55c.png)

When putting our finger on the sensor, by viewing through serial plotter and monitor, we received the following results.

![r2](https://user-images.githubusercontent.com/42561134/46571208-68f91d80-c960-11e8-9074-54e109c997c5.png)
![r22](https://user-images.githubusercontent.com/42561134/46571209-6ac2e100-c960-11e8-91f9-f87de71742b6.png)

Note: A short video for better illustration: https://www.youtube.com/watch?v=LdNGqE3xEb4

### Vibration
- Description
- Device Illustration
- Testing Results

## The Testing Approach  (Rossie)
### Testing Agenda

Since the primary function of “Hug Pillow” is to provide treatment based on the frequency of heartbeat detected, the most prior task is to make the heartbeat detection work. Based on the 3 stages, low rate of heartbeat, normal rate heartbeat and high rate of heartbeat we aim to set, we realised that we don’t know if low heart beat would indicate they feel really calm and nice and high heartbeat would mean they are stressed out or feeling bad. Therefore, we would like to conduct test with females having low rate of heart beat, normal rate of heartbeat and high rate of heart beat, and observe their emotional status then decision would be made to determine if the different level of heart beat would represent its corresponding emotional status. To make sure they are showing the real emotional status, a short interview or questionnaire would be conducted to investigate further the relation between different level of heart beat and its emotional status. 

Secondly, based on the research paper we have found, physical comforting such as vibration is able to help victims to relax, calm down their stretched emotional state. (need citation) However, there are many different kinds of vibration, some of them are able to produce comfort, some of them are acting as companion. We do not know which type of vibration could help them the best. Therefore, we would like to test on the different physical or even emotional support that different types of vibration conveyed.

### Process

In order to find out the relationship between the different level of heartbeat and its corresponding emotional status, we managed to invite a total of 10 females who have experienced physical sexual harassment in entertainment places within the most recent half year, as we want to make sure that the physical sexual harassment experience is still fresh and could be recalled easily. We started to conduct our test by asking them to rest one of their arm on the table and relaxed, then we put on the heartbeat sensor onto their resting hand waist. Allow for 5 second of stabilization then we started to record the number of heartbeat in a minute. While conducting the experiment, we did a short questionnaire with them to understand their situation. The 5W and 1H questions are asked:

1.	When did that happen?
2.	Where did it happen?
3.	What had happened?
4.	Who is/are the person involved in this case?
5.	How did it happen?

Then, we asked them to rate the severity of the case they have experienced from 1 to 10 where 1 is not severe at all and 10 is the most severed case. We did not set a standard for what is considered to be not severe at all or the most severed case because according to the research we have covered due to the different educational, economic and cultural background, people would have different mind-set of what is considered to be a physical sexual harassment and its severity. 


By conducting the interview and questionnaire with participants during the experiment, we want to observe their emotional state while they were recalling the case, based on the following criteria,
 
1.	Facial expression
2.	Intonation
3.	Attitudes towards their case
4.	The way they narrative their story

And most importantly looking out for the heartbeat rate changes while they are talking about certain parts of the case. Then different changes of heart rate are used for evaluation and analysis. 

The second part of the experiment is on the preference of vibration pattern. 

## Testing Results

In this section we are going to document key information that relevant to our testing agenda. The first table would be about their sexual harassment experience, then followed by corresponding observations in realating to the four area mentioned above. Lastly, Statistics about heart beats, preferred vibration.

In addition, according to the biological definition of heartbeat, on average, the human heart beats about 70 times a minute. A normal adult heart rate can vary from 60-100 beats, thus our group have decided that

Low heart rate < 70 times/min
Normal heart rate = 70 - 80 times/min
High heart rate > 80


|   | Participant 1 |
| ------------- | ------------- |
| When  |   |
| Where  |   |
| What  |   |
| Who  |   |
| How  |   |

| Observation  | Participant 1 |
| ------------- | ------------- |
| Facial Expression  |   |
| Intonation |   |
| Attitude towards
the experience  |   |
| The way they 
narratives |   |

| Observation  | Participant 1 |
| ------------- | ------------- |
| Heart Rate  | 62 beats/min  |
| Preferred Vibration |   |
| Reasons  |   |



## Evaluation Analysis


- Low Heart Rate

- Normal Heart Rate

- High Heart Rate

## Future Improvement

+
## References

1. Reference on how to use Adafruit DRV2605L Haptic Motor Controller
https://cdn-learn.adafruit.com/downloads/pdf/adafruit-drv2605-haptic-controller-breakout.pdf
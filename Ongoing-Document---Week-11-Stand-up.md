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

#### Makey Makey Works With Unity.
1. Connections
Some key material such as fingers, bananas, and pencil scratchings are used as computer input. Using either alligator or jumper wires to make a connection to a Makey Makey earth. Last, to activate the circuit by connecting between the conductive material and the ground input.
2. Coding maps the Makey Makey with the following keys
Up/ Down/ Left/ Right/ W/ A/ S/ D/ Space
3. Press the key materials to perform the tasks on the computer.
#### Strength
1. Accessibility
：It is an electronic invention kit which allows everyone to connect the conductive material to a computer program. This device is a good tool for beginners of experiencing invention.
2. HC Interaction
：It is very applicable to both physical and computer interaction. Highly used in term of human-computer interactive programs such as games.
3. Sensibility
：It's very sensitive for physical interactions even though the electric current is small.
4. Non-programing
: No programming knowledge needed.

#### Limitation
1. Non-statistics
: Since there is no need to install any software while using Makey Makey, some statistics based prototypes are not applicable to this tool.
2. Non-complicated interactions
: It lacks applications of a variety of sensors, supports of complicted logical complies and muti-level human-computer interactions.


### Different Form 2 - Arduino
![Pulse sensor Arduino hookup](http://www.theorycircuit.com/wp-content/uploads/2016/08/arduino-pulse-sensor.png)
The diagram above shows the "Pulse Sensor Arduino Hookup". The optical heart rate sensor implements a noise cancellation circuitry which enables reliable pulse readings. 
#### Detecting Heart Rate
1. Connections : The sensor’s power supply pins are connected to the Arduino board supply pin as Red – 5V, Black – GND and Purple – A0 (analog input 0) its over. This Analog input reading can be displayed in a serial terminal of Arduino IDE, or it can be drawn as a pulse by using Processing IDE.

2. Setting up IDE to connect an Arduino board to computer by a USB cable. Do this by click Tools > Board > Arduino Uno

3. Typing up code to complie and then uploading to the Arduino board's memory.
// Variables 

int pulsePin = A0; // Select the input pin for the potentiometer

int blinkPin = 13; // pin to blink led at each beat

int fadePin = 5; // pin to fading blink at each beat;

int fadeRate = 0; // used to fade LED on fadePin.

// These variables are used during the interruption service routine

volatile int BPM; // int that holds the heart beat value.

volatile int Signal; // int that holds raw Analog input data on pin 0, the PulseSensor's Purple pin.

violatile int IBI = 600; // int holds thetime interval between beats

volatile boolean Pulse = false; // a heartbeat is not sensed

violatile boolean QS = false; // either a pulse is not found or BPM is not updated

4. Download Code from circutio.io to test each components using serial monitor.
5. Generate a real-time grapgh of the serial data by serial plotter 

#### Strength
1. Heaps of Micro-controllers such as pulse sensor, warmth sensor and timer.
2. It's easy to start with because the Arduino language is a combination of C/C++ and all the Arduino libraries.
Strength
3. It's applicable of complicated interactions.

#### Limitation:
1. It lacks an in-circuit-debugger.
2. It can be expensive if a project needs a lot of micro-controllers.

### Different Form 3 - Raspberry Pi
![Raspberry Pi](https://cms-assets.tutsplus.com/uploads/users/228/posts/20051/image/2%20motors%20full.png)
#### Vibration Prototyping
1. Assembling the circuit: Connect up the power supply (Two red wires) and ground wires (Six black cables). Adding three wires from the GPIO pins to the L293D (Two yellow wires and one green). Setting up the first motor [Motor-wire 1 > L293D -pin3] and [Motor-wire 2 > L293D -pin6] and the second motor in a similar way but with three additional wires from GPIO to L293D (Three pink cables)
2. To turn motors on writing the following Python code on a program called Nano. Also, double-click LXTerminal on the desktop to get the engines work.

import RPi.GPIO as GPIO

from time import sleep
 
GPIO.setmode(GPIO.BOARD)

 
Motor1A = 16

Motor1B = 18

Motor1E = 22
 
GPIO.setup(Motor1A,GPIO.OUT)

GPIO.setup(Motor1B,GPIO.OUT)

GPIO.setup(Motor1E,GPIO.OUT)

 
print "Turning motor on"


GPIO.output(Motor1A,GPIO.HIGH)

GPIO.output(Motor1B,GPIO.LOW)

GPIO.output(Motor1E,GPIO.HIGH)
 

sleep(2)
 

print "Stopping motor"

GPIO.output(Motor1E,GPIO.LOW)

 
GPIO.cleanup()

3.To make motors spin, a new script calling "motorback.py" is created. 

![](https://cms-assets.tutsplus.com/uploads/users/228/posts/20051/image/Truth%20Table.png)

Conditions to spin the motor.
#### Strength
1. Performing a more complicated task such as driving a robot.
2. Doing intense calculations as for Bitcoins
3. It is the best-used while needs a full-fledged computer.
4. It's able to run multiple programs.

#### Limitation
1. It's more complicated to use than an Arduino.
2. It does not indicate data by a graph.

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

In order to find out the relationship between the different level of heartbeat and its corresponding emotional status, we managed to invite a total of 10 females who have experienced physical sexual harassment in entertainment places within the most recent half year, as we want to make sure that the physical sexual harassment experience is still fresh and could be recalled easily. We started to conduct our test by asking them to rest one of their arm on the table and relaxed, then we put on the heartbeat sensor onto their resting hand waist. Allow for 5 second of stabilization then we started to monitor the number of heartbeat throughout the experiment. Then an average of heart beats was recorded in the table in the results section. While conducting the experiment, we did a short questionnaire with them to understand their situation. The 5W and 1H questions are asked:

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
| When  | Around beginning of September  |
| Where  | At bars drinking with friends  |
| What  | Bar tender holding on to my hand while passing me the drinks, he refused to let me go  |
| Who  | Bar Tender who works in the bar  |
| How  | When I ordered a drink from the counter, the male bar tender talked to me very passionate and he wanted to shake hand with me, just like knowing a new friend. I agreed and shake hand with him but when I want to let it go, he did not show any signs of letting off and keep holding on to my hand and talked to me with random stuff continuously.   |

| Observation  | Participant 1 |
| ------------- | ------------- |
| Facial Expression  | - not much expression, with a little awkward on face - shocked  |
| Intonation | - Flat  |
| Attitude towards the experience  | - Calm throughout - A little helplessness  |
| The way she narratives |  - First person, active voice - As if the story isn't happened to her |

| Participant 1  | Statistics |
| ------------- | ------------- |
| Heart Rate  | 62 beats/min  |
| Severity  | 3  |
| Preferred Vibration |   |
| Reasons  |   |

|   | Participant 2 |
| ------------- | ------------- |
| When  | Several months ago  |
| Where  | In a club at Fortitude Valley |
| What  | Someone touched my ass when I was dancing  |
| Who  | A strange man I have never seen before  |
| How  | When I went to the club, I was dancing at that time. A strange man passed by from the backward, and he touched my ass. I looked back and stared at him, but he kept putting his hand on my ass continuously, until my friends shouted to him. He laughed and get out of the bar.  |

| Observation  | Participant 2 |
| ------------- | ------------- |
| Facial Expression  | Peaceful and no expressions on face |
| Intonation | Flat  |
| Attitude towards the experience  | Clam since it passed |
| The way she narratives | First person, with flat voice |

| Participant 2  | Statistics |
| ------------- | ------------- |
| Heart Rate  | 67 beats/min  |
| Severity  | 5  |
| Preferred Vibration |   |
| Reasons  |   |

|   | Participant 3 |
| ------------- | ------------- |
| When  | One month ago  |
| Where  | In the clubs mostly in Fortitude Valley |
| What  | Someone called her in the dirty words several times in the clubs |
| Who  | Strangers only met in clubs |
| How  | When she was drinking in the clubs, sitting near the counter. There was a drunk male came to the counter and ordered another drink. He expressed he was willing to buy she a drink, but she rejected. Then the man started to say some dirty, indecent words to her. She was shocked that wasn't the only one she met.|

| Observation  | Participant 3 |
| ------------- | ------------- |
| Facial Expression  | Accusing and angry |
| Intonation | Agitated  |
| Attitude towards the experience  | So angry and feel offensive |
| The way she narratives | First person and impactful |

| Participant 3  | Statistics |
| ------------- | ------------- |
| Heart Rate  | 78 beats/min  |
| Severity  | 7  |
| Preferred Vibration |   |
| Reasons  |   |

|   | Participant 4 |
| ------------- | ------------- |
| When  | Yesterday  |
| Where  | A small bar in West End |
| What  | A customer kept staring at her chest with wretched laugh  |
| Who  | Another customer in the bar  |
| How  | She went a small bar in West End and drunk a lot. Another customer sitting in front table of her always looked her, with the wretched laugh. She felt a bit uncomfortable at the beginning. However, the man kept looking for nearly half an hour and tried to communicate with her. |

| Observation  | Participant 4 |
| ------------- | ------------- |
| Facial Expression  | no expressions on face|
| Intonation | Calm voice  |
| Attitude towards the experience  | feel offensive |
| The way she narratives | First person, seems no other impacts on her |

| Participant 4  | Statistics |
| ------------- | ------------- |
| Heart Rate  | 79 beats/min  |
| Severity  | 5  |
| Preferred Vibration |   |
| Reasons  |   |

|   | Participant 5 |
| ------------- | ------------- |
| When  | Last weekend  |
| Where  | In the Karaoke in Sunnybank|
| What  | A man touched my chest and used some dirty words  |
| Who  | A man came out from the Karaoke  |
| How  | Last week, she went to Karaoke with my friends in Sunnybank because of the mid break. When she was waiting for her friends, standing outside the Karaoke but still near the entrance, there is a man coming out, passed by her and touch her chest suddenly. She was amazed and confused why the man touched her.  |

| Observation  | Participant 5 |
| ------------- | ------------- |
| Facial Expression  | A bit shameful |
| Intonation | Shaking voice  |
| Attitude towards the experience  | Feel offensive, upset,  and shameful|
| The way she narratives | First person, seems impacting her in a trend |

| Participant 5  | Statistics |
| ------------- | ------------- |
| Heart Rate  | 72 beats/min  |
| Severity  | 4  |
| Preferred Vibration |   |
| Reasons  |   |


|   | Participant 6 |
| ------------- | ------------- |
| When  | Two months ago  |
| Where  | A club in Fortitude Valley |
| What  | A man groped her from waist to the thigh. |
| Who  | A man in club never seen before  |
| How  | She planned to celebrate her birthday and went to a club in Fortitude Valley with her friends. After 3 a.m., her friends all went back home, only she was still in the club. She danced, and a man came to her inviting her to dance together. She agreed, but this guy groped her from the waist to the thigh during the dancing. Except this, the guy also didn't allow her to go, until this guy went to the toilet. And she ran out. |

| Observation  | Participant 6 |
| ------------- | ------------- |
| Facial Expression  | Anxious and shy  |
| Intonation | Excited and shameful  |
| Attitude towards the experience  | Still as a reminder in her life |
| The way she narratives | First person - it very impacted her |

| Participant 6  | Statistics |
| ------------- | ------------- |
| Heart Rate  | 88 beats/min  |
| Severity  | 3  |
| Preferred Vibration |   |
| Reasons  |   |

|   | Participant 7 |
| ------------- | ------------- |
| When  | A Friday's night on a week ago  |
| Where  | The female toilet  |
| What  | A few drunk men were outside of the bathroom cubical and were asking her out with insulting language  |
| Who  | Drunk men  |
| How  | In the break of a business meeting, I went to the bathroom and then some things unpleasant happened while I went out the bathroom. A few drunk men were outside of the bathroom cubical and were asking me out with insulting language. Inevitably, they touched my body because of the narrow corridor and unconscious mind    |

| Observation  | Participant 7 |
| ------------- | ------------- |
| Facial Expression  | - Scared and Shock -   |
| Intonation | - Low and Nervous   |
| Attitude towards the experience  | - Desperate and Depressed -   |
| The way she narratives |  - First person -  |

| Participant 7  | Statistics |
| ------------- | ------------- |
| Heart Rate  | 113 ~ 115 beats/min  |
| Severity  | 8  |
| Preferred Vibration | Light  |
| Reasons  | Calm down  |

|   | Participant 8 |
| ------------- | ------------- |
| When  | Serval Years Ago  |
| Where  | Dancing among people  |
| What  | A strange was tearing my clothes and touching breast  |
| Who  | A strange man  |
| How  | I remember I went to the bar with my friends that day. When time closed to the midnight, more and more people dancing and shouting. My friend and I were motivated to join them but were separated among the crowds. Everything was fine at the beginning, until a strange man approached to me, teared my clothes and touched my body. It was not noticeable for others because of the dark and noisy environment. I was so helpless and almost cried. Finally, I got a chance of running away   |

| Observation  | Participant 8 |
| ------------- | ------------- |
| Facial Expression  | - Painful frown -   |
| Intonation | - non-continuous   |
| Attitude towards the experience  | - Can not get over it -   |
| The way she narratives |  - First person - The awful memory becomes overwhelming when she see relevant key words |

| Participant 8  | Statistics |
| ------------- | ------------- |
| Heart Rate  | 112 beats/min  |
| Severity  | 8 |
| Preferred Vibration | No Vibration  |
| Reasons  |  quite environment makes her feel safe |

|   | Participant 9 |
| ------------- | ------------- |
| When  | Two years ago  |
| Where  | In the corner of a bar  |
| What  | Sexual misconduct while she was drunk and unconscious  |
| Who  | Unknown man  |
| How  | I was dumped by my boyfriend in the bar. I was furious to pushing him out of bar but said never wanna see him again. he went away but I stayed and drunk uncountable bottles of alcohol. I wanted to get very drunk and forgot everything. I knew there was someone getting intimated to me but I didn't stop. My mind was crazy and then I did something most regretting in my life. I kindly hooked up with someone that night. I can't forgive myself that I didn't respect myself   |

| Observation  | Participant 9 |
| ------------- | ------------- |
| Facial Expression  | - Sad -   |
| Intonation | - Crying  |
| Attitude towards the experience  | - Regretted - Self blame   |
| The way she narratives |  - First person -  |

| Participant 9  | Statistics |
| ------------- | ------------- |
| Heart Rate  | 80 beats/min  |
| Severity  | 9  |
| Preferred Vibration |  Gentle |
| Reasons  | She wants feel someone besides her  |

|   | Participant 10 |
| ------------- | ------------- |
| When  | Two months ago  |
| Where  | Passing by a bar  |
| What  | A drunk man tried to pull her inside the car and kissed her  |
| Who  | A drunk man  |
| How  | I took off work at 10:30 pm that night. Since my home was pretty close to the working place, I decided to walk home. There was small bar I had to pass to get home. A drunk man came out of the bar and followed by. I tried to walk as slow as possible to let him get ahead but he was always behind me. As we turned into street where he parked his car, he pulled the car door and tried to push me inside. He grabbed my head and kissed me. I was so scared and uttering for help. He tried to stop me shouting. Fortunately, two girls passed by saved me form him and sent me home   |

| Observation  | Participant 10 |
| ------------- | ------------- |
| Facial Expression  | - not much expression, with a little awkward on face - Peaceful   |
| Intonation | - Flat  |
| Attitude towards the experience  | - Calm throughout - |
| The way she narratives |  - First person - |

| Participant 10  | Statistics |
| ------------- | ------------- |
| Heart Rate  | 75 beats/min  |
| Severity  | 7  |
| Preferred Vibration |   |
| Reasons  |   |














## Evaluation Analysis


- Low Heart Rate

Based on our testing, 2 out of the 10 participants are accounted for having low heart rate, with one participant had 62 heartbeats/min and the other 67 heartbeats/min. This results are considered to be low heart rate and when we referring to their cases and observations, it supports that both of them are facing sexual harassment in entertainment places, they considered the severity of their cases as 3 and 5, which are not so severe, and is quite consistent with the low heart rate. In companion with the observation, both of them do not have much expression on the face, they are quite calm throughout and one of them are narrating it in a flat tone while the other are said as narrating someone else’s story. Therefore, for participants with low heart rate, we can conclude that the higher the heart rate, the more severe their cases are. 

- Normal Heart Rate

There are 3 out of 10 participants are accounted for having normal heart rate during our testing. Generally, the severity rating is increasing which are reasonable since their heart beat are considered to be normal. However, there is one participant with a heart beat 78 beats/min rated the severity to be 7, which is considerably high. From her experience, we knew that she had experienced molesting in club and a few times of verbal sexual harassment, she considered it to be quite offensive. From observation made, she is quite agitated while she was telling us her experience and she was very angry with the case she was facing, the way she told us her story are really accusing. She told us that it should not because we are women so it is a “of course” thing we should experience sexual harassment.
In general, the severity rating is still increasing with the increased heartbeat, most of them were being calm throughout and were saying it in a helpless of attitude as it was already happened and they can’t do anything to help with it. From the attitude they expressed, we felt they were quite offended from it and when we were trying to comfort them verbally, there is a change in attitude by changing to a higher tone, which means they felt more comfortable and stopped complaining about the experience they told us. For one of the participant with 79 heartbeats/min, we give her a hug afterwards, and her eye brown were unfolded with a smile can be seen from her face. Then we can see there is a slight decrease in heart beat to 76 heart beat for the rest of the time.  Therefore, in this section, we can have concluded that the more severe they have rated, the higher the heart beats. We also found out that verbal comforting from someone else that is listening to her experience enable her to relax and feel better. With physical comfort such as a hug, she felt even better. 

- High Heart Rate

There are total of 5 out of 10 participants that we encounter have a high heart rate while we were conducting the experiment. It tells us that half of the participants we had were having some sort of increase in heart rate while they were recalling about the bad experience they have encounter. It means that those experience have a negative impact on them to some extent, they might need some treatment to deal with it. Out of the 5 participants, in general there is an increase in severity with the increase in heartbeat, however there is one outlier that with a heart rate of 88 heartbeats/min only rated the severity to be 3. With reference to her story, we realised that it was here first time experience sexual harassment but she has heard a lot of similar stories and she thought that what she had experienced, frequent touch by different males in bars are normal compared with stories she heard of from her friends. She regarded cases such as rape, sexual abuse that are really causing physical damage to one’s body to be very severe. This is reasonable and logical as different people will have different perspective and thoughts on what considered to be sexual harassment and how severe it is. She was excited while she was saying this, her tones went up when she talked about the severe cases that she had heard of which indicated that she was nervous when telling us about such cases, her hear rate also increases to 95 at the same time. Then, it went down when she was talking about her own experience, however, we realised that her heart beat did not goes down. She remained anxious, she is quite shy about telling us her story so she might want to avoid others to hear it so to reduced her voice. 

The most extreme case we got here was 113 heartbeats/min with the severity to be rated as 8. She experienced something that quite unexpected, she was being harassed while she was in the female toilet. A few drunk men were outside of her toilet cubical and were asking her out with insulted language. She said she was really scared because she was in the middle of her business, shock was on her face, she still doesn’t believe she had experienced that while she was talking to us and her face get blushed a little with the highest heartbeats hit 115. She shared more about how she felt afterwards, she quickly went home and called her boyfriend, she was not comfort by her boyfriend even though her boyfriend tried to calm her down. She told us that her boyfriend only tried to protect her by telling her not to go there alone next time and cannot felt how she feel at the moment. She was really offended and sad when we were at this point, nervous and anxious can be seen as she prompt her shoulder up, so we also shared some of the stories we have heard of just as serious as hers and se quickly settled down and shown empathy to us. 

In conclusion, there is a positive correlation between heartbeats and severity rating. In general, the higher the heart rate, more likely the victim will rate the severity higher. Although there are some exceptional cases, we are still able to see a trend that when they were recalling about the bad experience, there is a negative impact on them, they are still feel uncomfortable with the memory. 

Furthermore, vibration is a great way for them to be relaxed and calm, from the decrease in heart rate we can conclude that they felt better with their preferred vibration patterns…

## Limitation & Future Improvement

+ Heart beat detector has to be taken when the user is at calm state (Exclude exercise, sports)
+ Due to different perception of view sexual harassment, the heartbeat sensor is very limited in detecting people that having a high heart rate but viewing the case to be normal or the experience have brought strong impact to the victim but heartbeat remained low.
+ Different mode of vibration pattern could be adopted and allow for switch in user's preference.
+ Vibrations are quite weak, more motors should be used. 

## References

1. Reference on how to use Adafruit DRV2605L Haptic Motor Controller
https://cdn-learn.adafruit.com/downloads/pdf/adafruit-drv2605-haptic-controller-breakout.pdf
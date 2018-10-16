## The Recap

In the last round of prototype, we tested on the relation between the different levels of heart beat and its corresponding emotional status indicated by the level of severity of the cases they have experienced. We found out there is a positive relation between them, it means that the higher the heart rate, more likely the victim will rate the severity higher, more offended they felt from the physical sexual harassment case they have experienced in entertainment places. 

## Why Vibration is essential in comforting people?

+ Research on how vibration can produce physical comfort

+ Why vibration can help women to calm down or secured after they experience sexual harassment?

+ Benefit of vibration in providing emotional support


## The Goals

In this round of prototype, we moved on to one of our main feature: vibration. We aim to find out users's preference on different level of vibration patterns. Users are categorised based on the three levels of heart beat, low, normal and high. Vibration patterns will be accessed based on the following three criterion:

1. Vibration Frequency
2. Vibration Length
3. Pressure of vibration 

The vibration frequency refers to the time of interval between each vibration motion; where vibration length refer to the time taken for one vibration to take place and the pressure of vibration refers to the amount of pressure produced by one vibration motion in a particular vibration pattern. Our group believed that it is essential to find out the preference of the three features mentioned above as according to the article fundamental of vibration(), it stated that the basic concept about vibration is the theory of vibration deals with the study of oscillatory motions of bodies and the forces associated with them. The first two criterion are about the oscillatory motions of bodies and the last criteria is about the force produced by a vibration.

It was originally planned that vibration will not be implemented to our "Hug Pillow" as it could produce a lot of comfort and mitigation for victims that who have experienced severe sexual harassment. However, from the testing we have done in the last round, we realised that even though the heart beat rate could be low, indicating that they might consider their experience to be "not so severe", it does not mean that there isn't any negative impact brought to them, they do not need any sort of comforting. Also, to analyse in depth, the type of support demand from low, normal and high heart beat might be different slightly. This implies that the need of vibration pattern could be different too. Therefore, we would like to find out the difference in preference of different types of vibration pattern between victims with low, normal and high level of heart beat.  

## Research on the chosen vibration patterns

There are hundreds of different vibration pattern exist in the world and every one of them are different in vibration frequency, vibration length. It is impossible to test all of the patterns, a few vibration patterns have been selected according to the research below.

- why these vibration are doing good for helping women to cope with sexual harassment in entertainment place
+ What frequency or vibration length does people like in giving them comfort and mitigation? Focus on frequency and vibration length

## Implementation of Vibration

### Vibration
- Description

We implemented this function by using the DRV2605L motor driver, which includes 117 basic pre-coded vibration modes. The following image is the driver that we use.

![chip](https://user-images.githubusercontent.com/42561134/46901518-317cfa80-cea5-11e8-8167-5a0caabed074.JPG)

- Device Connection

![vib](https://user-images.githubusercontent.com/42561134/46901538-6721e380-cea5-11e8-9ad1-0551c1b85201.JPG)

Connect Vin to the power supply with 5V;

Connect GND to power ground;

Connect the SCL pin to A5;

Connect the SDA pin to A4; 

- Corresponding code

As the motor driver has been equipped with pre-coded library, for the first prototype with our aim as testing main functions, we decided to use the basic sketch that the DRV2605L library has provided. Image illustration is as following.

![code](https://user-images.githubusercontent.com/42561134/46901595-3f7f4b00-cea6-11e8-801a-babf86e9c4f8.png)

- Testing Results

After it was launched, by using the serial monitor, we could see that the 117 types of built-in vibration modes are played automatically. And by placing our fingers on the vibration sensor, we could clearly feel the differences of each mode. An image illustration of serial monitor when it is launching is as following.

![monitor](https://user-images.githubusercontent.com/42561134/46901628-a4d33c00-cea6-11e8-982a-e8e12b82937f.png)

## Testing Process
### Testing Agenda

Based on the research paper we have found, physical comforting such as vibration is able to help victims to relax, calm down their stretched emotional state. (need citation) However, there are many different kinds of vibration, some of them are able to produce comfort, some of them are acting as companion. We do not know which type of vibration could help them the best. Therefore, we would like to test on the different physical or even emotional support that different types of vibration conveyed.

### Process

How is it conducted
### Testing Results


### Evaluation and Analysis
## Future Improvement and Limitation

+ Sample size is too small, conclusion is representative but not comprehensive
+ There are many external factors such as personality, emotional status at that period of time and challenges and things encountered before the test are all affecting the choice of vibration.
+ 

## Reference

+ Fundamental of Vibration: http://www.unife.it/ing/lm.meccanica/insegnamenti/meccanica-delle-vibrazioni/materiale-didattico/copy_of_a-a-2016-17-dispense-e-programma/03-rao_cap1-fundamentals-of-vibration.pdf

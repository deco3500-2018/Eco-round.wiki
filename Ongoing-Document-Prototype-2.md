## The Recap

What we have done in the last round

## The Goals

what we are going to do in this round and aim

## Research on the chosen vibration patterns

- why these vibration are doing good for helping women to cope with sexual harassment in entertainment place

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
## Reference
# Project Notes

## IMPORTANT
- I did not design or think of any of this. I used Copilot 100% of the process. However, I had to put it together myself, which was very difficult with my limited knowledge. However, it was very rewarding to see it work for the first time.
- The struggle I went through  cemented basic circuity knowledge in my head, like how GNDS need to be connected, how power should be off when moving/adding wires, and how a breadboard works, and what the pins on a UNO R3 are for.


## Problems
- UNO R3 board did not have two 5V pins, so I tried to use the 3V pin for the IR receiver, but didn't work. Next, I tried the ICSP 5V pin because I researched that it's connected to main 5V so it should work, but it didn't.
- Just decided to use a breadboard, so don't need multiple 5V pins. Don't like the way it looks, but it works. 
- IR remote was having weird troubles with not working, due to IR receiver not getting enough power I believe. Above explains that.
- The biggest problem is that the car moves opposite of what its supposed to. The button on the IR remote programmed to move it forward moved it backwards and the same for left and right. Maybe I flipped the wiring of the motors? Or is it a problem with the code? Issue with latter is that I did not save the code, so code is still on UNO R3, but can't get source code back. Could use AI to get new code and if it works properly, then the code was the problem. I'm guessing that's the problem. Haven't tried to debug yet because the wiring is very messy and annoying to do and, on the coding side, I use Copilot and it makes a lot of mistakes
- Wire stripping was very annoying for me. I either stripped too much or too little. The provided motor driver wires were too small and weren't able to fit in the wire stripper slots. Had to improvise through that, which took several hours.
- Twisting the same-side wires together was very annoying, as the amount of exposed copper was never equal, so the tied length was uneven.
- Looping one side of the motor wires through the terminals on the motors was very annoying, wires got unraveled so very time consuming to get each wire strand to fit through hole and tie it securely.
- Used copilot for planning

 ## Each Component's Use
 - Still don't really understand what each component is doing
 - know that the IR remote sends a signal to IR receiver which sends a signal to the UNO R3 which sends a signal to the motor drive which sends a signal to certain motors.
 - All based on the button pressed on IR remote. Each usable button is programmed to move certain motor, so code is doing the work?
 - The 4 AA batteries each at 1.5V are providing 6V total, 

## Future Improvements 
- Remove the breadboard and still let the IR receiver get 5V?
- Add a small camera at the front and display to my laptop
- Add an ultrasonic sensor at the front and use a buzzer to alert of distance from objects
- Add a cardboard or 3D printed car body to make it visually appealing
- Add a microphone and speaker to communicate with people
- Use rechargeable LiPo batteries instead of 
- Potentially connect an AI to it so it can navigate by itself using the ultrasonic alarm and provide visuals with the camera
  



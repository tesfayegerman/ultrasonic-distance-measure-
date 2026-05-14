           Ultrasonic Distance Measurement System (Project Description) 
1. Project Title 
Ultrasonic Distance Measurement System using Microcontroller and LCD 
2. Objective (Purpose) 
The main objective of this project is: 
     To measure the distance between an object and a sensor 
     And display the measured distance on an LCD screen automatically 
This system provides a non-contact method of measuring distance. 
3. Components Used
   <img width="544" height="366" alt="image" src="https://github.com/user-attachments/assets/cc9f877a-4549-41a9-9a4f-380f214cf934" />
   
<img width="469" height="268" alt="image" src="https://github.com/user-attachments/assets/2c955a5b-0a1e-41f6-8890-3f77a6a3a5fe" />


4. Working Principle 
The system works based on ultrasonic sound waves. 
Step-by-step process:

1. The microcontroller sends a short signal to the ultrasonic sensor. 
2. The sensor emits ultrasonic sound waves. 
3. The sound waves travel through air and hit an object. 
4. The waves reflect back to the sensor. 
5. The sensor sends an echo signal to the microcontroller. 
6. The microcontroller measures the time taken for the echo to return. 
7. Using this time, the distance is calculated. 
8. The calculated distance is displayed on the LCD.

   
5. Formula Used 
Distance is calculated using: 
Distance = (Time × Speed of Sound) / 2
Where: 
• Speed of sound ≈ 0.034 cm/µs 
• Division by 2 is because sound travels to the object and back


7. Output 
The LCD displays the distance in centimeters: 
Example: 
Distance = 25 cm

9. Simulation (Proteus) 
In Proteus: 
• There is no real object 
• The distance is set manually in the sensor properties 
• This simulates a real environment


11. Applications 
This project can be used in: 
• Car parking sensors          
• Obstacle detection systems 
• Water level measurement tanks 
• Robotics          
• Automatic door systems


13. Conclusion 
This project demonstrates how ultrasonic sensors can be used with a microcontroller to measure 
distance accurately. It helps in understanding sensors, timing, and embedded system programming. 
The system works like this: 
Sensor → Measure time → Calculate distance → Display on LCD 
Thank you!!!

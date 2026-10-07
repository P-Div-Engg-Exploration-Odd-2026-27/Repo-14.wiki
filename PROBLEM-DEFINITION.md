# Need Statement
# 3.1 Question And Answers

| Questions | Answers | Objective | Function | Constraint |
|---|---|---|---|---|
| What can the Welcome Bot do? | It can greet guests with a gift hamper | Yes | Yes | |
| What is the budget of the project? | Rs 4000–4500 | | | Yes |
| What about the portability? | It is lightweight | Yes | | |
| Is the robot safe to use? | Yes, it is absolutely safe | Yes | | |
| Source of power for the robot? | Lithium-ion battery | | | Yes |
| Is the sensor detection range limited? | Yes, it is limited to 5 meters | | | Yes |
| Is the robot completely reliable? | Yes, it is reliable | Yes | | |
| Is the robot mobile? | Yes, it can move freely 360 degrees | | Yes | |
| Height of the Welcome Bot | 3 feet | | Yes | |
| What kind of material is used for its body? | Cardboard | | | Yes |
| What is being used for the audio output? | BT kit audio player and speaker | | | Yes |
| What is the torque of the motor used? | 0.8 kg-cm to 1.5 kg-cm | Yes | | |
| What app is used to control the bot's visuals? | RC UFO | | | Yes |
| What is being used to indicate battery health? | Battery level indicator | | | Yes |
| What model of Arduino is used for the bot? | Arduino UNO R3 | | Yes | |
| What motor is used in the bot? | 4 × BO motors | | | Yes |
| What are the wireless means used for communication? | Wi-Fi, dual camera and Bluetooth module | | Yes | |
| Is the battery rechargeable? | Yes, it is rechargeable | Yes | | |
| Can the robot communicate with guests? | Yes, it certainly can | | Yes | |
| What is the size of the motor? | Standard BO motor size | | | Yes |


# 3.2 Basic survey and requirement
Basic Survey

A basic survey was conducted among students, teachers, visitors, and staff to understand what they expect from a welcome robot. Most users wanted the robot to greet visitors politely, provide basic information, be easy to use, look attractive, and work safely.

Requirements
Greet visitors with a welcome message.
Detect when a person approaches.
Give basic directions or information.
Have a simple and attractive design.
Be easy to operate.
Work safely around people.
Use low-cost and easily available components.
Consume less power.
Be lightweight and easy to move.
Give clear voice or display messages.


# 3.3 Identifying Client's Objectives
1.Automatically welcome visitors

2.Detect when a person approaches

3.Give a clear voice greeting

4.Provide basic information and directions

5.Have a simple and attractive design

6.Be easy to operate and maintain

7.Be safe around children and adults

8.Use low-cost and easily available componenets

9.Consume less power

10.Be compact,lightweight,and easy to move

11.Provide clear audio or display messages

12.Work reliably for long periods

13.Be suitable for indoor use

14.Make visitors feel comfortable and welcomed


# 3.4 Establish Functions
# 

1. Detection and greeting

Detect a guest's arrival using a proximity/ultrasonic sensor, camera, or motion sensor
Greet them with a spoken or on-screen message ("Welcome! We're glad you're here")
Support multiple languages, if your guests are varied

2. Guest identification (optional)

Check guest identity through face recognition, a QR code, an RFID tag, or an invitation code
Confirm the guest is on the list and avoid giving a second hamper to the same person
Address the guest by name

3. Hamper delivery (the core function)

Hold or store the gift hampers (a tray, compartment, or conveyor)
Dispense or hand over one hamper per guest, using a robotic arm, a sliding tray, or a drop mechanism
Confirm that the guest has taken the hamper (weight sensor or button press)
Keep a count of the hampers remaining

4. Interaction

Respond to simple questions such as "Where is the reception?" or "Where is the event hall?"
Offer a "Thank you" message or a short feedback prompt
Use a touchscreen or voice commands for basic interaction

5. Navigation and movement (if mobile)

Move to a fixed greeting point or follow a set path
Avoid obstacles and people
Return to its base when idle or when the battery is low

6. Monitoring and management

Log how many guests were welcomed and how many hampers were given out
Alert the staff when hampers are running low or the battery is low
Provide an emergency stop and error alerts (jammed dispenser, sensor fault)


# 3.5 Identify Constraints
Physical and mechanical

Hamper size and weight: the dispenser, tray, or arm must handle the heaviest hamper reliably
Storage capacity: how many hampers it can hold before a refill
Size and footprint: it must fit the entrance area without blocking foot traffic
Dispensing height: reachable for adults, children, and wheelchair users

Technical

Response time: it should detect and greet a guest within 1 to 2 seconds
Accuracy: avoid false triggers (staff walking past) and missed guests
Battery life: enough for the full event, or a way to charge while running
Connectivity: it should still work if Wi-Fi is weak or drops
Processing limits of the board you use (Arduino, Raspberry Pi, etc.) for face recognition or voice

Safety

Moving parts must not injure fingers or children (limited force, guards, emergency stop)
Stable base so it does not tip over in a crowd
Safe electrical design (insulated wiring, no exposed contacts)

Environmental

Noise level: speech must be audible in a busy lobby, with no loud motors
Lighting: cameras and sensors must work in both bright and dim spaces
Indoor or outdoor use, which affects dust, heat, and rain protection

Usability

Simple interaction that needs no instructions
Languages and accessibility (voice plus screen, large buttons)
One hamper per guest, with no double-dispensing

Privacy

If you use face recognition or guest names, you need consent and secure handling of that data. A QR code or invitation code is a simpler alternative.

Project constraints

Budget, build time, and available components
Ease of refilling and maintenance by non-technical staff


# Problem Definition
A feasible welcome robot which is designed to serve mankind or to simpify human work. It is designed to solve this problem by providing an automated,portable and interactive system that can detect and approach guests. It greets them with a proper audible voice and gives a gift hamper to thank their gracious presence The bot is designed to move freely communicate with guests through audio haptics. It operates using a Lithium ion battery which is rechargable. We aim to develop a safe, reliable, and cost effective welcome robot using the components such as an Arduino Uno R3, BO Motors,sensors,Bluetooth, Wifi,Camera. while keeping the total project cost approximately 5000 rupees. Moreover we aim to reduce human effort in welcoming guests while providing a unique, modern, and engaging experience through automation and robotics.

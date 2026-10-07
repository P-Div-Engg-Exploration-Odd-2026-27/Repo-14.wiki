Concept Evaluation

The Welcome Robot concept was evaluated based on the following factors:

Functionality: Should greet visitors and provide basic information.

Ease of Use: Simple interaction for users of different ages.

Cost: Should be affordable and use easily available components.
Safety: Should be safe for children, teachers, and visitors.
Appearance: Should have a friendly, attractive, and modern design.
Reliability: Should work consistently with minimum errors.
Power Consumption: Should consume less electricity.
Maintenance: Components should be easy to replace and maintain.
Portability: Should be compact and easy to move.

Selected Concept: A compact, low-cost robot that detects a visitor and responds with a friendly welcome message while providing basic information.

2. Product Architecture

The Welcome Robot can be divided into these main parts:

Input → Processing → Output

Input: Sensors / buttons / microphone
Processing: Microcontroller such as Arduino
Output: Speaker, LED lights, and display
Power: Battery or power adapter
Body: Robot frame, head, and movable parts

        ┌──────────────────┐
        │     SENSORS      │
        │  Motion/Distance │
        └────────┬─────────┘
                 ↓
        ┌──────────────────┐
        │  MICROCONTROLLER │
        │     Arduino      │
        └───────┬──────────┘
                ↓
       ┌────────┼─────────┐
       ↓        ↓         ↓
   SPEAKER     LED      DISPLAY
   Greeting   Lights    Information
       
        ┌──────────────────┐
        │   POWER SUPPLY   │
        │ Battery/Adapter  │
        └──────────────────┘
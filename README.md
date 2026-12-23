# COMP 3004 B - Design of an Elevator System Simulator
A 14-class C++/Qt simulator with a SCAN/LOOK-style dispatch algorithm and 5 safety scenarios, including an emergency override that sends every car to a safe floor. Planned up front with UML class, sequence and state diagrams.

## Contents:
### Use Cases, Public Interfaces, and Discussion of design decisions + use of design patterns
- COMP_3004_A2.pdf

### UML Class Diagram:
- 3004_A2_UML_Diag.jpg

### UML Sequence Diagrams (Normal):
- 3004_A2_SeqDiag1.jpg
- 3004_A2_SeqDiag2.jpg
- 3004_A2_SeqDiag3.jpg

### UML Sequence Diagrams (Safety):
- 3004_A2_FireDetected.jpg
- 3004_A2_PowerOut.jpg
- 3004_A1_HelpButton.jpg
- 3004_A2_DoorObstacle.jpg
- 3004_A2_WeightOverload.jpg

### UML State Machine Diagrams:
- 3004_A2_ElevatorStateMachine.jpg - UML State Machine for Elevators
- 3004_A2_ECSStateDiagram.jpg - UML State Machine for Controller

### Sketch of GUI:
- 3004_A2_Elevator_UI_Drawing.jpg

### Header Files (in AllHeaders folder)
- header.h - this file 
- ECS.h - header file for ECS class
- Elevator.h - header file for Elevator class
- ElevatorBell.h - header file for ElevatorBell class
- ElevatorDestButton.h - header file for ElevatorDestButton class
- ElevatorDisplay.h - header file for ElevatorDisplay class
- ElevatorDoor.h - header file for ElevatorDoor class
- Floor.h - header file for Floor class
- FloorButton.h - header file for FloorButton class
- Passenger.h - header file for Passenger class

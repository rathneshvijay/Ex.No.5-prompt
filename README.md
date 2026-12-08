

# EXP 5: Comparing Prompting Techniques Through Engineering Problem-Solving Scenarios

# Aim:To compare different prompting techniques and evaluate their effectiveness in solving real-world engineering problems by using a problem selected from a student's 3rd-year or final-year project work. 

### AI Tools Required: 
1)ChatGPT
2)Microsoft Word (for documentation)
3)Python (for prototype development and testing)

# EXPERIMENT OVERVIEW

In this experiment, each student/team selects a genuine problem from their ongoing or completed 3rd-year or final-year engineering project.
The same engineering problem is given to an AI system using different prompting techniques. Students then compare the responses based on relevance, accuracy, completeness, clarity, feasibility and usefulness.
The purpose is not simply to obtain an AI-generated answer. Students must analyse how changing the prompting technique changes the quality of the solution.

EXPERIMENT PROCEDURE
Step 1 – Select the Engineering Problem
Choose one genuine problem from the student's 3rd-year or final-year project.
Step 2 – Write the Base Prompt
Write a simple prompt describing the engineering problem without using advanced prompting techniques.
Step 3 – Apply Different Prompting Techniques
Rewrite the same problem using at least four different prompting techniques.
For example:
Technique 1 – Straightforward Prompt
Suggest a method to detect crop diseases using computer vision.structure.
Run Experiments with ChatGPT:
Input the naïve prompt for each scenario and record the generated response.
Then input the corresponding basic prompt and capture that response.
Repeat this process for all selected scenarios to gather a full set of results.
Evaluate Responses : 
	Compare how ChatGPT performs when given naïve versus basic prompts and analyze the output based on Quality,Accuracy and Depth. Also analyse does ChatGPT consistently provide better results with basic prompts? Are there scenarios where naïve prompts work equally well?
Deliverables:
A table comparing ChatGPT's responses to naïve and basic prompts across all scenarios.
Analysis of how prompt clarity impacts the quality, accuracy, and depth of ChatGPT’s outputs.
Summary of findings with insights on how to structure prompts for optimal results when using ChatGPT.

#**STUDENT SUBMISSION FORMAT**
Each student/team should submit:
Project title and problem statement
Selected engineering scenario
Base prompt
Minimum four improved prompts using different techniques
AI-generated outputs
Comparison/evaluation table
Analysis and observations
Final selected prompting technique
Refined/final prompt
Engineering validation

# 1. EXPERIMENT OVERVIEW
In this experiment, an engineering problem is selected from an Electrical and Electronics Engineering mini-project. The same problem is given to different AI tools using various prompting techniques.

The generated responses are compared based on accuracy, relevance, completeness, clarity, feasibility, and usefulness.

The main objective is to understand how different prompting techniques improve AI-generated engineering solutions.

# 2. SELECTED ENGINEERING PROBLEM
**Project Title: Smart Collision Prevention System for Pedestrians and Moving Industrial Equipment**

### Problem Statement:
In industries, pedestrians often work near moving vehicles and equipment such as forklifts and automated machines. Accidental collisions may occur due to limited visibility, human errors and lack of warning systems.

The proposed system aims to detect pedestrians and moving equipment using sensors or computer vision and provide real-time alerts to prevent potential collisions.

# Objectives:
Develop an intelligent collision prevention system that detects pedestrians near moving industrial equipment and generates warnings when a possible collision is identified.

The system should:
1) Detect pedestrians using cameras or sensors.
2) Identify nearby moving equipment.
3) Estimate collision risks based on distance and movement.
4) Generate audio or visual alerts.
5) Improve workplace safety.

# 3. BASE PROMPT
A base prompt is a simple instruction given to an AI tool without detailed requirements or additional context.
### Prompt:
"Develop a system to prevent collisions between pedestrians and moving industrial equipment."
### Expected Output:
An intelligent safety system can use cameras, sensors and warning alarms to detect pedestrians near moving equipment. When a pedestrian enters a dangerous area, the system generates an alert to prevent accidents.

# 4. APPLICATION OF DIFFERENT PROMPTING TECHNIQUES
### Technique 1 – Straightforward Prompting
### Prompt:
"Suggest a simple engineering solution for preventing collisions between pedestrians and moving industrial equipment using sensors and warning systems."
### Expected Output:
A collision prevention system can be developed using ultrasonic sensors, cameras and microcontrollers. Sensors detect nearby pedestrians, while the controller processes the information. If a pedestrian enters a predefined danger zone, a buzzer and warning light are activated.

### TECHNIQUE 2 – ROLE-BASED / PERSONA PROMPTING
### Prompt:
"Act as an industrial automation engineer. Design a smart collision prevention system for pedestrians and moving equipment. Explain the required components, working principle and applications."
### Expected Output:
The system can be designed using an ESP32 or suitable industrial controller, ultrasonic sensors, cameras, warning lights and buzzers. Sensors continuously monitor the surrounding area. The controller evaluates pedestrian proximity and activates warnings when a safety threshold is crossed.

Applications include factories, warehouses and manufacturing industries.
### TECHNIQUE 3 – FEW-SHOT PROMPTING
### Prompt:
"Consider these examples:

Example 1: If a vehicle approaches an obstacle, a proximity sensor detects it and activates a warning buzzer.

Example 2: If a pedestrian enters a restricted zone, a camera-based monitoring system generates an alert.

Now, suggest a similar intelligent system to prevent collisions between pedestrians and moving industrial equipment. Explain its operation."
### Expected Output:
A smart collision prevention system can combine camera-based pedestrian detection and proximity sensors. The system monitors the movement of pedestrians and industrial equipment. When a potential collision is identified, it activates a buzzer, warning light or other suitable safety alert.

### Technique 4 – Constraint-Based Prompting
### Prompt:
"Design a low-cost pedestrian collision prevention system for a small industrial environment. Use commonly available sensors and a microcontroller. Keep the design simple, affordable and suitable for prototype development. Explain the components, working principle and limitations."
### Expected Output:
A low-cost prototype can use an ESP32 microcontroller, ultrasonic sensors, a buzzer and LED indicators. The sensors monitor the surrounding area and detect nearby obstacles. When an object enters the predefined detection range, the controller activates an alert.

However, ultrasonic sensors alone cannot reliably distinguish pedestrians from other objects. Additional sensing or camera-based detection may be required for improved accuracy.

# 5. PROMPT CHAINING
**Explanation:**

Prompt chaining is a technique in which multiple prompts are connected together. The output generated by one prompt is used as the input for the next prompt.
It helps solve complex engineering problems in a systematic manner.
Step 1 – Problem Identification

Prompt: "Identify the major causes of collisions between pedestrians and moving industrial equipment."

AI Output: Collisions may occur due to limited visibility, human errors, blind spots and lack of warning systems.

Step 2 – Component Selection

Prompt: "Suggest suitable components for developing a pedestrian collision prevention system."

AI Output: ESP32 microcontroller, ultrasonic sensors, camera, buzzer, LED indicators and power supply.

Step 3 – System Design

Prompt: "Explain the system architecture using the selected components."

AI Output: Sensors and cameras collect information about nearby pedestrians. The ESP32 processes the sensor data and controls the warning devices.

Step 4 – Working Principle

Prompt: "Explain how the system detects pedestrians and generates collision warnings."

AI Output: The camera identifies pedestrians, while proximity sensors measure nearby objects. When a potential collision risk is detected, the controller activates a buzzer and warning light.

Step 5 – Testing and Validation

Prompt: "Suggest testing methods to evaluate the performance of the collision prevention system."

AI Output: Test pedestrian detection, distance measurement, warning activation, response time and false detection under different conditions.

Result: Prompt chaining helps divide a complex engineering problem into smaller steps. Each response is used in the next prompt to develop a systematic and practical engineering solution.

# 6. COMPARISON OF PROMPTING TECHNIQUES

<img width="930" height="397" alt="image" src="https://github.com/user-attachments/assets/deb7cf5e-caad-4e24-ac33-150fe200a80d" />

# 7. COMPARISON OF AI TOOLS

The same engineering problem, Smart Collision Prevention System for Pedestrians and Moving Industrial Equipment, is given to different AI tools to compare their responses.

<img width="891" height="335" alt="image" src="https://github.com/user-attachments/assets/96137854-52a0-4e4b-8725-209b526fbfd4" />

The generated outputs are evaluated using the Rubrics Method.

Evaluation Criteria:

Accuracy – Correctness of the engineering information.
Relevance – How closely the output matches the problem.
Completeness – Whether all required details are included.
Clarity – How easily the solution can be understood.
Feasibility – Whether the proposed solution can be practically implemented.
Scoring System:

5 – Excellent

4 – Very Good

3 – Good

2 – Average

1 – Poor

<img width="1047" height="367" alt="image" src="https://github.com/user-attachments/assets/3e1595a6-acef-418d-a16c-500b6c07c6f5" />

# 9. ANALYSIS AND OBSERVATIONS

1) Naïve prompting provides a basic solution but lacks technical details.
2)Straightforward prompting produces clear and relevant answers.
3)Persona-based prompting provides engineering-oriented explanations.
4)Structured prompting improves the organization and completeness of the output.
5)Few-shot prompting helps AI follow the given examples.
6)Constraint-based prompting produces practical solutions by considering cost and design limitations.

Observation: Improved prompts generally produce more relevant, detailed and structured responses than naïve prompts. However, the quality of the answer also depends on the complexity of the engineering problem and the information provided.

# 10. FINAL SELECTED PROMPTING TECHNIQUE
### Selected Technique: Constraint-Based Prompting
Reason:

Constraint-based prompting is selected because it considers practical engineering requirements such as cost, available components, simplicity and prototype feasibility. It provides a more suitable starting point for developing an industrial safety system.

### REFINED / FINAL PROMPT

"Act as an experienced industrial automation engineer. Design a smart collision prevention system that protects pedestrians working near moving industrial equipment. Use an ESP32 microcontroller, suitable proximity sensors and a camera-based detection system. Explain the system architecture, components required, working principle, collision detection method, alert mechanism, advantages and limitations. Consider low-cost implementation, real-time detection and practical industrial safety requirements. Present the solution in a structured engineering format."

# 11. ENGINEERING VALIDATION
The proposed Smart Collision Prevention System for Pedestrians and Moving Industrial Equipment can be validated through the following tests:

<img width="952" height="250" alt="image" src="https://github.com/user-attachments/assets/0271fbe9-e607-4145-abaa-72b02078cb76" />

# CONCLUSION
Thus, different prompting techniques were applied to the same engineering problem using ChatGPT. The generated responses were compared based on quality, accuracy, depth, clarity and feasibility. The experiment shows that structured, persona-based and constraint-based prompting can produce more useful engineering solutions than basic naïve prompts. Constraint-based prompting was selected as the most suitable technique because it considers practical design requirements and real-world implementation. Engineering validation is necessary to confirm the actual performance of the proposed system.

# OUTPUT
1. During normal operation, no warning is generated.
2. When a pedestrian is detected nearby, the warning indicator turns ON.
3. When a collision risk is detected, the buzzer and LED warning system activate.
4. When only an obstacle is detected without a pedestrian, no pedestrian collision alert is generated.
Result: The system successfully identifies potential pedestrian collision risks and generates appropriate warning signals to improve workplace safety.

# RESULT: The prompt for the above said problem executed successfully

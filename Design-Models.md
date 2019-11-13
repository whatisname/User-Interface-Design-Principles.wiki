# Design Models
1. Predictive Model
2. Descriptive Model
3. Structural Model - Use to decide how to organize UI elements.

# KLM Model(Keystroke Level Model)
Provides a numerical prediction of user performance. All user's behaviors can be break down into basic physical actions like mouse move, click, typing, etc. Beside that, mental efforts that user make also needs to be considered into the evaluation.

This model is commonly used to predict the use's interaction performance during prototyping phase when you cannot measure the actually interactive time. It can serve as a proxy of user when you have no real user testers.

## Primitive Operators

Below is a example of primitive operators table used in KLM model. The time or actions can vary from different system.

| symbol | meaning | average time taken | 
| ----------- | ----------- | ----------- |
| K | Key Pressing/Clicking | 0.35s |
| P | Pointing (move cursor) | 1.1s |
| H | Homing (move hand to mouse, move hand from mouse to key) | 0.4 |
| M | Mental Preparation | 1.35 |
| R | System Response Time | ? |


## Example 1: text editing

Task: insert "not" between "is" and "normal".
```
It is normal
```
User's operations: 
```
M H P K M H K K K
```
The First "M" is necessary for all users. "H P K" is very common combinations. The Second "M" might not need to be considered because user already know what to do. We can add the time for each operations together as the prediction of time user spent on the task.

```
Total time = 1.35 + 0.4 + 1.1 + 0.35 + 0.4 + 0.35 * 3 = 4.65s
```

## Cons
- Does not consider user's learning time when first time using it.
- Does not consider recall time that user use to recall the actions.

# State Transition Network and state Transition Diagram
Is is originally used to investigate the state of device (for example, mouse).
- Visual Design
- Interaction Design - what user need to do and how system respond

| concept | -- |
| -- | -- | 
| State | -- |
| State Transition | -- |
| Events | triggered by user actions or system internal actions |

State transition network shoes the interaction between the user and the user interface. it helps some of the subsequent activities:
- Write correct code to handle events in different state.
- Determine when to enable or disable certain elements or operations.
- Determine what the user sees at certain state of the product.

## Example: timer
Picture

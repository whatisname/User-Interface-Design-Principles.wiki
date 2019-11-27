# Usability Aspects

- **Learnability**. Is it easy to learn.
- **Efficiency**. How long does user take to finish a task.
- **User retention over time**.
  - **Memorability**.
- **Error rate**. How many mistake user make to finish a task.
  - **Error frequency and severity**. How often user make mistake. Whether the mistake is reversible. 
- **Subjective satisfaction**. 

# ISO Usability Standard 1994
- Efficiency
- 
- Satisfaction

# Why Testing Usability
- What you think users do ≠ what users actually do. Developers' intuitions are not always correct. 
- Users are different.
- Impossible to predict from appearance. 
- Prevent change in later phase. The later the changes happen, the more expensive the costs are.

# Common Usability Problems Reported by IBM Usability Experts
- Ambiguous menus and icons
- Single-direction movement through a system
- lack of white space
- annoying distraction
- unclear step sequences
- input and direct manipulation limits
- More steps to manage the interface than to perform tasks
- Lack of system anticipation and intelligence
- ...

# Common Activities in the process
- Capture
- Analysis
- Critique

# Questions to Ask
When to perform evaluation? Early, middle, late?

What to achieve? Concerns and goals, tasks and scenarios, measurements.

Which technique to use?

Who are involved and where to do? Controlled environment (lab)? 

## Techniques


# Usability Data Acquisition
Requirements -> Task Analysis (User Tasks, specify what user needs to do for a goal) -> Visual Design, Interaction Design, Program Design -> Implementation -> Code (Record how user use the system to meet the goal)

## User Interface Event
Track what user do to accomplish a goal.

### Events:
- Click button by user
- Display message by the application 

### How to capture events?
Obtain at certain level of abstraction: User actions. How to capture events?

- Instrumentation: Insert line between to capture events
- Object-oriented solution
- Aspect-oriented solution

Preprocessed Event Traces


# User Interface Design and Task Model
### Hierarchical Task Model
```
0: --
  a: --
  b: --
1: --
```

It can identify tasks and task sequences that the user performs. Basic usability evaluation measures of this model:
- time to complete task
- percent of task completion
- number of error actions
- usage of functions
- ...

language independent approach.



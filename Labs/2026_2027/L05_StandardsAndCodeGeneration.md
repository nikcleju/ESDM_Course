---
title: Model standards and code generation tools
subtitle: Lab 5, ESDM
documentclass: scrartcl
fontsize: 12pt
---

# Objective

Design and test an alarm controller in Stateflow. Use a separate test model,
check modeling guidelines with Model Advisor, and inspect automatically
generated C code.

# Theoretical aspects

## Separate model from tests

A good design practice is to separate the model you implement from its test.

The model you implement sits in a separate model file,
and exposes its interface through root-level **Inport** and
**Outport** blocks.

To test the model, we create a separate Simulink model file
that imports the model using a **Model** block,
applies input signals, and observes the outputs.

Use explicit data types at the mdoel interface. In this lab, both inputs
and the output have type `boolean`. Test sources must provide compatible types;
use a Data Type Conversion block if necessary.

![](img/L05_ModelReference.png){width=100%}


## Model Advisor and MAB guidelines

**MAB** (formerly **MAAB**) and **JMAAB** guidelines describe recommended
practices for Simulink and Stateflow models. Like MISRA C guidelines for C code,
they aim to make designs more consistent, readable, and maintainable.
Model Advisor can check some of these guidelines automatically.
(Note: **Modeling Standards for MAB** checks require a **Simulink Check license**)

A passed check is not proof that the controller meets its functional requirement;
simulation and review are still necessary. Some guidelines also require manual review.

## Generating C code from a model

So far, we have used the model for simulation. **Code generation** translates
the model into source code that can be compiled and run on a target computer
or microcontroller. Instead of implementing the FSM manually in C, we generate
C code from the tested Simulink model and its Stateflow chart.

The generated code represents the active state using variables, tests transition
conditions using decisions such as `if` and `switch`, and implements state and
transition actions. The exact code structure depends on the generation settings.

For this lab's periodic controller, the code includes initialization and step
functions.

- Initialization runs once, at the start of the program
- The step function runs periodically, here every **0.01 seconds**. Each call updates the controller from
its current inputs and stored state.

Generating C code requires a number of licenses, including **Simulink Coder** and possibly **Embedded Coder**.

Generate code from the **alarm controller model**, not from the surrounding test model,
since the test model is not part of the controller's functional requirement.

### Seconds or ticks?

A **tick** is one execution of the chart. If the chart executes periodically
every 0.01 seconds, 1500 ticks correspond to 15 seconds. For a state entered
when the door opens, we can express the entry delay as:

- `after(15,sec)`: express the delay in physical time;
- `after(1500,tick)`: count chart executions, assuming a 0.01-second chart period.

**For this lab, prefer `after(15,sec)`**, because the requirement is a delay
in seconds. MathWorks recommends absolute-time temporal logic rather than ticks
so that changing the sample time does not change the intended delay. In contrast,
1500 ticks would mean 30 seconds if the chart period changed to 0.02 seconds.

See [MathWorks, Temporal Logic](https://www.mathworks.com/help/stateflow/ug/using-temporal-logic-in-state-actions-and-transitions.html).

See the MathWorks documentation on [Model references](https://www.mathworks.com/help/simulink/slref/model.html),
[MAB checks](https://www.mathworks.com/help/slcheck/ref/model-advisor-checks-for-mab-modeling-guidelines.html),
[Stateflow temporal logic](https://www.mathworks.com/help/stateflow/ref/after.html),
and [Stateflow code generation](https://www.mathworks.com/help/stateflow/ug/code-generation-for-stateflow-blocks.html).

## FSMs in other programming languages

FSMs can be implemented in various programming languages, not just Stateflow.

Libraries and frameworks can help organize more complex state machines:

- **C — [QP/C](https://www.state-machine.com/qpc/):** an event-driven framework
  for embedded systems, with hierarchical state machines. It provides more
  infrastructure than a small standalone FSM library.
- **C++ — [Boost.Statechart](https://www.boost.org/doc/libs/latest/libs/statechart/doc/index.html):**
  an FSM library supporting nested states, guards, entry/exit actions, and history.
- **Python — [transitions](https://github.com/pytransitions/transitions):**
  a lightweight FSM library with event-triggered transitions, conditions, and
  callbacks. An extension supports hierarchical states.

The concepts are the same, but some details can differ, depending on the programming language and the specific library used
(the execution order of tracsitions and actions, event handling, and timing semantics).

### Example: a thermostat FSM in Python

The following example uses `transitions` library to model a thermostat with two states:
`off` and `heating`. The heater switches on at or below 19 degrees Celsius and
off at or above 21 degrees Celsius. Between the thresholds, it keeps its previous
state: this is **hysteresis**, which avoids rapid switching near a single threshold.
The initial state is `off`.

To try this optional example, install the library in a Python environment with
`python -m pip install transitions`, then run:

```python
from transitions import Machine


class Thermostat:
    def __init__(self):
        self.machine = Machine(
            model=self, states=["off", "heating"],
            initial="off", auto_transitions=False,
        )
        self.machine.add_transition(
            "sample", "off", "heating", conditions="too_cold"
        )
        self.machine.add_transition(
            "sample", "heating", "off", conditions="warm_enough"
        )

    def too_cold(self, temperature):
        return temperature <= 19

    def warm_enough(self, temperature):
        return temperature >= 21


thermostat = Thermostat()
for temperature in [20, 19, 20, 21, 20]:
    thermostat.sample(temperature)
    heater_on = thermostat.state == "heating"
    print(temperature, thermostat.state, heater_on)
```

The printed state sequence is `off`, `heating`, `heating`, `off`, `off`;
`heater_on` is TRUE only in the `heating` state.

`Machine` creates the `sample` event method on the thermostat object. Each call
passes the temperature to the **guard** (`conditions`), and changes state only
if that guard is true. Notice that at 20 degrees the heater can be either on
or off, depending on the previous state.

The library does not automatically read a sensor or execute periodically;
a real application would read the temperature, call `sample`, and send
`heater_on` to the heater hardware. Here, the list supplies test inputs, just
as the separate test model supplies inputs to the Simulink controller.

This is a hand-written software FSM, **not code generated from Stateflow**.
Generated code tends to be more verbose and less readable than a hand-written code.


# Exercises

## 1. Design the alarm controller

Create a controller model containing a Stateflow chart with this interface:

- Input `DoorOpen`: `boolean`; TRUE means the door is open.
- Input `CodeOK`: `boolean`; TRUE means a correct passcode has been entered.
- Output `AlarmOn`: `boolean`; TRUE means the alarm is sounding.

Use the following requirements:

1. Initially the controller is armed and the alarm is off.
2. While armed, `DoorOpen = TRUE` with `CodeOK = FALSE` starts a
   **15-second entry delay**. The alarm remains off during this delay.
3. If no correct passcode is entered, the alarm turns on when the delay expires.
   Closing the door during the delay does **not** cancel it. Once sounding,
   the alarm remains on even if the door closes.
4. `CodeOK = TRUE` silences the alarm and disarms the controller, including
   during the entry delay. Give this condition priority over delay expiration
   if both are detected at the same sample.
5. After disarming, rearm only when the door is closed **and** `CodeOK = FALSE`.
   Until then, keep the alarm off. A held correct-code signal must not cause
   repeated arming/disarming.
6. After rearming, a new door opening starts a fresh 15-second delay.

**Design hint:** distinguish armed, waiting, sounding, and disarmed behavior.
Assign the output explicitly in each state so that it cannot retain an
incorrect value from a previous state. No history junction is needed here.

## 2. Build a separate test model

Save the controller, then create a test model containing a **Model** block
(from *Ports & Subsystems*) that references it. Connect sources to its two
inputs and log both inputs and the output on a Scope.

First use interactive inputs to check the main sequence. Then use reproducible
piecewise-constant input signals, for example with Signal Editor, to test:

- Door remains closed: the alarm stays off.
- Door opens without a correct code: the alarm turns on after 15 seconds.
- Door opens and closes before the delay expires: the alarm still turns on.
- Correct code arrives before expiration: no alarm; a later opening after
  rearming receives a full new delay.
- Correct code arrives while the alarm is sounding: the alarm turns off.
- Door stays open after a correct code: the controller does not rearm.
- `CodeOK` stays TRUE while the door closes: the controller remains disarmed
  until the code signal becomes FALSE.
- Correct code arrives one sample before, exactly at, and one sample after
  delay expiration: check the stated priority.
- A second complete alarm/disarm/rearm cycle: no stale output or timer value.

Measure delays from the sample at which the controller detects the opening.
Record the input event times, expected behavior, and observed output times.
Use Scope timestamps, not the wall-clock duration of the simulation.

## 3. Check modeling guidelines

Open **Model Advisor** for the controller model. Select the
**Modeling Standards for MAB** checks available in your MATLAB release and run
them. Menu locations and the available check set can differ between releases.

- Record the identifier, result, and explanation for at least three checks.
- Correct applicable warnings or failures where possible; rerun the affected
  checks and explain any remaining findings. Do not change a functional
  requirement merely to silence a diagnostic.
- Rerun the functional tests after changing the model.

If Simulink Check is unavailable, record that limitation and manually review
state/signal names, explicit data types, default transitions, and readability.
Do not report manual review as an automated pass.

## 4. Generate and inspect C code

Use the tested controller model, with explicit Boolean port and chart data
types and the fixed-step settings given below.

1. In **Model Settings -> Code Generation**, select a C code target available
   with the installed products. `grt.tlc` is a general-purpose Simulink Coder
   target; `ert.tlc` requires Embedded Coder.
2. Select C as the target language and build the controller using the
   **C/C++ Code** tools. If your installation supports code generation but has
   no configured compiler, use **Generate code only** and record that the code
   was generated but not compiled.
3. Locate the generated `.c` and `.h` files. Use the code generation report,
   when available, to navigate them.
4. Identify the initialization and step functions, the input/output data,
   the active-state storage, and the implementation of the 15-second delay.
   Locate the C decisions corresponding to two chart transitions.

Explain:

- Which C constructs implement the FSM? How is state retained between calls?
- How often must the step function run for the delay to represent 15 seconds?
  Does the generated step function itself wait for 15 seconds?
- Where is the correct-code priority visible in the generated logic?
- How would you organize the same FSM by hand in C?

Code generation success alone does not demonstrate functional equivalence.
If the required products are unavailable, record the limitation and discuss a
hand-written C structure, clearly distinguishing it from generated code.

# General requirements

- **Timing:** choose solver type **Fixed-step**, solver **discrete (no continuous
  states)**, and fixed-step size **0.01 seconds**. Use compatible settings in
  the controller and test model and ensure the chart executes every 0.01 seconds.
- Use piecewise-constant Boolean inputs with changes on sample boundaries.
  Simulate long enough to cover the entry delay and repeated cycles.
- Use Simulation Pacing only for interactive viewing; it does not change the
  simulated timing requirements.
- Keep test sources and Scope blocks in the test model, outside the controller.
- Save the controller, test model, and reproducible input scenarios. Keep a
  short record of the functional tests, Advisor findings, and code inspection.

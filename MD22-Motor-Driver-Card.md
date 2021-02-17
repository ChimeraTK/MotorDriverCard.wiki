# Technical specification

## A. Using a position encoder as reference position

* **A.1** If a position encoder is available the MotorDriverCard can use it as a reference to have a slow feedback on the target position
  * **A.1.1** This feature can be enabled in the motor config XML (FIXME: Do we allow to change this at run time?).
* **A.2** Internally the target position is used as encoder digits because it usually has a higher resolution than the stepper motor
  * **A.2.1** The user target position, which comes as a double in engineering units, has a writeback-channel so the rounded value is fed back to the user (FIXME: Or is it better to have a separate readback value? It would be bad to have a setpoint of 19000 to be changed to 18999.9967 because of the internal resolution of the encoder.)
  * **A.2.2** The factor to calculate from encoder digits to steps is coming from the motor config xml
* **A.3** setTargetPositionInSteps() becomes meaningless in this scenario. There is no 1:1 correlation between the steps and the position any more because there might be slippage and/or hysteresis. 
* **A.4** The motor itself is always moved in the largest possible movements.
  * **A.4.1** The conversion factors are used to estimate the correct target step position and moves there.
  * **A.4.2** Then the encoder readback is evaluated and a new target step position is calculated, if necessary. 
  * **A.4.3** During this procedure the StepperMotor class reports isMoving() as true all the time.
* **A.5** Once the motor class has stopped, the feedback look is no longer active, even if the decoder readout should drift away for some reason
* **A.6** The motor class feedback loop is only working on the encoder readback. Feedback on other sensors (drift compensation etc.) are external loops around this one. The programmer is responsible to consider that in the outer loop (check if motor is running) to avoid the two loop working against each other.

### To be discussed

* Smallest possible movement. Was currently a step.
* The "full step mode" where the holding current is turned off has to work properly
* In A.4.3: Do we have to show the user the difference between "the motor is actually moving" and the "the motor stopped, but internal feedback loop is still calculating and the motor will move again"?
* How do we prevent that the motor is overshooting, moving back and is overshooting again etc. in an endless loop? This could happen if the number of steps is estimated wrongly due to hysteresis (first few steps do not move)
* Conceptually it has to be clear to all users that having full control over the actuator (control the exact number of steps) and having a feedback on the encoder readback cannot be fulfilled at the same time. This conceptually is not possible because the feedback loop compensates for slippage etc., so it does intentionally break the 1:1 correlation between position and steps.
* We should have hysteresis compensation/avoiding (only move from one side). Are there algorithms for this available?


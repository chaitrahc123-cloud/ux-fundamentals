# Interaction Specification — Week 3 Day 2

## 1. Button Press
- **Purpose:** Confirm that the user's tap or click has been received.
- **Trigger:** User presses the primary button.
- **Feedback:** The button briefly scales down and darkens, then returns to its normal state.
- **Timing:** About 150 ms.

## 2. Form Submission Success
- **Purpose:** Confirm that the form was submitted successfully.
- **Trigger:** User submits the form with a name entered.
- **Feedback:** A success message appears and the submit button changes to a success state.
- **Timing:** The confirmation remains visible until the next submission.

## 3. Error Shake
- **Purpose:** Draw attention to a field that needs correction.
- **Trigger:** User submits the form without entering a name.
- **Feedback:** The input briefly shakes and an explanatory error message appears.
- **Timing:** About 350 ms.

## 4. Loading Spinner
- **Purpose:** Show that the system is processing an action.
- **Trigger:** User selects the loading preview button.
- **Feedback:** A rotating spinner and status label appear, followed by a completion message.
- **Timing:** The demo loading sequence lasts about 1.5 seconds.

## 5. Toggle Switch
- **Purpose:** Let users turn a setting on or off and immediately see its current state.
- **Trigger:** User activates the switch.
- **Feedback:** The switch thumb slides, the track changes, and the state label updates.
- **Timing:** About 180 ms.

## Figma Smart Animate setup
Create matching start and end frames for each interaction. Keep layer names and hierarchy consistent between frames, then connect the frames using **Smart Animate**. Use short transitions and test them in presentation mode.

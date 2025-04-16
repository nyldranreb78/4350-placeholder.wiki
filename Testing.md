# Test Plan
## Update History:
- Sprint 2: 
[Team 5 - Test Plan.pdf](https://github.com/user-attachments/files/19399235/Team.5.-.Test.Plan.pdf)

- Sprint 3:
[Team 5 - Test Plan.pdf](https://github.com/user-attachments/files/19395493/Team.5-Test.Plan.pdf)

- Sprint 4:
[Team 5 - Test.Plan.pdf](https://github.com/user-attachments/files/19510172/Team.5.-.Test.Plan.1.pdf)

## Note:
After learning more about integration testing, we realized that the "unit tests" we made in Sprint 2 were actually <u>integration tests</u> between Vue.js logic and components. 

Further, we found that it was not possible to conduct <u>unit tests</u> on our **Pomodoro Timer** feature due to the nature of it being heavily reliant on the DOM and state changes done automatically by Vue.js' reactive features in response to <u>user interactions and the passage of time</u>.

<br>

# Load Testing Results:
Here are the results of our load testing on each feature. Note that the `Dynamic Timer` feature does not have load testing as it does not have a backend nor a database component and always only serves as 1 timer.

## Account Management:

![image](https://github.com/user-attachments/assets/fde38152-b4f4-4589-9b66-79930b119f02)

## Dynamic Notepad:

![image](https://github.com/user-attachments/assets/04a7ddf7-51cd-4dec-b5ef-751b44d8663b)

As seen from the `iteration` portion of the report, we are averaging **6.48 iterations per second**, with each iteration involving **loading and creating notes** (which acts as the initial "save" for each note).

**Therefore, 6.48 * 60 = ~388 iterations per minute. This is well over our non-functional feature target of just 100 saves per minute.**

## Task Management & Grade Tracker:

![image](https://github.com/user-attachments/assets/992d05d1-f2d2-4ff7-b7ef-92fabe7adc76)

## Flashcards:

![image](https://github.com/user-attachments/assets/5c96ab99-fa8e-4b24-8eea-2d8da9bac582)

- More information on all the load we have tested can be found in our source code at `server/loadTest/script.js`
- You may run this test by downloading `Grafana k6` (https://grafana.com/docs/k6/latest/set-up/install-k6/?pg=get&plcmt=selfmanaged-box10-cta1), navigating to the `loadTest` folder, and entering `k6 run script.js` in a CMD console.
  - Note: we ran the k6 script 4 times, one for each feature. On every iteration of the load testing, in the `export` statement, we commented out the functions (representing features) that we were not testing.

<br>
# Test Plan
Sprint 2: 
[Team 5 - Test Plan.pdf](https://github.com/user-attachments/files/19399235/Team.5.-.Test.Plan.pdf)

Sprint 3:
[Team 5-Test Plan.pdf](https://github.com/user-attachments/files/19395493/Team.5-Test.Plan.pdf)

Sprint 4:
[Team 5 - Test.Plan.pdf](https://github.com/user-attachments/files/19510172/Team.5.-.Test.Plan.1.pdf)

<br>

## Load Testing Results:
Here is a sample result showing that we have met our non-functional feature target of 100 auto-saves per minute:
![image](https://github.com/user-attachments/assets/084d2555-934d-4108-a4f6-5b75105fd97e)
- More information on all the load we have tested can be found in our source code at `server/loadTest/script.js`
- You may run this test by downloading `Grafana k6` (https://grafana.com/docs/k6/latest/set-up/install-k6/?pg=get&plcmt=selfmanaged-box10-cta1), navigating to the `loadTest` folder, and entering `k6 run script.js` in a CMD console.

<br>

## Note:
After learning more about integration testing, we realized that the "unit tests" we made in Sprint 2 were actually <u>integration tests</u> between Vue.js logic and components. 

Further, we found that it was not possible to conduct <u>unit tests</u> on our **Pomodoro Timer** feature due to the nature of it being heavily reliant on the DOM and state changes done automatically by Vue.js' reactive features in response to <u>user interactions and the passage of time</u>.
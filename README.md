# Pass/Fail Predictor
Building AI course project

## Summary
This project predicts if a student will pass or fail based on how many hours they studied. It uses Logistic Regression from the Building AI course. If a student studies more hours, the probability of passing increases. This helps students understand how study time affects exam results and plan their study time better in a simple and clear way.

## Background
Many students do not know how much they need to study to pass. This project solves this problem by predicting pass probability from study hours. I chose this because I am a student and this problem is very common for all students.

## Data and AI methods
Data is simple: hours studied and pass or fail. AI method is Logistic Regression with sigmoid function. Input is hours, output is probability between 0 and 1.

## How is it used
Run python main.py. It will show probability for different hours. If probability is more than 0.5, prediction is Pass, otherwise Fail.

## Challenges
This project does not solve all reasons for failing like health or family problems. It only looks at study hours.

## What next
In future I want to add more data like sleep hours and attendance to make prediction better.

## Acknowledgments
Inspired by Building AI course by University of Helsinki.

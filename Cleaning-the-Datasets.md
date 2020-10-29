Every raw dataset contains data that cannot be used. Think of values that are missing, data types other than those that can be used or data that has been misinterpreted. For this reason, it is important to 'clean up' data before it can be visualized.

## Example Dataset
To first see how data can be cleaned up, a test dataset was used to practice with. The dataset used for this was a survey completed by 93 CMD-students of the Information Design Course in which many different types of questions were asked. For example, it contained questions such as "What is your eye color?", "When were you born?" and "How many times a year do you use drugs?". Since I already knew a little bit about cleaning the data, I started cleaning up one of the more difficult columns: **the eye color**.

First, I started fetching the dataset in my code. This actually went wrong right away: I couldn't quite get my local server up and running. Because I followed block tech in year 2 of CMD, I already had a node server, only I could not show the data to the console of my html page at that time. Fortunately, the day after @razpudding explained in a lecture how I could best use a local server for this project without having to create an entire node app. Because Python is already installed on most macbooks, I could use the code below in my terminal to start a local python server:
```terminal
$ python -m SimpleHTTPServer 8800
```

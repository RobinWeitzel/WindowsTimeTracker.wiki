# UI Design for TimeTracker

TimeTracker consists of multiple different views:
* the toast that asks a users if he is still working on the same activity
* the alert that asks the user what he did while he was away form the computer
* the alter that lets the user know a new version of the app is available
* the settings page
* the data visualizations

Of these, the data visualizations screen is the most complex since it needs to convey a lot of information and at the same time, should be easy to interpret.

## Data Visualization View
The data view should answer three different questions as succinctly as possible:

1) When did I do what?
2) How much time did I spend on activity X?
3) What activity did I spend the most/least time on?

Lets break each of these down to understand what information the view needs to contain to answer these questions.

#### 1) When did I do what?
To answer this questions information about exact start and end times of each activity should be available.
The date and time should be immediately apparent.
Furthermore, each activity and subactivity should be seen individually, not grouped.
Potentially this visualization should also contain information about how much time one spent on an activity relative to other activities.

| Visualization Options |
| :---: |
| Timeline |
| List |

#### 2) How much time did I spend on activity X in total/on average?
This questions is less concerned with the exact time and instead wants to know the sum of time spent on one activity.
However, the time frame for the sum is very relevant.
Do I want to know how much time I spent today, this week or in this month?
When averaging, do I look at one day, a week or a month?
It might also make sense to group the subactivities according to their activities.

| Visualization Options |
| :---: |
| List |
| Bar Char |
| Pie Chart |
| Sunburst Chart |

#### 3) What activity did I spend the most/least time on?
This questions is all about relative time spent compared to other activities.
Once again, the time frame is very relevant.

| Visualization Options |
| :---: |
| List|
| Bar Char |
| Pie Chart |

### Building a dashboard
These three questions can be used to find the charts best suited for the data view.
While the dashboard should be as succinct as possible, it is my believe that no chart should answer tow questions at once.
The table below list the different planned chart and which question they answer.

| Planned Charts | Answers 1) | Answers 2) | Answers 3) | Comments |
| :---: | :---: | :---: | :---: | :---: |
| Timeline | &#9745; | &#9744; | &#9744; | Only shows one day |

### Design ideas for the Overview page
![image](https://user-images.githubusercontent.com/12135433/54116978-898a3f80-43f8-11e9-821d-6004881d2377.png)

Adobe XD file can be found [here](https://github.com/RobinWeitzel/WindowsTimeTracker/files/2951743/UI_Design_TimeTracker.zip).

Work in progress
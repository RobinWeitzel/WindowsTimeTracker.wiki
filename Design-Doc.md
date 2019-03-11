# Design Document 
### TimeTracker
#### by Robin Weitzel
___
## Nomenclature
* Activity: the objective that should be tracked. A project or task (i.e. work, study of a special course)
* Window: the title of an application-window. This usually has the format of <description> - <program name>.

## Objective
Create an application allowing users to track on which project they are working by "smartly" asking them at the right time.

## Background
There are a lot of activity trackers out there (i.e. [RescueTime](https://www.rescuetime.com/) or [Timely](https://timelyapp.com/)). However, these all fall into two categories:
- either requiring a user to manually notify the tracker any time the user start working on something different/new
- or trying to be really "smart" and predict what the user is working on without ever asking.

I tried both approaches. The former turned out to be very annoying. I constantly forgot to change the activity and then had to "backdate", trying to guess when I started working on this new project. The latter one just did not work well for me. One example, I am a programmer and therefore spend most of my time working in an IDE. However, I also enjoy coding in my free time (using the same IDE) which confused the hell out of all the trackers I tested.

Apart from this, another issue popped up when testing the different trackers. All of them wanted to send my data to some remote server. I spend most of my days in front of the computer and just did not feel comfortable sharing all this data with some company half a world away.

Thus I decided to build my own solution.

## Solution Design
TimeTracker uses a semi-automatic approach to track activities. The solution centers around the hypothesis, that any time a new activity is begun, it usually involves switching to an application that had not been used for the last couple of minutes.
An example is the simplest way to visualize this idea:
While I am coding for work, I constantly switch between Outlook, Chrome and Visual Studio. At the end of my workday I start working on a personal project (once again using Chrome and Visual Studio). However, before I can start working on the personal project I open up a OneNote file in which I jotted down some ideas for my project. This switch to a program that I had not previously used therefore suggests I might have started working on something new. 
Notably, it must not mean that I started on something new. Thus, instead of being fully automatic TimeTracker shows a small popup asking if I am still working on the same project or if I started on a new one. Only if I am actually doing something different do I need to interact with this popup, otherwise I can ignore it.

Furthermore, all data that is recorded should not leave my device. It should be stored and analyzed without an internet connection.

This boils down to the three design principles for this application:
- The user is only asked when he switches to a new app
- The user should only need to reply if he actually started working on a new activity
- The whole application should run solely on the local machine

## Requirements
The TimeTracker should consist of different modules that
* track what application the user is currently using
* determine from this information if the user has switched to a new activity
* asks the users if he truly switched to a different activity
* allow the user to manually change the activity
* store the past activities and applications and their time slots
* visualize the past activities and applications
* lets the user control settings and edit past activities

Because the TimeTracker is primarily a personal project it is targeted at my own operating system, Windows 10. Furthermore, the tracking, data storage and the visualization should all run on my machine without anything being sent to the internet.


## Detailed Design
The TimeTracker is a WPF-application written in C#.
This makes it easy to listen to OS-level events (like when a new application is opened) and easy to deploy to windows machines.
The below graphic depicts the application logic.

![Design Doc image](https://user-images.githubusercontent.com/12135433/53349538-ff38da80-3925-11e9-8f18-d26eaaea565e.png)

Most of the logic is handled by the ASDL.
It coordinates and facilitates communication between different components.
On application startup, the application creates the ASDL.
From there, all other components are initialized.
In addition, a number of helper classes exist which are not depicted because they are not relevant to the logic flow.

The below table describes each element in more detail.

Work in progress
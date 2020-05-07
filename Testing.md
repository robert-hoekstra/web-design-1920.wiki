This page contains all the testing done to iterate the design of the application!

# Week 1
The first week is all about meeting the client and getting to know the user requirements.
## 2020 8th of april
I had a group meeting today online with video. We asked several questions in a group to our client. To sum up some results:

### Information about the client

#### Personality
The client is a positive minded person. The client competes on a high level of sports. The client lived together with a sibling which helps the client in daily stuf. The client likes to be independent but sometimes the client refers to a close relative, friend or colleague to tackle situations.

The client needs to travel a lot. For training and for matches. The client uses public transport. Bus, train and even planes!

The client has a guiding-dog

The client wants to find the following content:

* When are the matches
* When does the client needs to travel
* Where does the client need to be

#### Likes
* The client really likes the NS App. An application used by the Dutch Railway Operator.
* The client prefers typing. But sometimes just sending an audio-message seems to do the trick!
* The client likes to read. The client does so by attaching a braille device to one of the clients devices. The device makes it possible for the client to read any form of text in a braille way!

#### Dislikes
* The client dislikes voice control as it seems a bit odd in the surroundings of the client.

#### Preferences
* The client sees a blur of colors as in contrast. But vision is something the client rather would not use as it is too exhausting.
* The client has a really good trained memory. Therefore scoping through content is something the client does on a really fast pace. Even faster than most of the people that can read.
* The client wants micro-planning over macro-planning. The client knows the big events.

#### What Grinds The Clients Gears
The schedule the client gets right now is too frustrating to understand. Even when the client could actually see, thrust me on that.

The client gets exhausted from elements being replaced on different pages. Consistency is key!

### Prototype!
And HTML5 prototype to navigate to different sections!


# Week 2
Today, 15th of april all of us (9 students) joined a video-call with the client in order to test our product.

## Setup
The client has a laptop with windows as Operating System. Attached to the laptop is a braille device and uses JAWS as software to read the screen.

### Findings from other students testing with client
During the tests with other students I noticed several things that are very handy to my project. A list of those things are:

* Using color can be handy as contrast can be seen. However don't use too bright colors. Client get's exhausted from bright colors.
* Client has a habit of 'spamming' the tab key because a lot of websites don't have a title tag.
* Client can see the border of the object being focussed
* Client uses 'find' shortcut te find information
* Client uses `shift+h` to find heading level elements. Client screen the application by doing so.
* Audio is not compatible with screenreader (html5 audio tag)
* Emoji's are not yet working on the computer
* Put all the months on top of the application for quick navigation.
* Client uses arrows to navigate word by word (virtual cursor)
* Client would like to see expanded information about the date (think of the week plan)
* Client prefers short sentences. Straight to the content information
* Client uses `shift + left-arrow` to go to the previous page
* Client informs that Aria is not fully supported by all devices.
* Client likes question like navigation

### Testing with client!
I also tested my application with the client during the video session.
The report of the test:

#### User Scenario
* Try to explore the events in august. And what about may?
* Try to navigate to all the sections in the application.
* Try to use back to selection menu anchors.

#### Results
* Use combobox for even faster navigation through months
* Use dark background and use light contrasts
* Client likes the weekly update and the notification of the current weeknumber
* Client likes recursion written in full sentences like: This month, training at 2pm every single monday and tuesday
* Client can navigate through focusses objects and heading levels
* Client can navigate to every month
* Client likes the summary of the year
* Client likes that the months are divided in matches and trainings
* Client would like to see information about the match or training
* Client really enjoy the jokes. Humor is spot on!
* Client would like to have links added to the month overview (to navigate to that section)
* Client would like to have months chopped up in smaller bits if the month contains a lot of data
* Client loves buttons that are full width
* Client likes applications that give instant information that the client requires
* Client prefers audio over reading
* Client uses braille in order to check if the screenreader is right. Or if the screenreader is not able to explain what is on the screen

# Week 3
Today, 22th of april all of us (9 students) joined a video-call with the client in order to test our product.

## Setup
The client has a laptop with windows as Operating System. Attached to the laptop is a braille device and uses JAWS as software to read the screen.

### Scenarios
In order to test again with the client I set-up some scenarios that help me discover what works and what doesn't

* Navigate to August
* Check what's the first thing on the schedule
* Go to your first match
* Go back to selection menu anytime when you are done with what you looked up
* Try to read the text
* Try to describe what you see when you hit the selection menu
* Can you read what's on the elements?

### Findings
Overal the test went great. My client finished all the scenario's just like I would the client to act. However there was one problem that I can't seem to reproduce:

The client uses JAWS and for some reason the focus and viewport of the browser get's all mingled up when the client interacts with an anchor tag that should navigate to content on the same page.

I tried to reproduce this with Voice-Over, and with special thanks to Tomas with JAWS. However both of us could not reproduce the problem. Tomas even got inconsistency with errors. When you navigate to `url.com#link` the browser sometimes jumps to the item or does totally nothing.

My client was really happy with the fact that when the clients screenreader failed (it crashed) the client was still able to navigate and use core html5 functions that are improved for accessibility, great succes!

I am going to check for some nifty javascript functions but first I will deepdive in the screenreader behavior on my product. 

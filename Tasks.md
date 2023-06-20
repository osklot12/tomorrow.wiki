# General information about Tasks
## What is a task?
A Task is the core unit of Tomorrow: it is simply put a task or a assignment that needs to be done. Instead of having to write down a list of things that needs to be done everyday, Tomorrow helps you organize it better with Tasks. A task consists of a _status_, _header_, _content_ and _creator_:
```
private TaskStatus status;

private String header;

private String content;

private User creator;
```
### Status

### Header

### Content

### Creator

## Repeating tasks
### What is a Repeating Task?
Repeating tasks are just tasks that is repeated at a set interval. Let's say you need to water your flower every other week, then you create a repeating Task for _monday_ every _2 weeks_, starting from _today_. This task will then show up on every other monday from today, forever until you end the repeating task. _Plans_ are just repeating tasks that contain more than one task, in other words a group of tasks repeating for the same interval.

Repeating tasks can be assigned to as many weekdays you wish, even everyday. For knowing when the repeated task will show up, there are three terms to consider: _days_, _week interval_ and the _start date_.

### Days
The Days refers to which day of the week the Task should be assigned to. Should the Task be for Monday and Friday, or only Saturday? Assigning a Task to a day does not necessarily mean that the Task will show up every week at that day, since some of the calculation is done by the week interval.

### Week interval
The week interval decides together with the starting date, which weeks the task should show up. Let's say you want a task to show up every other week from today, you would then set a week interval of 2, and a starting day of today.

### Starting date
The starting date decides on what specific date the repeating task should start. Let's say you put a starting date of tomorrow: the task will then show up at its' given weekday(s) together with its' given week interval, from tomorrow. No tasks of this instance will show up at any point before the set stating date.

### Ending repeating tasks
Once you end a repeating task, the task will stop showing up. The previously done tasks belonging to the repeating tasks will be saved, but pending ones for the future will disappear. This way you will always be able to go back in time and still see what you did do, and what you did not. Reports will also save repeated tasks for their respective time period.
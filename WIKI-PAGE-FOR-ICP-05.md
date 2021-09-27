# **In Class Programming (ICP) – 05**
# Angular
[Video URL](https://umsystem.hosted.panopto.com/Panopto/Pages/Viewer.aspx?id=14e22488-ecd7-4f94-97dd-adb000766e92) <br>
[Source Code URL](https://github.com/UMKC-APL-WebMobileProgramming/ICP5-ravi4080)<br>
[WIKI URL](https://github.com/ravi4080/WEB-PROGRAMMING/wiki/WIKI-PAGE-FOR-ICP-05)

# Angular - Modules, Components
Before going into the tasks, I would like to recall the basic concepts of Angular.
* The basic building blocks of the Angular framework are Angular components that are organized into NgModules.
* NgModules collect related code into functional sets. 
* An Angular application is defined by a set of NgModules. 
* An application always has at least a root module that enables bootstrapping and has many more feature modules.

## Task-01:
Task-01 is to create a ToDo list where it saves the tasks given with the due date.
 
* I have used html, CSS, Angular to complete the given task. 
* One can add any number of tasks with due date in the list.
* After adding the task, there are delete and stopwatch options which enables the user to delete the task or to switch on the stopwatch.
* If there are multiple tasks and you want to run stopwatch for the task you wish, you can just click the stopwatch symbol with the task. Then the timer starts running based on the due date of that particlar task.

## Error Messages used:
I have used various error messages to make the task more simpler.<br>
**Code**<br>
` this.errorMessage = "Due date can not be past date."` <br>
**Explanation**<br>
This error message will be raised when the user gives past due date instead of future date.

**Code**<br>
` this.errorMessage = "Please enter the due date."` <br>
**Explanation**<br>
This error message will be raised when the user skips to fill the due date.

**Code**<br>
`this.errorMessage = "Please enter the task name."` <br>
**Explanation**<br>
This error message will be raised when the user skips to fill the task name.


## Output
![Output1](https://github.com/ravi4080/WEB-PROGRAMMING/blob/main/WEB-2021/WEB-ICP-05/Documentation/Screenshot%20(414).png)<br><br><br>
**This screenshot shows that user can add any number of tasks.**
![](https://github.com/ravi4080/WEB-PROGRAMMING/blob/main/WEB-2021/WEB-ICP-05/Documentation/Screenshot%20(419).png)<br><br><br>
**This screenshot shows that the timer is enabled for ICP-05 task.**<br>
![](https://github.com/ravi4080/WEB-PROGRAMMING/blob/main/WEB-2021/WEB-ICP-05/Documentation/Screenshot%20(420).png)<br><br><br>
**This screenshot shows that the timer is enabled for ICP-06 task.**
![](https://github.com/ravi4080/WEB-PROGRAMMING/blob/main/WEB-2021/WEB-ICP-05/Documentation/Screenshot%20(421).png)

 
## HTML Code Snippet
**Code Snippet for ToDo list division**<br>
![](https://github.com/ravi4080/WEB-PROGRAMMING/blob/main/WEB-2021/WEB-ICP-05/Documentation/Screenshot%20(415).png)<br><br><br>
**Code Snippet for ToDo list division**<br>
![](https://github.com/ravi4080/WEB-PROGRAMMING/blob/main/WEB-2021/WEB-ICP-05/Documentation/Screenshot%20(416).png)<br><br><br>
**Code Snippet for Countdown Timer division**<br>
![](https://github.com/ravi4080/WEB-PROGRAMMING/blob/main/WEB-2021/WEB-ICP-05/Documentation/Screenshot%20(417).png)<br><br><br>

## CSS Code Snippet
![](https://github.com/ravi4080/WEB-PROGRAMMING/blob/main/WEB-2021/WEB-ICP-05/Documentation/Screenshot%20(418).png)

 

## Task-02:
Task - 02 is to develop a basic countdown timer application using Angular elements. The Countdown Timer's objectiveis is to provide a continuously decrementing display of the months, days, hours, minutes, and seconds to a user-entered event. Here, I have clubbed both task-01 and task-02 to have use of the ToDo List. This made a countdown for the ToDo List. attached 
## Output
![](https://github.com/UMKC-APL-WebMobileProgramming/ICP5-ravi4080/blob/main/Documentation/Capture.PNG)
![](https://github.com/ravi4080/WEB-PROGRAMMING/blob/main/WEB-2021/WEB-ICP-05/Documentation/Screenshot%20(414).png)




 

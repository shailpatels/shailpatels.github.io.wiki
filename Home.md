Blog Posts
# My work on Submitty so far

### Verify Grader Feature
When an undergraduate grader (limited access user) grades an assingment, their names are not displayed on the TA/Instructor grade files. However, students often get confused why no one is listed as a grader and don't know who to contact if there's an issue. A solution to this is a verify grader button which lets a TA verify someone elses grading. This will take the undergrad's name on the grade file and will display whoever verified it. 

### New TA/Instructor Grade interface
A major update I've been working on is revamping the design of the grade file that students see. The original TA/Instructor view was a preformatted textfile that was hard to read and often ignored by students. It also contained hidden autograder points. Since its was just a textfile some of the information could be outdate in it like late day information. 
The new design matches the style of the autograding section and puts a greater emphasis on the rubric. It also has the most up to date late usage information. Autograding hidden tests now show the points after TA grading has been done.

TA/Instructor Grading:
![](https://github.com/shailpatels/shailpatels.github.io/blob/master/images/ta.PNG)

Autograding:

![](https://github.com/shailpatels/shailpatels.github.io/blob/master/images/auto.PNG)


### Uploading Files with strange chars Issue
Issue: uploading filenames with '+' (and other special chars like &, #. %..etc) would be saved incorrectly which would cause mysql errors when trying display a pdf on Submitty, downloading a file with a broken filename would also download a pdf that could not be opened.

This ended up being a much harder issue than at first glance. Submitty would encode file names using PHP but then would need to decode them using Javascript. This caused many of the issues as the encoding protocols were slightly different, this caused '+' to be turned into a space and vice versa, breaking both the path and filename

Most of the issues were corrected by using rawURLencode with decodeURI on the JS side which handled spaces and + signs better. A new issue was that specific strings would still break Submitty's filenames. It appeared that certain strings would not be recognized as UTF-8 format and would cause decodeURIcomponent to throw an error

At this point, I was lost as to what to do, and the solution was developed by Andrew Aikens. His method used htmlspecialchars() which would encode HTML chars to be read literally by converting & to amp for example. This solved some more issues, but a greater underlying issue was the method in which information was being passed around through Submitty. When filenames were sent using PHP's superglobal: $_REQUEST, the filename would arrive already decoded but incorrectly. By changing this to $_GET, the filename that was correctly rawURLencoded and htmlspecialchars encoded would arrive, allowing it to be decoded correctly.


## Request Regrade interface
A larger project I've been working on for the majority of the time is to implement an interface for students to request regrades and discuss the issue with a TA or instructor all through Submitty
Students can create one request per assignment once a TA grade has been created. 
The interface on the student side:

![](https://github.com/shailpatels/shailpatels.github.io/blob/master/requestScreen.PNG)

Once a TA or instructor has responded:

![](https://github.com/shailpatels/shailpatels.github.io/blob/master/images/taResponse.PNG)

When creating a request a pop up will show up asking for user input, which displays a "scary" message to discourage frivolous requests:

![](https://github.com/shailpatels/shailpatels.github.io/blob/master/images/regradeBox.PNG)

On the grader side, an alert will be shown in the list of all students:

![](https://github.com/shailpatels/shailpatels.github.io/blob/master/images/alert.png)

So far I've learned a lot about databases and web development by working on this feature, the current method is to give each gradable an flag if a regrade needs to be done, where 1 = regrade complete, 0 is no regrade, and -1 is regrade requested/in process. 
My next step is to add the private discussion where students can view/edit/and discuss requests with a TA or instructor. By doing this students will no longer need to wait at office hours for a regrade allowing TA's to focus on students who need help and TA's and instructors can complete requests whenever they'd like.

Future plans are to add a feature to disable/enable allowing students to request regrades when setting up a new assignement 
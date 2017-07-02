## Introduction

In this course, you will create a Cloud9 workspace and use it for several assignments.  The purpose of this assignment is to get started with this process by creating a Cloud9 workspace and sharing it with the instructor.

## Instructions

You can create a free account on Cloud9 but the process requires that you enter credit card information.  If you want to create a free account this way, then go ahead and ignore any cloud9 invite emails I send you.  If you do not want to create a free account this way, then send me an email to let me know you want a Cloud9 invitation.

After obtaining a Cloud9 account, do the following.

* Create a new workspace with these options:
   * Workspace name: cse322
   * Template: Blank
   * Access: Private
* Open the new workspace you created
* Click _Share_ in the top right corner.
* Under the _Invite People_ box, invite _csusbdt_ with _RW_ access.

Make sure you give the instructor read-write privileges; they can not verify your work without receiving these permissions.

In your Cloud 9 workspace, create a folder named _A1_ and in this folder create a file named _index.html_.  Add some text to the file. Make sure you save the file when you are done.

In the bottom pane of the Cloud9 window, open a terminal window if one is not already open.  Issue the following command to start the Apache2 webserver.

~~~
apache2 -k start
~~~

In the terminal window, enter the following command to find out the URL of your website.

~~~
echo $C9_HOSTNAME
~~~

Copy the url and use in a new browser tab to visit your website.  Verify that you can view the Web page you created (index.html).

## Submission

Send the instructor an email with a link to your workspace.
Include your name in the email and the text _Assignment 1_ in the subject line your email.

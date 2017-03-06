
#### Prerequisites

* Completed all the setup procedures in the <a href="https://docs.google.com/document/d/1_QDDbqmBrJuGqBoib59fmgYtls03dAXXuLqRR5roPO4/edit">
OHAF_GettingStarted4developers.gdoc</a>

* The lasted version of the front-end or back-end code is currently running successfully from your localhost (Ubuntu VM).

* Your coding task from ZenHub board has you name on it and has been moved to the <strong>In Progress</strong> Pipeline so that nobody else will be duplicating your efforts.


#### Be on Your Branch and Up-to-date

    1. Create your working branch.
Type __git branch {thenameofyourbranch}__


    2. Checkout your branch to work on it.
Type **git checkout {yourbranch}**


    3. Confirm the working branch.
Type __git branch__ (the branch will appear in green with an asterisk)


    4. Again, this assumes you have the latest version of the code running successfully from your localhost (Ubuntu VM).
Merge conflicts are not allowed!<br>If you are unsure how to get the latest version of code running, refer to the <a href="https://docs.google.com/document/d/1_QDDbqmBrJuGqBoib59fmgYtls03dAXXuLqRR5roPO4/edit">
    OHAF_GettingStarted4developers.gdoc</a>

#### Make changes to the code

    1. On the Ubuntu desktop, navigate to your project root folder.

    2. Right-click the appropriate CSTLibrary folder (front end or back end) and open with Atom.

    3. Verify that in the bottom right corner of Atom it displays your branch name.
    If it does not, go back to the terminal, stop the server, and change to your branch.

    4. Use the Atom editor tree view to navigate to files, and then make your changes to the code within the file(s).

    5. Save the changes by typing control+s or by file/save all in the menu at the top of the Atom screen.
    Notice that any file that has been changed and saved becomes orange in the project tree view of Atom.

    6. Refresh the Chrome browser to see your changes (if editing the front end, nothing to see on back end).

    7. Stop making changes when you have finished one logical task or a logical part of a task that can be labeled as a particular change in GitHub.
It is important __not__ to make hours of changes without any git commits.

    8. When you are finished, stop the server.
In the terminal, type __control+c__

#### Push code from your local branch to your branch in github.com

<i><b>Pro Tip</b></i>: It is a good practice to check your git diffs locally before committing to GitHub. The Atom editor has a package called <b>git-plus</b>, which makes this easier to do.

1. Log into github.com, navigate to the repository, and delete your branch (if there is one).

2. From your local machine, Type __git add .__ (this stages all changed files).

3. Type __git commit -m “enter a detailed and useful message about the changes you made”__

4. Type __git push origin {yourbranch}__

    You will be prompted for your username and password for Github.

5. From github.com, the repository, and your branch, create a pull request from your branch to the development branch.

Select a reviewer (this will typically be JoshuaVSherman), and write a comment about your requested code review.

In addition, select any related task for this pull request.

*Note: if you have a merge conflict, your pull request will be denied. Cancel the pull request and resolve the conflict before re-submitting the pull request.*

![image alt text](image_1.png)

    6. On the ZenHub task Board, move your task.
Drag it from the __In Progress__ pipeline to the __Review/QA__ pipeline.

#### Other comments

* Your changes will be reviewed and merged to development.

* Your reviewer will close your task.

* Check the board for the next task you would like to work on.

* When choosing a task:

        - make sure you assign it to yourself

        - choose tasks that are in the current pipeline (or maybe one future pipeline to the left on the board)

        - Make an estimate for how long it will take you to complete the task.

        - Move the task to the In Progress pipeline when you start work.

* If you have a task under review without a pull request, in the comments type "@JoshuaVSherman please review this" so the reviewer gets notified.

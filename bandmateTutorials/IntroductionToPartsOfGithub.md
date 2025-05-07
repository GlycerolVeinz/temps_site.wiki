# Hello again!
> In this tutorial I will introduce you to the parts of github and how we will work with them.

# Git parts

## <> Code
> This part is the most important one and also the biggest one so let's take it step by step.

### Repository
> This is the part that contains all the files and folders of the project, mind you on one *branch* only. You can think of it as a folder on your computer. If you pull this repository to your computer, you will have a folder with all the files as they are previewed on the website repository part.

### Readme
> This part is just preview of the `README.md` file. Usually people write technical information about the project here. For now our project has nothing important, and even in the future you can ignore it.

### Branch
> This part allows you to switch between branches, but be wary I do not delete the old branches so you can see the old code. The branch you should be working on is `develop`. **Please do not work on `main` branch!** 

> There is a small button next to branch switcher. If you would like to work on other branch make sure that there is no symbol under the column `Pull request`.

## Issues
> We talked about this part in private chat. This part allows you to tell other people what you are working on, or needs to be done. You can also assign people to the issue, please assign me if it is something associated with programming.

## Pull request
> This part allows you to create to create a request for *"merging"* the work you did with another branch. This is the part where you can ask for a review of your changes.

# Workflow

## Issue

### Coming up with a task

> When someone comes up with something that needs to be done, he formulates it into an issue.

### Creating the issue

> When you have formulated what needs to be done, go to the `Issues` tab and click on `New issue`. then follow these steps:

1. Write a title of the issue, it should be an informative title that describes the task.
2. Write a description of the issue, it should be a detailed description of what needs to be done. You can also add screenshots or links to other issues.
3. Assign the issue to the appropriate person, if you are not sure who to assign it to, just assign me.

## Branch

> When you have created the issue, you can start working on it. We cannot work on the `main` branch, so we need to create a new branch. Imagine branch as spliting a river into two rivers, they come from the same place, but could lead in totally different directions.  

> For minor tweaks like changing a word or two, you can just edit the file in the `devolop` branch. But for bigger changes you need to create a new branch.

> Create a new branch branching from a `develop` branch. You can do this by clicking on the `Branch` button and then clicking on `New branch`. Then follow these steps:

1. Write a name of the branch, it should be in format `feature/issue_title`
2. Select source branch, it should be `develop`
3. Click on `Create branch`

## Commit

> When you have made some changes to the code, you should save them periodically. We call this *"committing"*, basically *"I commit to this change"*.

## Pull request
> When you have finished working on the issue, you need to create a pull request. This is a request for merging your changes with the `develop` branch. Imagine it as two rivers coming together, merging their streams.
> You can do this by clicking on the `Pull request` button and then clicking on `New pull request`. Then follow these steps:
1. Select the branch you want to merge, it should be the branch you created in the previous step.
2. Select the branch you want to merge into, it should be `develop`
3. Write a title of the pull request, it should be an informative title that describes the changes you made.
4. Write a description of the pull request, it should be a detailed description of what you changed and why you changed it.
5. Assign the pull request to the appropriate person, if you are not sure who to assign it to, just assign me.
6. Click on `Create pull request`
7. Wait for the review, if everything is ok, you will be able to merge the pull request.
8. Click on `Merge pull request`
9. Click on `Confirm merge`

> You can certainly delete the branch after merging, but I would ask you not to do it for keeping the history of the project.
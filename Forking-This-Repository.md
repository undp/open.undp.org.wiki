The steps below outline the process for maintaining a fork of the official repository (base repo) on your personal GitHub account for the purpose of testing and merging updates.

__1)__ Click __Fork__.
![](https://dl.dropboxusercontent.com/u/31143618/pics/undp-wiki/fork.png)

__2)__ Choose your personal github account

Follow the steps outlined in the Data Update Process for [__Mac OSX__](https://github.com/undp/undp.github.com/wiki/Update-Process-for-Mac-OSX) or for [__Windows__](https://github.com/undp/undp.github.com/wiki/Update-Process-for-Windows-OS) to  
__3)__ Clone the forked repo to your computer  
__4)__ Update the data

To test online we must create or merge a copy of the site on branch named `gh-pages` __Only do this after updating the site on the `master` (default) branch. There will be changes on the `gh-pages` branch that we do not want to merge back into the base repo__.

__1)__ On the __Branches__ tab, click the __plus button__ at the upper right of the `master` branch pane.
![](https://dl.dropboxusercontent.com/u/31143618/pics/undp-wiki/branch.png)

__2)__ Enter `gh-pages` for the branch name and click __Branch__.
![](https://dl.dropboxusercontent.com/u/31143618/pics/undp-wiki/branch-2.png)

__3)__ The new branch is automatically selected.

__There are two important changes we must now make in order to make the site work properly from this location__

__4)__ Delete the `CNAME` file located in the root of the project.
![](https://dl.dropboxusercontent.com/u/31143618/pics/undp-wiki/cname.png)

__5)__ Open the `_config.yml` file in your favorite text editor and update the `baseurl:` line (which should currently be blank) to read `baseurl: /undp.github.com`.
![](https://dl.dropboxusercontent.com/u/31143618/pics/undp-wiki/config.png)

__6)__ Commit these changes then push __Publish Branch__.
![](https://dl.dropboxusercontent.com/u/31143618/pics/undp-wiki/commit.png)

We have now commited the `gh-pages` branch to GitHub. This branch is a special branch that will serve files located within it on the web. The site will be located at `http://YOURUSERNAME.github.io/undp.github.com/`. This may take up to 10 minutes to become live.

##Merging into the official repo

Once satisfied that the update was successful, we will merge it into the base repository.

__1)__ Click the __Pull Request__ button.
![](https://dl.dropboxusercontent.com/u/31143618/pics/undp-wiki/pullrequest.png)

__2)__ The __base repo__ should be `undp/undp.github.com` and the __head repo__ should be `YOURUSERNAME/undp.github.com`. Both branches should be set to __master__.
![](https://dl.dropboxusercontent.com/u/31143618/pics/undp-wiki/pullrequest-2.png)

__3)__ Once satisfied with your message and/or comment, select __Send Pull Request__.  
__4)__ If you have access to the Base Repo, you should immediately see an option to __Merge Pull Request__. If not you must wait until someone with access accepts the request. Click the button, then the __Confirm Merge__ button. The official repo is now up-to-date.
![](https://dl.dropboxusercontent.com/u/31143618/pics/undp-wiki/pullrequest-3.png)

##Updating your gh-pages branch

You can use the same procedure to merge into your gh-pages branch with future updates made to your fork's master branch. Alternatively, you can use the GitHub app to do this.

__1)__ Click the __Merge View__ button to show the merge panel.  
__2)__ Drag your `master` branch into the left slot, and your `gh-pages` branch into the right.  
__3)__ Click __Merge Branches__.
![](https://dl.dropboxusercontent.com/u/31143618/pics/undp-wiki/merge.png)
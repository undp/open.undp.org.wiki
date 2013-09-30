*Use the following steps to install and update the undp.github.com repository. These steps are outlined for computers running Apple OSX operating system.*

*Additional help on Github for Mac can be found in their [help pages](http://mac.github.com/help.html).* 

## Requirements
### 1. Install Python
- Download [Python 2.7+](http://www.python.org/download/releases/2.7.3/) 
- Run the install file. 

### 2. Install Github for Mac
- Download the [Github for Mac app](http://mac.github.com/ )
- Copy application to your `Applications` folder 

### 3. Open the Github app
- Sign in with your user name and password. Configure settings with your email.

### 4. Clone repo to computer
- Click on the UNDP repository
- Select the `undp/undp.github.com` repository
- Select `Close to computer`
- ![](http://cl.ly/image/2L400n101u1G/github-clone.png)

## Steps to Update
### 5. Copy and replace `.xml` file and all changed `.csv` files in the `download/undp-export/` folder
- Replace existing files with the updated export
- Ensure these are correctly formatted CSV files

### 6. Open Terminal and run processing script
- Navgiate to `undp.github.com/bin/` 
```
cd undp.github.com/
cd bin/
```

- Run the batch script
```
./update.sh
```
- You'll see the processing output. Close terminal.
- ![](http://cl.ly/image/3E0b3D3l2S0i/github-python-process.png)

### 9. Open Github App and Commit changes
- Navigate back to the Github app
- You will now see the files that are changed
- Enter a commit message and hit `commit`
- ![](http://cl.ly/image/092O1X2n1E12/github-commit.png)

### 10. Sync repository to push changes to the remote server
- Select "Sync Branch" to sync and push your changes

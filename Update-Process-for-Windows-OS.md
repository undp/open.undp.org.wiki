*Use the following steps to install and update the undp.github.com repository. These steps are outlined for computers running a Microsoft Windows-based operating system.*

*Additional help on Github for Windows can be found in their [help pages](http://windows.github.com/help.html).* 

## Requirements 
### 1. Install Python
- Download [Python 2.7+](http://www.python.org/download/releases/2.7.3/) 
- Run the install file. 

### 2. Install Github for Windows
- Download the [Github for Windows app](http://windows.github.com/)
- Run the install file 

### 3. Open Github for Windows
- Sign in with your user name and password. Configure settings with your email. 

### 4. Clone repo to computer 
- Click on the UNDP repository
- ![](http://cl.ly/image/1o0X3q120X2k/github-front.png)
- Select the `undp/undp.github.com` repository 
- Select `CLONE` 
- ![](http://cl.ly/image/1P2F2e3k1o0R/github-clone.png)
- You will know see the files copied to your computer and placed into the folder `Documents/Github/undp.github.com/`

## Steps to Update
### 5. Copy and replace `.xml` file and all changed `.csv` files in the `download/undp-export/` folder 
- Replace existing files with the updated export
- Ensure these are correctly formatted CSV files 

### 6. Open repo
- Click **Open this repo**

### 7. Click tools -> open in shell here
- ![](http://cl.ly/image/3X2p0s0p1015/github-openshell.png)

### 8. Run processing script 
- Navigate to the `bin/` folder to run the batch script for Windows. *Note: the batch script does not automatically run the zip process. This needs to be manually done.*
- Enter the following commands: 
```
cd bin
./update.bat
```
- You'll see the processing output. Close shell terminal. 
- ![](https://dl.dropbox.com/u/29368453/github-process.png)

### 9. Commit changes 
- Navigate back to the Github app
- You will now see the files that are changed
- ![](http://cl.ly/image/1C2u2M0l0Z1j/github-uncommitted.png)
- Enter a commit message and hit `commit`
- ![](http://cl.ly/image/453Y1s3e453P/github-commit.png)

### 10. Sync repository to push changes to the remote server 
- Select "Sync" to push your changes 
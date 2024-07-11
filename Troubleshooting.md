coinstac-simulator  gives this error :

node: /lib/x86_64-linux-gnu/libc.so.6: version GLIBC_2.28' not found (required by node)


### Solution : 
Install Node Version Manager (NVM):

    curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.1/install.sh | bash

    source ~/.nvm/nvm.sh

Then nvm install <node_version> : 

       nvm install 16.15.1
       nvm use  16.15.1

To avoid running nvm use 16.15.1 every time you open a new terminal:

       nvm alias default 16.15.1


<br>
<br>

Pushing MRI dataset mindboggle.db to the repository raises large file issue.

### Solution : 

Use GitHub's Large File Storage (LFS) by installing git-lfs, for Ubuntu:   
 
     sudo apt-get install git-lfs

Track the Large File:

    git lfs track "test/input/local0/simulatorRun/mindboggle.db"
    git lfs track "test/input/local1/simulatorRun/mindboggle.db"

    git add .gitattributes

Add and Commit the files:

    git add test/input/local0/simulatorRun/mindboggle.db
    git add test/input/local1/simulatorRun/mindboggle.db

    git commit -m "Add mindboggle.db using Git LFS"

Push to GitHub:   
 
     git push origin main


   
   
    


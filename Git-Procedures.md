
Develop is the working branch. Additional features should be pushed to develop branch using feature/get-file syntax. Develop can be merged to Master after QA is complete - create a _pull request_ on gitHub to pull develop into master. 

**See this link for useful beginner guide to git:** http://rogerdudler.github.io/git-guide/

## Clone the repository: 
Using the command line create a directory and CD inside of it.  
Then run the command…
  **git clone https://github.com/lou-ftp/lou-ftp.git**

then to be safe…
  **git pull**

then 
  **git checkout develop** _(this should place you on the develop branch)_

##General Workflow: 
#### When adding a new feature create & checkout a branch off of develop: 
 **git checkout -b feature/get-file**    _(use dashes, ( '-') syntax rather than for feature name)_

# Development/Design Guideline
Fork a new feature branch from main branch: https://github.com/chainmaporg/chainmap

# Feature developer 

* Work on the form branch features
* DB design (under testDB) - Need to install mysql locally for testing purpose
* Node.js code (Javascript and web)
* Better to have test code to indicate use case completed.
* Generate a Pull request(into the feature branch) for code review when the feature is done

Sample:
(1) git checkout: 

git checkout master
git pull origin master

(2) See branches
Georges-MacBook-Pro:cmp gzhao$ git branch
* feature-10-11
  master
  
(3) Create new branch
git checkout -b <branchName>

(4) Create database (mysql)

mysql -u root -p

mysql> create database cmpdb;
 

(5) Run see data

mysql> source /<path>/cmpdb.sql;

(6) Change the code in branch and test

Georges-MacBook-Pro:cmp gzhao$ sh startNode.sh 
Georges-MacBook-Pro:cmp gzhao$ tail -f mynode.log 
Wed, 20 Jun 2018 23:17:29 GMT express-session deprecated undefined resave option; provide resave option at app.js:18:9
Wed, 20 Jun 2018 23:17:29 GMT express-session deprecated undefined saveUninitialized option; provide saveUninitialized option at app.js:18:9


(7) Run testing:
http://localhost/


(8) Stop the server
sudo sh stopNode.sh 

(9) Check in the feature branch (git add, git commit, and git push origin <branchname>)

(10) generate git pull request (from git web: https://github.com/chainmaporg/cmp)


# Code reviewers

* Review the code and test case
* Merge the code into the feature branch

# Release engineer

* Merge the code from feature branch into main(master branch)
* Deploy into production
# Git and GitLab Practical Assignment

<img width="467" height="570" alt="image" src="https://github.com/user-attachments/assets/434f41c3-ef61-4dcd-8310-e9b33f31eb03" />
<img width="450" height="415" alt="image" src="https://github.com/user-attachments/assets/0e438dc6-d67d-4d49-8279-bdea5bcdac2a" />



## Project Overview
### This project demonstrates a professional DevOps workflow involving multi-platform collaboration between GitHub and GitLab. The goal is to manage repositories, implement proper access control, and set up automated repository mirroring. ##

## Part 1: GitHub Workflow
**1. Repository Setup**
The following repositories have been initialized on GitHub:

## Public Repository: 
<img width="1366" height="768" alt="Screenshot (246)" src="https://github.com/user-attachments/assets/c7437128-b5a7-42d0-80ec-4d3ecb81d846" />



## Private Repository:
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/947bbdf6-9f31-4dcf-9f86-d502b96a22b7" />




### 2. Local Development & Branching

**The repositories were cloned locally using HTTPS.**


**Clone command for private repository**
~~~
git clone https://github.com/sakshigit07/Private-repo1.git 
~~~

**Clone command for public repository**
~~~
git clone https://github.com/sakshigit07/Public-repo.git
~~~

I have used this repository for mirroring task also. Subtask 5: Repository Mirroring


### In the private repo:

**Create a branch called dev .**

<img width="1366" height="768" alt="Screenshot (256)" src="https://github.com/user-attachments/assets/b3f5419d-b48c-4fb0-8f34-a2dc0572659b" />



### Used commands :

~~~Commands
git branch
git branch dev
git checkout dev 

(To create and switch at a time : git checkout -b dev)
~~~

## Add a few files (e.g.,index.html , readme.md ) and make at least two commits

<img width="1366" height="768" alt="Screenshot (257)" src="https://github.com/user-attachments/assets/9152a605-3050-4397-959d-dfe79e536377" />


### Used commands : 
~~~Commands
git add .
git commit -m "added files"
~~~

## Push the dev branch to GitHub.
~~~commands
git remote add origin https://github.com/sakshigit07/Private-repo1.git
git remote 
git push -u origin dev
~~~

## Subtask 3: Collaboration Workflow
 On GitHub, create a Pull Request (PR) to merge dev into main .
 
 Review and merge the PR.
 
 Verify that changes are reflected in the main branch after merging. 

 <img width="1366" height="768" alt="Screenshot (249)" src="https://github.com/user-attachments/assets/32e71867-5ecc-476f-a074-bdb7860ce593" />

 ### PR and Merge succeed!!

# Part 2: GitLab Tasks

## Subtask 4: GitLab Repository Setup

### Create a private repository on GitLab.
<img width="1366" height="768" alt="Screenshot (250)" src="https://github.com/user-attachments/assets/47682b7b-9ddd-4b05-8686-a2e866b2f5ac" />

### Clone it on your local machine using SSH (not HTTPS).

To generate SSH key 
<img width="1366" height="768" alt="Screenshot (259)" src="https://github.com/user-attachments/assets/ee097d10-5c24-4aed-87b9-9425a35b087b" />
copy paste to GitLab website
** GitLab website > Edit profile > SSH key > Add new key > Add key**

### Create a simple project structure (e.g., src/app.py , docs/guide.md ).

<img width="1366" height="768" alt="Screenshot (254)" src="https://github.com/user-attachments/assets/fda8dfe3-ad61-421b-88ff-a083a0214e83" />

## Subtask 5: Repository Mirroring
<img width="1366" height="768" alt="Screenshot (252)" src="https://github.com/user-attachments/assets/e56b7a80-e913-47c2-9809-fb9dfb3a40f4" />


### Mirror repositories are https://github.com/sakshigit07/Public-repo and https://gitlab.com/sakshi9880305/private-repo


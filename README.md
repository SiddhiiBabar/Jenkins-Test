# Jenkins tast 
---
## MCQs Questions
---
### 1) What is Jenkins mainly used for?

- A Server Monitoring  
- B Continuous Integration and Continuous Delivery  
- C Database Management  
- D Container Orchestration  

**Ans: B**

---

### 2) Which type of job allows you to define build steps using code in Jenkins?

- A Freestyle Project  
- B Pipeline Project  
- C Multi-Configuration Project  
- D External Job  

**Ans: B**

---

### 3) Which file is used to define a pipeline in Jenkins?

- A pipeline.yaml  
- B dockerfile  
- C Jenkinsfile  
- D build.gradle  

**Ans: C**

---

### 4) What is the purpose of a Jenkins Agent (Node)?

- To store source code
- To execute jobs assigned by the Jenkins controller
- To manage plugins
- To configure webhooks

**Ans: B**

---

### 5) Which plugin is required to connect Jenkins with GitHub?

- Docker Plugin
- Git Plugin
- Kubernetes Plugin
- Maven Plugin

**Ans: B**

---

### 6) What is the purpose of a Webhook in Jenkins CI/CD?

- To install plugins
- To trigger build automatically on code push
- To secure Jenkins server
- To restart Jenkins

**Ans: B**

---

### 7) Which command is used inside Jenkins Pipeline to execute shell commands?

- bash
- cmd
- sh
- run

**Ans: C**

---

### 8) What is the purpose of post block in Jenkins Pipeline?

- Define environment variables
- Execute steps after pipeline stages
- Define agents
- Install plugins

**Ans: B**

---

### 9) What is the use of sshagent in Jenkins Pipeline?

- Install SSH on server
- Store SSH keys
- Use stored SSH credentials during execution
- Restart SSH service

**Ans: C**

---

### 10) What happens if a stage fails in Jenkins Pipeline (by default)?

- The pipeline continues to next stage
- The pipeline stops execution
- Jenkins restarts automatically
- All stages are skipped but marked successfu

**Ans: B**

---

## Scenario Based Questions

You are hired as a Junior DevOps Engineer in a startup fitness company called **FitLife Gym**.  
The development team has created a static HTML website for the gym.  
Your manager has assigned you the following tasks:

- Set up CI/CD infrastructure.
- Host the website on a target server.
- Ensure automatic deployment when code is pushed to GitHub.
- Troubleshoot and fix pipeline issues if deployment fails.

You are responsible for complete automation.

---

## Task 1: Infrastructure Setup

Create two Linux servers:

### 1. Jenkins Server

- Install Java  
- Install Jenkins  
- Configure required plugins  

![](./img/jenkins.png)


### 2. Target Server
- Install Nginx  
- Open port 80  
- Host the static website  

![](./img/target.png)

---

## Task 2: Create GitHub Repository

- Create a new public GitHub      repository:- `gym-static-website`
- Add code and push to GitHub

    ![](./img/git%20repo.png)

---

## Task 3: Make Required Change

- Modify the website:

  - Change: Hello from FitLife Gym
  - To: Hi from FitLife Gym

    ![](./img/git%20repo1.png)

- Push the changes to GitHub

---

## Task 4: Configure Webhook

- Configure GitHub webhook

   ![](./img/webhook.png)

- Trigger Jenkins job automatically on  push

   ![](./img/server.png)

## Task 5:

   ![](./img/hii.png)

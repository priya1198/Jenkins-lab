# Jenkins-lab
how to install and configure Jenkins on an Ubuntu server step by step.
Overview

This guide provides a complete step-by-step process for installing and configuring Jenkins on an Ubuntu server. Jenkins is an open-source automation server that helps you build, test, and deploy software continuously (CI/CD).


Install the required Java environment

Add the official Jenkins repository

Install and start the Jenkins service

Access the Jenkins web interface

Unlock Jenkins and install suggested plugins

Create your admin user and access the dashboard

Once completed, you’ll have a fully functional Jenkins instance ready for automating your development and deployment workflows. 

Step1: create a server , allow port 8080

<img width="1173" height="264" alt="Image" src="https://github.com/user-attachments/assets/783b75db-84c8-40b9-a0ef-9b31f0783402" />
<img width="1175" height="294" alt="Image" src="https://github.com/user-attachments/assets/581ccd29-5d31-4a8d-b7e8-269ab4fb6a43" />
<img width="782" height="697" alt="Image" src="https://github.com/user-attachments/assets/936e9fba-bece-4be1-99e6-2ee69046b5e4" />
<img width="1040" height="647" alt="Image" src="https://github.com/user-attachments/assets/f30231e9-26d1-463e-ae23-c14572385d5e" />

Step 2: Update and Install Java

Jenkins requires Java to run. First, update your system and install the OpenJDK 11 package.

sudo apt update
sudo apt install openjdk-11-jdk -y


<img width="828" height="59" alt="Image" src="https://github.com/user-attachments/assets/41e5abcf-d804-4f5e-a189-88d165bef01f" />

Step 3: Add Jenkins Repository

Add the official Jenkins package repository to your system so you can install Jenkins using apt


Add the Jenkins repository entry:

echo deb [signed-by=/usr/share/keyrings/jenkins-keyring.asc] \
  https://pkg.jenkins.io/debian-stable binary/ | sudo tee \
  /etc/apt/sources.list.d/jenkins.list > /dev/null

<img width="994" height="205" alt="Image" src="https://github.com/user-attachments/assets/48baeccc-9823-4e9e-8d9c-0ea1141f3197" />
<img width="1754" height="537" alt="Image" src="https://github.com/user-attachments/assets/08153d18-b24b-4ddc-b00f-1b78c89e4e10" />


Step 4: Start and Enable Jenkins

Once installed, start the Jenkins service and enable it to start automatically at boot:

sudo systemctl start jenkins
sudo systemctl enable jenkins


<img width="695" height="32" alt="Image" src="https://github.com/user-attachments/assets/ae01a2f9-e41d-4006-8cf6-ce02ac3838f8" />
<img width="724" height="41" alt="Image" src="https://github.com/user-attachments/assets/b3e59884-2b63-4631-9d8d-072205e6108e" />
<img width="1108" height="463" alt="Image" src="https://github.com/user-attachments/assets/01747ee1-c6e1-4a27-94ef-23ba14c408c7" />

step5: check the port running

<img width="1205" height="216" alt="Image" src="https://github.com/user-attachments/assets/f9990a8d-7c14-4d5a-946a-b143b466bba8" />
<img width="762" height="195" alt="Image" src="https://github.com/user-attachments/assets/b9285197-04a9-4ee7-abda-802fdeccfd92" />


Step 6: Access Jenkins Web UI

Open a web browser and go to:

http://<your-server-ip>:8080
Jenkins runs on port 8080 by default.

<img width="1527" height="787" alt="Image" src="https://github.com/user-attachments/assets/5a8c9651-d6c8-4d77-9d99-bde54251570d" />

Step 7: Unlock Jenkins

When you access Jenkins for the first time, it will ask for an initial admin password.

Get it by running:

sudo cat /var/lib/jenkins/secrets/initialAdminPassword


Copy the displayed password and paste it into the Unlock Jenkins page in your browser

<img width="981" height="90" alt="Image" src="https://github.com/user-attachments/assets/09ba998c-4ab9-4682-bbaf-782c2e85f827" />
<img width="1603" height="100" alt="Image" src="https://github.com/user-attachments/assets/43bc3f6e-fcc0-4eb6-a4f1-bea68f723182" />
<img width="1641" height="121" alt="Image" src="https://github.com/user-attachments/assets/9a2aeef8-d679-4354-9479-1f937eb6e34d" />


Step 8: Install Suggested Plugins

After unlocking, Jenkins will prompt you to install plugins.

Choose:

Install suggested plugins

Wait for the installation process to complete. Jenkins will automatically install the most commonly used plugins.

<img width="1276" height="666" alt="Image" src="https://github.com/user-attachments/assets/dd1d2acb-2d1d-48cf-ab50-4d41813114e2" />
<img width="1198" height="622" alt="Image" src="https://github.com/user-attachments/assets/259e8993-e7ca-4010-b8b9-678df06941ac" />


Step 9: Create an Admin User

Next, create your first Jenkins administrator account:

Username: (choose your username)

Password: (set your password)

Full name: (your name)

Email: (your email address)

Click Save and Continue.


<img width="605" height="384" alt="Image" src="https://github.com/user-attachments/assets/7815e544-584f-4fb0-903d-23e6932ccb40" />
<img width="1264" height="850" alt="Image" src="https://github.com/user-attachments/assets/3ad9b6b4-0229-44d3-8148-6dadbe2309e5" />


Step 10: Jenkins is Ready!

You’ll be redirected to the Jenkins Dashboard, which means your setup is complete. 🎉

You can now start creating jobs, connecting repositories, and automating your CI/CD pipelines.


<img width="1230" height="855" alt="Image" src="https://github.com/user-attachments/assets/6771f6e8-6b72-43c1-b4bf-9d73b038fca3" />

Step 11: Create a New Job

From the Jenkins Dashboard, click on “New Item” (or “Create a job”).

Enter a Job Name (for example, MyFirstJob).

Select “Freestyle project” and click OK.

You’ll be redirected to the job configuration page.

<img width="1354" height="502" alt="Image" src="https://github.com/user-attachments/assets/3e3e9906-342a-4ba3-a724-62291aecb17e" />
<img width="1269" height="484" alt="Image" src="https://github.com/user-attachments/assets/9d14a6a7-b508-4791-95d7-65c36bdea2c0" />
<img width="714" height="552" alt="Image" src="https://github.com/user-attachments/assets/300c16dc-9f22-426b-aa85-319d2cbc845e" />
<img width="1765" height="603" alt="Image" src="https://github.com/user-attachments/assets/967480bc-8ad8-4f9c-b695-2f5d2969f74b" />
<img width="1198" height="838" alt="Image" src="https://github.com/user-attachments/assets/f5f6ec4e-2a2e-4b70-a96c-fb4a5fc945a4" />


Step 12: Add a Build Step

Scroll down to the Build section and click “Add build step”.
You can choose from several options depending on your project type:

Example: Execute Shell (Linux)

To run shell commands:

echo "Building the project..."
echo "Hello, Jenkins!"

<img width="1354" height="502" alt="Image" src="https://github.com/user-attachments/assets/9402312c-ef06-4614-ae5e-168afbd3fb66" />
<img width="1269" height="484" alt="Image" src="https://github.com/user-attachments/assets/1458f052-a5ed-4773-bc1d-b74c5b79a99f" />
<img width="714" height="552" alt="Image" src="https://github.com/user-attachments/assets/37f519da-dd20-4957-acad-dde5495b6905" />

Step 13: Access the Workspace Folder

Each Jenkins job has its own workspace directory, where Jenkins stores:

Checked-out source code

Build outputs

Temporary files

To locate it:

Open your job in Jenkins.

In the left sidebar, click “Workspace”.

This opens the workspace folder in Jenkins


<img width="956" height="326" alt="Image" src="https://github.com/user-attachments/assets/9a259df3-d296-4bd7-9573-54c2e79f9b41" />
<img width="1195" height="819" alt="Image" src="https://github.com/user-attachments/assets/af057bf1-d600-478c-a3fd-ead584ded916" />
<img width="1919" height="601" alt="Image" src="https://github.com/user-attachments/assets/426dd0c1-e467-494b-8a2b-784d49a804a6" />
<img width="1006" height="681" alt="Image" src="https://github.com/user-attachments/assets/e02bd9da-df3f-428b-b6c1-e79c4ae32876" />
<img width="1881" height="620" alt="Image" src="https://github.com/user-attachments/assets/d45d179b-79d4-4cfc-b4bf-cafd96deb8be" />



step 14: check in the terminal with list to see the workspace folder

<img width="910" height="211" alt="Image" src="https://github.com/user-attachments/assets/a112178b-9a79-40df-8bae-12d026cda566" />
<img width="830" height="200" alt="Image" src="https://github.com/user-attachments/assets/bf8b10c7-6a0f-49df-87c0-e29fd2ee1914" />
<img width="706" height="110" alt="Image" src="https://github.com/user-attachments/assets/e3338c27-6c5a-48e0-bfc7-c92b5136d0d1" />
<img width="1771" height="268" alt="Image" src="https://github.com/user-attachments/assets/2e34b808-a14b-4808-b1bf-dcb193ed2b4c" />
 







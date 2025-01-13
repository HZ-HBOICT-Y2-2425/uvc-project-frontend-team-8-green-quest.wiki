# CIN Documentaton

## Learning outcome 2

###  Achieve manageability of your software project releases by choosing a branching model and corresponding workflow. 

#### 1.1 - Pull-requests are used to add new software to the main repository
<img width="1516" alt="Screenshot 2024-12-04 at 10 14 08" src="https://github.com/user-attachments/assets/f334a0c9-f6b7-482c-9aa3-4112034c95b3">

#### 2.1 - A branching model exists that supports collaboration between team members.
<img width="1594" alt="Screenshot 2024-12-04 at 10 16 04" src="https://github.com/user-attachments/assets/9745f9b9-d01e-4ab2-9de2-fddaf69cdaf3">

#### 2.2 - The branching model supports multiple feature development.
<img width="452" alt="Screenshot 2024-12-04 at 10 19 50" src="https://github.com/user-attachments/assets/3b47920a-e7d7-46eb-ba7e-d7d7b0b4d5d6">

#### 2.3 - The branching model supports multiple releases.
Our main branch is the branch where we develop our application. We use separate branches and we push them to the main branch to develop features. If multiple team members are collaborating on the same feature, each handling different tasks, they create a branch from main and they create their own branch from the feature branch. (MAIN->FEATURE-BRANCH->FEATURE_TASK).  Then we have a “releases” branch which contains the latest release. We will merge the main (development branch) with the releases branch at the end of each sprint. Finally, if we have to change something in the releases we will have another branch called hotfixes which we will use to merge with the release branch. 

## Learning outcome 3

### Design a deployment pipeline that runs a[n existing open source] software application and generates an automatic build. 

#### 1.1 - A suitable development pipeline is chosen for the application.
<img width="1299" alt="Screenshot 2024-12-04 at 10 24 28" src="https://github.com/user-attachments/assets/32983ffe-0267-4ff8-ae43-4ff1e9714e48">

#### 1.2 - A suitable development pipeline is chosen for the application.
<img width="584" alt="Screenshot 2024-12-04 at 10 25 57" src="https://github.com/user-attachments/assets/d704c2ec-b938-4b13-8b28-858525a0185c">

#### 2.1 - Developers are informed when a build fail.
<img width="394" alt="Screenshot 2024-12-04 at 10 27 36" src="https://github.com/user-attachments/assets/c8439fd6-66b8-4b00-87f7-4bc23f9b6ea5">

#### 2.2 - The development pipeline produces working software .
Explain how the pipeline works.

#### 2.3 - The operation of the pipeline is made, clear by means of a UML sequence diagram.
<img width="850" alt="Screenshot 2024-12-04 at 10 49 12" src="https://github.com/user-attachments/assets/a0f9dc47-3426-4518-93eb-0f0d0160ea18">

## Learning outcome 4

### Proof your solution by performing a complete release from a change in code that generates corresponding executables executing all the steps of a release management cycle. 

#### 1.1 - The software is released to the end user.

Yes, we have a release branch where you can find all the releases that we have with the working software. 

#### 1.2 - Every release is based on well formatted user stories.

[Link](https://github.com/orgs/HZ-HBOICT-Y2-2425/projects/1)

#### 1.3 - Sprint planning is being held.

We can show again the github with all the tasks that are left. Also our calendar on outlook proves that we are planning ahead with all the stand-ups we have allocated.

#### 1.4 - Smoke test is being held.

<img width="527" alt="Screenshot 2024-12-04 at 10 53 54" src="https://github.com/user-attachments/assets/dd969f19-7045-4d1d-8d38-bac0983e946c">

#### 2.1 - A feature release has been realised.
For this part we can say that we have a branch for the release and whenever we have another release, we update that branch with a different tag. 

#### 2.2 - An overview exists of all released user stories.

[Release](https://github.com/HZ-HBOICT-Y2-2425/uvc-project-frontend-team-8-green-quest/releases/tag/v1.0.0)

#### 2.3  - The backlog contains all the items with the mathematics equation.

[Link](https://github.com/orgs/HZ-HBOICT-Y2-2425/projects/1)

#### 2.4 - The new software is tested locally.

Yes, everything we do is being tested locally.

## Learning outcome 5

### Guarantee software quality by enabling quality tools and executing unit tests.

#### 1.1 - Unit tests are executed locally inside the IDE.

As of now only backend unit tests are working. 

#### 2.1 - Unit tests are automatically executed inside the development pipeline.
Yes, we have them in the pipeline. 

#### 2.2 - A linter is added to the pipeline and adjusted .
Yes, this is also added to the pipeline. 

 


 

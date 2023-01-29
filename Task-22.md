 ### Day-22 : Getting Started with Jenkins 😃
What is Jenkins?
Jenkins is an open source continuous integration-continuous delivery and deployment (CI/CD) automation software DevOps tool written in the Java programming language. It is used to implement CI/CD workflows, called pipelines.

Jenkins is a tool that is used for automation, and it is an open-source server that allows all the developers to build, test and deploy software. It works or runs on java as it is written in java. By using Jenkins we can make a continuous integration of projects(jobs) or end-to-endpoint automation.

Jenkins achieves Continuous Integration with the help of plugins. Plugins allow the integration of Various DevOps stages. If you want to integrate a particular tool, you need to install the plugins for that tool. For example Git, Maven 2 project, Amazon EC2, HTML publisher etc.

Let us do discuss the necessity of this tool before going ahead to the procedural part for installation:

Nowadays, humans are becoming lazy😴 day by day so even having digital screens and just one click button in front of us then also need some automation.

Here, I’m referring to that part of automation where we need not have to look upon a process(here called a job) for completion and after it doing another job. For that, we have Jenkins with us.
Note: By now Jenkins should be installed on your machine(as it was a part of previous tasks, if not follow [Installation Guide](https://youtu.be/OkVtBKqMt7I))

### Tasks:
1. What you understood in Jenkin, write a small article in your own words (Don't copy from Internet Directly)
2. Create a freestyle pipeline to print "Hello World!! Hint: Use the link for [Article](https://www.geeksforgeeks.org/what-is-jenkins)

Don't forget to post your progress on Linkedin. Till then Happy learning :)


***
### Jenkins in my own words:
Jenkins is CICD tool used for automating the jobs and helps developers to build, test and deploy software. . A job is nothing but a automated process of build our source code. It performs CI continuous integration and CD continuos delivery. 
Continuous Delivery (CD) is the practice of continuously building, testing and preparing software for release, but not necessarily releasing it to production automatically.
Continuous Deployment (CD) takes CD a step further and automatically releases code changes to production as soon as they pass all tests.

In summary, CD is a step towards CD, but CD fully automates the release process to production.

### Create a freestyle pipeline to print "Hello World!! 
A Jenkins pipeline is nothing but a sequence of steps that are linked together.


<img width="892" alt="image" src="https://user-images.githubusercontent.com/41734473/215253553-7717f256-72ba-4d3c-a138-ec7cb6993bc6.png">


choose freestyle project


<img width="586" alt="image" src="https://user-images.githubusercontent.com/41734473/215253586-ca018b6e-cb9a-4ae8-bada-123b61cf5196.png">


As of now we are not going with git so source code management is none.


<img width="734" alt="image" src="https://user-images.githubusercontent.com/41734473/215253649-d8886aeb-1764-4fc0-83ca-d607117820d7.png">


We will use execute shell


<img width="610" alt="image" src="https://user-images.githubusercontent.com/41734473/215259142-b2540112-c9a7-406d-9c6e-2a797f8a44c0.png">


<img width="663" alt="image" src="https://user-images.githubusercontent.com/41734473/215259170-cd735694-0af0-401b-88b2-639b9b6b9aff.png">

We created a freestyle pipeline which print hello world :)
# Table of Content

[Overview](Overview-of-my-Document)

[Learning Objectives](Learning-Objectives-of-my-Document)

[Prerequisites](Prerequisites-of-my-Document)

[Getting Started](Getting-Started-Instructions-of-my-Document)

[Step-by-Step Deployment Process](Step-by-Step-Deployment-Process]-Instructions-of-my-Document)

## Overview
In this article, we will learn how to deploy a virtual machine step-by-step.

An Azure virtual machine is an on-demand, scalable computer resource that is available in Azure. Virtual machines are generally used to host applications when the customer requires more control over the computing environment than what is offered by other computing resources

## Learning Objectives
Successfully deploy a virtual machine following the step-by-step process provided by achieving the following learning objectives:
* Set up an account to begin the process of deploying your Virtual Machine.
* Use the Azure Portal to deploy a virtual machine.

## Prerequisites
1. Have a working electronic device eg. laptop or desktop.
2. Be connected to the internet.
3. Sign in or Create an account.
<img width="338" alt="Screenshot 2022-06-12 at 15 30 32" src="https://user-images.githubusercontent.com/80200611/173252980-fb06591b-0b4f-4a9f-84c5-0f403b842141.png">

## Getting Started

### Setting up your account/profile

1. <img width="450" alt="Screenshot 2022-06-12 at 22 55 08" src="https://user-images.githubusercontent.com/80200611/173255247-c3555a04-5ebc-4105-af19-1da0cd2f3ad7.png">  
2. <img width="226" alt="Screenshot 2022-06-12 at 22 58 44" src="https://user-images.githubusercontent.com/80200611/173253773-23d14478-f713-4dc7-803d-6f4580f3788a.png"> 
3. <img width="328" alt="Screenshot 2022-06-12 at 23 15 11" src="https://user-images.githubusercontent.com/80200611/173253884-6a058ecf-fac1-41e6-a60f-13277e6d1c67.png">
 
Define the "identity verification"

4. <img width="440" alt="Screenshot 2022-06-12 at 23 28 04" src="https://user-images.githubusercontent.com/80200611/173254374-ce95df58-b796-494c-854d-a99a090de4b1.png"> 
5. <img width="395" alt="Screenshot 2022-06-13 at 00 11 05" src="https://user-images.githubusercontent.com/80200611/173255695-5aeb47ae-7cc7-41a0-8a97-9152323a19ec.png">

Click on "Submit"

6. <img width="450" alt="Screenshot 2022-06-13 at 00 04 23" src="https://user-images.githubusercontent.com/80200611/173257669-dc925e83-18c1-4959-9090-da040f9de9dc.png">


### Step-by-Step Deployment Process

1. Click on "Go to the Azure portal" and then select
<img width="440" alt="Screenshot 2022-06-12 at 15 43 28" src="https://user-images.githubusercontent.com/80200611/173257692-7acc4817-39c5-42c9-a4d2-074239e8100d.png">

2. Select from the options "Deploy a virtual machine"
<img width="440" alt="Screenshot 2022-06-12 at 15 44 08" src="https://user-images.githubusercontent.com/80200611/173257717-15d3df60-e408-48a0-8b4a-fd496d0f4801.png">

3. Pick the system you will be working with 
<img width="450" alt="Screenshot 2022-06-13 at 00 43 15" src="https://user-images.githubusercontent.com/80200611/173257734-4a0377d6-acd2-41b0-9f39-beaf4f222bb5.png">

4. Click on the "Basics tab", configure the following settings:
<img width="450" alt="Screenshot 2022-06-13 at 02 01 10" src="https://user-images.githubusercontent.com/80200611/173258965-f242024f-8dce-4b98-b76b-b10e3d81c280.png">
<img width="490" alt="Screenshot 2022-06-13 at 01 56 52" src="https://user-images.githubusercontent.com/80200611/173258897-db750453-cf5b-4252-ba32-ddf6fcf99065.png">


* Subscription: Leave the default subscription

* Resource group: Select the pre-provisioned group from the dropdown.

* Virtual machine name: Enter a unique name

* Region: Select the same region as your Resource Group

* Availability Options: Can be left default (No redundancy)

* Image: Use Windows Server 2019 Datacenter – Gen2

* Azure Spot Instance: Leave "Unticked"

* Size: Leave the Default (Standard DS1_v2)

* Username: chooseusername

* Password: createPassword!

* Confirm password: createPassword!

* Public inbound ports: Leave as default, It should enable Remote Desktop access to your system.

* Licensing: Leave "unticked"

5. Select "Review + Create" at the bottom of the page

6. You should see "Validation passed" 

7. Click "Create" at the bottom of the page

<img width="450" alt="Screenshot 2022-06-12 at 16 00 11" src="https://user-images.githubusercontent.com/80200611/173258734-bc5b349a-67a8-41ec-9215-ed95c18fd3f2.png">
<img width="450" alt="Screenshot 2022-06-12 at 16 00 45" src="https://user-images.githubusercontent.com/80200611/173258739-59f5fdfa-5adf-4d1c-baf1-4728c25f7d4a.png">





 
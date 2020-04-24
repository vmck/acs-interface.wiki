Setting up an assignment has three parts:
1. Building a VM image specific to your requirements
2. Configuring a github repository
3. Configuring VMCK v2 to supply itself from that repo

***

## Building a VM image

This is the part where you customize the submissions' testing environment. Please refer to [vmck/image-builder](https://github.com/vmck/image-builder) on how to build such an image. If you built your image by creating a branch on vmck/image-builder then your VM image is already deployed on the server otherwise if you built it locally you must have it archived as a `tar.gz` and moved on the VMCK server. To do so contact one of the maintainers.

## Configuring a github repository

You can use an existing repository by creating a folder or a new branch. You can also use a new repository if you wish. In there you must have the following files:
* checker.sh
* artifact.zip
* config.ini

### artifact.zip
This is the archive that contains your tests and any other files that you require on the VM.

### checker.sh 
This is the script that is run on the machine. It is at the root of the folder /vagrant. Initially when the machine is started the folder structure is the following:  
**/vagrant/**  
|---> checker.sh  
|---> artifact.zip  
|---> archive.zip  

In the script you must first unzip both files before you can continue with the actual testing. (archive.zip is the student's archive)

NOTE: The machine has a network restriction, so you cannot connect to the internet.

### config.ini
This file describes what resources your VM will use as well as if there will be any penalties for submissions after the soft deadline (if there is one). It is made up of two sections **[VMCK]** and **[PENALY]**.  

The **[VMCK]** section has the following options:
* image_path - this is the path on the server to the image that you built at step 1. Usually this field will only have the name of the file (e.g. `assignment1.qcow2.tar.gz`).
* memory - this field defines how much memory (in MB) should the machine have.
* cpus - defines how much computational power the machine should have. Currently 1 core is equivalent to 3 GHz.

NOTE: For the resources we recommend 1 cpu and 512 MB of ram or a maximum of 1024 MB of ram. 

The **[PENALTY]** section has the following option:
* PenaltyWeights - comma separated values. These values are deducted from the student's total score if he sends his submission after the soft deadline. E.g.:  
  
Before 24h have passed after the soft deadline:  
--> Student_score = Score_from_tests - PenaltyWeights[0]   
  
After 24h but before 48h have passed after the soft deadline:  
--> Student_score = Score_from_tests - PenaltyWeights[0] - PenaltyWeights[1]   


An example of a configured repository can be found [here](https://github.com/vmck/assignment).

## Configuring VMCK
  
#### Requirements:
* You need to have access to the **admin** page for V2 vmchecker.
* You must have a course set up.

#### Creating an assignment:
1. Go to [https://v2.vmchecker.cs.pub.ro/admin/](https://v2.vmchecker.cs.pub.ro/admin/) and login
2. Under `Interface` click on `Assignments`
3. Click on `Add Assignment` in the upper right corner
4. You will be presented with the following fields that you must fill:  
  * **Course** - Select the course id to which your assignment belongs  
  * **Code** - Unique identifier of your assignment. It should respect a pattern, like `{code_id}-{homework_number}`. (e.g. pc-01)  
  * **Max Score** - Maximum score of your assignment. Usually it excludes any bonus points for the assignment. This field is only for esthetic reasons and it does not influence any logic. (_Note_: the minimum score is 0, if the total score is negative it will be clipped)  
  * **Deadline soft** - The date and time after which the penalty points apply to a submission's score.  
  * **Deadline hard** - The date and time after which a student is unable to upload.  
  * **Min time between uploads** - Time, in seconds, before a student can create a new submission.  
  * **Repo url** - URL to the github repository where the checker is published (e.g.: `https://github.com/vmck/assignment`)
  * **Repo branch** - Name of the branch for that repository (_Note_: Left empty, it defaults to `master`)
  * **Repo path** - Path to the folder where your checker is located (e.g. path/in/repository). 
  * **Language** - The programming language in which the students' solutions will be coded. This is intended to let MOSS know what programming language is used.(_Note_: If you do not intend to use MOSS you can leave the setting on default, i.e. `c`)

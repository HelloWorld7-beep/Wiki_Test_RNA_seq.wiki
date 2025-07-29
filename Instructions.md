# Table of Contents
* [Getting Started](https://github.com/HelloWorld7-beep/Wiki_Test_RNA_seq/wiki/Instructions#getting-started)
* [Using the Console User Interface](https://github.com/HelloWorld7-beep/Wiki_Test_RNA_seq/wiki/Instructions#using-the-console-user-interface)
  * [Starting the workflow](https://github.com/HelloWorld7-beep/Wiki_Test_RNA_seq/wiki/Instructions#1-starting-the-workflow)
  * [Setting up the workflow](https://github.com/HelloWorld7-beep/Wiki_Test_RNA_seq/wiki/Instructions#2-setup-the-workflow)
  * [Checking Options](https://github.com/HelloWorld7-beep/Wiki_Test_RNA_seq/wiki/View-Current-Options)
  * Running a job
  * Viewing a job
  * Checking logs
* [Retrieving the output](https://github.com/HelloWorld7-beep/Wiki_Test_RNA_seq/wiki/Instructions/_edit#retrieving-your-output)

# Getting Started

***

### 1. Clone the github repository

  - **a.** Connect to Anvil through a terminal. If you don't have ssh keys setup, you can login to [Open On demand] (https://ondemand.anvil.rcac.purdue.edu/pun/sys/dashboard) and go to Clusters located at the top, then select Anvil Shell Access.
   
    ![image](https://github.com/user-attachments/assets/035eb153-9228-475a-99ff-92e287a27b00)

  - **b.** Navigate to an appropriate directory to clone the repository. We recommend the project directory for Anvil.

    * To change to the project directory, type `cd $PROJECT`. 

    * If you would like to see what is in your project directory, type `ls`.

    * To change to a subfolder in the project directory, type `cd` and the name of a directory that you see in `ls`. Additional commands can be found [here](https://github.com/HelloWorld7-beep/Wiki_Test_RNA_seq/wiki/Basic-Linux-Commands).

  - **c.** Once in your desired folder, you can now clone the repo. 

    + Type `git clone (add link here)`.


***

### 2. Change to the HPC-RNA-seq workflow directory

  - **a.** Type `cd HPC-RNA-seq`.


***

### 3. Run the console user interface.

  - **a.** Type `module load conda`

  - **b.** Type `python HPC_RNA_seq_interface.py`

Congrats! This user interface will take you through all of the steps of the workflow. It is recommended to put the terminal to full screen when using the user interface.


***


# Using the Console User Interface

### 1. Starting the workflow
  - **a.** Select the Start button
![image](https://github.com/user-attachments/assets/7378a5e8-da22-4e00-98b5-22fe7eacbf18)

***


### 2. Setup the workflow
We will call the page with the steps our main menu for the remainder of the instructions.

  - **a.** Select the Setup button
![](https://github.com/user-attachments/assets/523b3f21-4319-4755-89f9-b72b5e8ca197)

  - **b.** Type in your username and a label for your workflow. Optionally, you may type in your email to receive updates on jobs or your allocation id if you would like to use a different one than the default.
    * Your username is in the format _x-username_. It is listed in the top right of onDemand.
    * The workflow label will be used to create new folders to keep track of your data for this run of the workflow. For example, if you are using Arabidopsis Thaliana data, then you might call your workflow label arabidopsis_thaliana.

    ![image](https://github.com/user-attachments/assets/2fd96801-ea9e-4150-8d7b-6df7bd31ec5f)

  - **c.** Select the Submit button. Instructions will appear at the bottom once submitted.

    ![image](https://github.com/user-attachments/assets/401f4e44-76f4-47f6-8de0-dc6fadc2f4a0)

***

### 3. Importing data
  - **a.** Place your raw data files (fastq files) in the data workflow folder inside the data folder. You have multiple options:
    * Use On demand 

      The steps are provided below or for more detailed instructions, you can go [here](https://github.com/HelloWorld7-beep/Wiki_Test_RNA_seq/wiki/Importing- and-Exporting-files-with-OnDemand).

                 1. Select Files at the top from the On demand dashboard.
                 2. Select the directory that you put the workflow in. If you followed the previous instructions, this will be the Project directory.
                 3. Select the HPC-RNA-seq folder.
                 4. Select data.
                 5. Select the folder that matches your workflow label.
                 6. Select upload in the top right or drag and drop files in.
             
    * Use [SFTP](https://github.com/HelloWorld7-beep/Wiki_Test_RNA_seq/wiki/SFTP) (Secure File Transfer Protocol)


  - **b.** Place or import your annotation file (gtf file) and reference genome (fa file) into the data workflow folder. You have multiple options:
    
    * import the data using a link

      The steps are provided below or for more detailed instructions, you can go [here](https://github.com/HelloWorld7-beep/Wiki_Test_RNA_seq/wiki/Importing-data-using-a-link).

                 1. Press the back button on the setup page to return to the main menu.
                 2. Select the import data button at the bottom.
                 3. Copy and paste the link to a zip file for your file into the box and press the corresponding button.
                 For issues copying and pasting, check the [tips]. The file will automatically be unzipped and placed into the right folder. Links can be copied from sites like Ensembl. 
             
    * use On demand

      The steps are provided below or for more detailed instructions, you can go [here](https://github.com/HelloWorld7-beep/Wiki_Test_RNA_seq/wiki/Importing-and-Exporting-files-with-OnDemand).

                 1. Select Files at the top from the On demand dashboard.
                 2. Select the directory that you put the workflow in. If you followed the previous instructions, this will be the Project directory.
                 3. Select the HPC-RNA-seq folder.
                 4. Select data.
                 5. Select the folder that matches your workflow label.
                 6. Select upload in the top right or drag and drop files in.

    * Use [SFTP](https://github.com/HelloWorld7-beep/Wiki_Test_RNA_seq/wiki/SFTP) (Secure File Transfer Protocol)


***

### 4. Going through the steps
The following shows how a user can run the steps. Some steps allow you to edit options. Options that are required are indicated by a *. All steps allow you to 'run' the step, which sends a job to Anvil that performs the step.

  - **a.** Select Step 1

  ![image](https://github.com/user-attachments/assets/c92d0ec5-72b1-45b0-bc02-9914c0c1eb53)

  - **b.** Select the Run button. This sent a job to Anvil's job queue.

  ![image](https://github.com/user-attachments/assets/6844f1f0-d420-4431-9c4a-c13b996dd3b8)

  ![image](https://github.com/user-attachments/assets/045ecef5-2f04-492d-aecb-3bcec08e573f)

  - **c.** Select the View/Cancel jobs button and view your job.
  
  ![image](https://github.com/user-attachments/assets/8bbcceda-c55e-43d8-86c2-c6a27b71fb05)
  ![image](https://github.com/user-attachments/assets/a9184e91-d4ee-45a2-b915-da1eda4af351)


***

### 5. Checking a job's status from the main menu

  - **a.** Go to the main menu

  - **b.** Select the View/Cancel jobs button

  ![image](https://github.com/user-attachments/assets/4ce0532f-50a0-462f-a9c7-1fcc3fa974ab)

  - **c.** View the job

The job status page will show you the jobs that are currently in the queue. They include the job id, your username, allocation id, the name of the job, the nodes, cpus, time limit for the job, job status, and the time that the job has currently run for.

![image](https://github.com/user-attachments/assets/47639358-c93b-4a79-b2ca-0a7370327175)

  - **d.** Update the job status page

The job status page is static, so it must be manually updated by pressing the Update Job Queue button. If you press the button and a job has disappeared, this likely means the job has finished running. For more information about jobs, go [here].

![image](https://github.com/user-attachments/assets/5f74c6e8-4f7e-4884-8998-8a2268568d52)

From here, you can follow the same process for each step. It is important to note that as of now, each step relies on the previous step, so you must wait until one step is finished to run the next one.


***

# Retrieving your output
There are multiple ways to get the output of each step. The first thing to note is the basic file structure of the workflow:

              ├── HPC_RNA_seq_interface.py
              ├── 📁 1_quality
              │      └── ⭐workflow_label⭐
              ├── 📁 2_trimming
              │      └── workflow_label
              ├── 📁 3_mapping 
              │      └── workflow_label
              ├── 📁 4_quantification
              │      └── workflow_label
              ├── 📁 5_diff_exp_analysis
              │      └── workflow_label
              └── 📁 6_enrich_analysis
                     └── workflow_label

For each step, you can find the associated output under the folder that matches the step. For example, the step 1 output which includes quality assessments of your raw reads will be located under the folder _1_quality_ inside a folder named after your workflow label as indicated by the ⭐s on the diagram.

Below are steps for retrieving Step 1's output.

### 1. Finding the output

-  There are multiple options for getting to the output:
    * On demand

      For more detailed instructions, you can go [here](https://github.com/HelloWorld7-beep/Wiki_Test_RNA_seq/wiki/Importing-and-Exporting-files-with-OnDemand#exporting-data).

                 1. Select Files at the top from the On demand dashboard.
                 2. Select the directory that you put the workflow in. If you followed the previous instructions, this will be the Project directory.
                 3. Select the HPC-RNA-seq folder.
                 4. Select 1_quality.
                 5. Select the folder that matches your workflow label,  ex: arabidopsis_thaliana


    * [SFTP](https://github.com/HelloWorld7-beep/Wiki_Test_RNA_seq/wiki/SFTP) (Secure File Transfer Protocol)

                 Use the path for ../1_quality/workflow_label, ex: ../1_quality/arabidopsis_thaliana

                 *You can get the absolute path by changing to the 1_quality/workflow_label folder and using pwd.

### 2. Viewing and downloading the output

-  There are multiple options for viewing the output:

    * On demand

      For more detailed instructions, you can go [here](https://github.com/HelloWorld7-beep/Wiki_Test_RNA_seq/wiki/Importing-and-Exporting-files-with-OnDemand#exporting-data).

                1. Select the three dots next to your desired file.
                2. Select download
                *For multiple files, select the checkbox next to each desired file and select download at the top of the page.

    * [SFTP](https://github.com/HelloWorld7-beep/Wiki_Test_RNA_seq/wiki/SFTP) (Secure File Transfer Protocol)

                Files can be viewed locally after using SFTP.


# Instructions


***


## Getting Started

### 1. Clone the github repository into an appropriate directory. 
a. Connect to Anvil through a terminal. If you don't have ssh keys setup, you can login to [Open On demand](https://ondemand.anvil.rcac.purdue.edu/pun/sys/dashboard) and go to Clusters located at the top, then select Anvil Shell Access.

![image](https://github.com/user-attachments/assets/035eb153-9228-475a-99ff-92e287a27b00)

b. Navigate to an appropriate directory to clone the repository. We recommend the project directory for Anvil.

* To change to the project directory, type `cd $PROJECT`. 

* If you would like to see what is in your project directory, type `ls`.

* To change to a subfolder in the project directory, type `cd` and the name of a directory that you see in `ls`. Additional commands can be found [here](https://github.com/HelloWorld7-beep/Wiki_Test_RNA_seq/wiki/Basic-Linux-Commands).

c. Once in your desired folder, you can now clone the repo. 

* Type `git clone (add link here)`.

### 2. Change to the HPC-RNA-seq workflow directory

a. Type `cd HPC-RNA-seq`.

### 3. Run the console user interface.

a. Type `module load conda`

b. Type `python HPC_RNA_seq_interface.py`

Congrats! This user interface will take you through all of the steps of the workflow.


***


## Using the Console User Interface

### 1. Starting the workflow
a. Select the Start button
![image](https://github.com/user-attachments/assets/7378a5e8-da22-4e00-98b5-22fe7eacbf18)

### 2. Setup the workflow
a. Select the Setup button
![image](https://github.com/user-attachments/assets/f04be179-6056-4ecf-acc4-5bb19f0fabbd)

b. Type in your username and a label for your workflow. Optionally, you may type in your email to receive updates on jobs or your allocation id if you would like to use a different one than the default.
* Your username is in the format _x-username_. It is listed in the top right of onDemand.
* The workflow label will be used to create new folders to keep track of your data for this run of the workflow. For example, if you are using Arabidopsis Thaliana data, then you might call your workflow label arabidopsis_thaliana.

![image](https://github.com/user-attachments/assets/0df2dfd6-2584-4c93-ba4b-bbc9782426b2)

c. Select the Submit button. Instructions will appear at the bottom once submitted.

![image](https://github.com/user-attachments/assets/cdec8caa-ce46-4ed0-a094-245cb11ec501)

### Importing data
a. Place your raw data files (fastq files) in the workflow folder inside the data folder. You have multiple options:
* Use On demand

                 1. Select Files at the top from the On demand dashboard
                 2. Select the directory that you put the workflow in. If you followed the previous instructions, this will be the Project directory
                 3. Select the HPC-RNA-seq folder
                 4. Select data
                 5. Select the folder that matches your workflow label
                 6. Select upload in the top right or drag and drop files in
                
                 For more detailed instructions, you can go here.

* Use sftp (Secure File Transfer Protocol)




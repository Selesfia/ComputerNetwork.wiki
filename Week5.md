# AI Tools
## NotebookLM

NotebookLM is an AI-powered note-taking assistant developed by Google. It aims to help users organize, summarize, and query their notes efficiently, especially when dealing with long documents or large amounts of information.

Some key features of NotebookLM include:

* Smart Summaries: It can generate concise summaries of existing notes, helping users quickly review key points.
* Contextual Answers: Users can ask questions based on the content of their notes, and NotebookLM will provide relevant answers drawn from the notes.
* Quick Search: The tool allows users to rapidly locate specific information within their notes, understanding the context of questions to deliver the most appropriate answers.
* Automatic Associations: It can suggest related content or knowledge based on the information within the notes, helping users expand their understanding or explore new connections.
NotebookLM is especially useful for students, researchers, or professionals who need to manage large volumes of text. It helps reduce the time spent searching, summarizing, and organizing notes.
[Link](https://notebooklm.google/) 

## ChatGPT 
The new voice command feature in ChatGPT allows users to engage in hands-free interaction using spoken language. This functionality is powered by OpenAI’s Whisper speech recognition system, which accurately transcribes voice input into text. Additionally, ChatGPT can respond with a realistic, human-like voice, thanks to its advanced text-to-speech capabilities. This feature is particularly useful for users who want a more conversational experience, allowing them to ask questions, request actions, or explore topics using only their voice.

# Set Up Budget Alert on GCP 

1. Go to the GCP Console: Navigate to the GCP Billing Console.
2. Create a Budget:
* Click on Billing in the side menu.
* Select Budgets & alerts from the left-hand menu.
* Click Create budget.
3. Define Your Budget:
* Choose the billing account for which you want to set a budget.
* Set a name for your budget.
* Specify a budget amount (monthly, quarterly, or annually).

![](https://github.com/Selesfia/ComputerNetwork/blob/main/08-10(1).png)
![](https://github.com/Selesfia/ComputerNetwork/blob/main/08-10(2).png)

4. Set Alerts:
* You can set thresholds for budget alerts (e.g., 50%, 90%, 100% of your budget).
* These thresholds will trigger an email notification when your spending approaches or exceeds the set percentage.
* You can add multiple email recipients for these alerts.

![](https://github.com/Selesfia/ComputerNetwork/blob/main/08-10(3).png)

5. Optional: Add Conditions:
You can set up specific conditions, like filtering alerts based on projects, services, or labels, to monitor certain types of spending.
Review and Save: After setting up the budget and alerts, review the settings and click Save to activate your budget alerts.

Once set, you’ll receive email notifications when your spending reaches the defined thresholds, helping you keep track of your GCP costs in real-time.

# Creating GCP Cloud Storage (Bucket)
1. Go to Cloud Storage: In the navigation menu, click on Storage and select Browser.
2. Create a New Bucket:
* Click on the Create bucket button.
3. Name Your Bucket:
Enter a globally unique name for your bucket (bucket names must be unique across all of Google Cloud).
4. Choose a Location Type:
* In the Choose where to store your data section, select Region.
5. Select the Region:
* Choose a specific region (e.g., us-central1, europe-west1, asia-east1). The data in this bucket will only be stored in this region, which can help minimize latency for regional users but offers no redundancy outside the region.
6. Choose a Storage Class:
* Select a storage class based on your needs (Standard, Nearline, Coldline, or Archive).
7. Review and Create:
* Review the settings and click Create to finalize the bucket creation.

![](https://github.com/Selesfia/ComputerNetwork/blob/main/08-10(5).png)

Notes:
* Standard -> Best for data that requires frequent access
* Nearline -> Ideal for data that is infrequently accessed, like backups or data that you access around once a month
* Coldline -> Suitable for data accessed less than once a year, such as disaster recovery files or archival storage
* Archive -> Best for long-term archival data that you may only need to access less than once a year, such as compliance data or long-term backups


# Upload and Copying Files to Bucket
## Manually Using Cloud Shell
1. Activate your cloud shell
2. Click the upload button and choose the file/folder that you want to upload

![](https://github.com/Selesfia/ComputerNetwork/blob/main/08-10(19).png) 

3. Input the following command `ls` to check whether your file/folder has been successfully uploaded

![](https://github.com/Selesfia/ComputerNetwork/blob/main/08-10(20).png)

## Using `gsutil` Command to Copy Files and Folder to Bucket
1. After uploading the file to Cloud Shell, use the gsutil command to copy the file from Cloud Shell to your Google Cloud Storage bucket.

```
gsutil cp /path/to/file gs://your-bucket-name
```

2. After uploading the folder to Cloud Shell, use the gsutil command to copy the folder from Cloud Shell to your Google Cloud Storage bucket.
 

```
gsutil cp -r /path/to/file gs://your-bucket-name
```

3. Replace `/path/to/file` with the location of the file in your Cloud Shell and `your-bucket-name` with the name of your Cloud Storage bucket.

![](https://github.com/Selesfia/ComputerNetwork/blob/main/08-10(8).png)

Notes: 
1. `gsutil cp -r gs://huzhenen-mygcp-bucket .` This command will recursively copy all files and directories from your Cloud Storage bucket (huzhenen-mygcp-bucket) to the current directory (.) in your local machine or Cloud Shell environment.

## Access the Files Using Apache2
1. Connect to your VM and make sure the files that you want to access are uploaded by using the `ls` command

![](https://github.com/Selesfia/ComputerNetwork/blob/main/08-10(7).png)

2. Input the following command. Change `huzhenen-mygcp-bucket` to the name of your bucket. And make sure that you are back to root directory if not simply input `cd ..`

```
sudo apt install apache2
sudo apt update
sudo cp -r huzhenen-mygcp-bucket/ /var/www/html
```

Result：

![](https://github.com/Selesfia/ComputerNetwork/blob/main/08-10(10).png)

# How to Connect VM1 to VM2
1. Prepare 2 VM
2. Go to the Google Cloud Console and navigate to Compute Engine > VM instances. Find the internal IP addresses for both VMs

https://github.com/Selesfia/ComputerNetwork/blob/main/08-10(21).png

3. SSH both your VM and set the root password `sudo passwd root` and change to root user by typing `su` and input the password that you just created
4. At VM2 input `cd`, `sudo apt install vim -y`
5. `vim /etc/ssh/sshd_config`
6. Add a new line `PermitRootLogin yes`. To exit and commit the change you made simply click escape button and type ":wq"

![](https://github.com/Selesfia/ComputerNetwork/blob/main/08-10(12).png)

7. `sudo systemctl restart sshd`
8. Back at VM1, `ssh-keygen`
9. `cd .ssh/`, `ls`, `cat id_rsa.pub` and copy the content

https://github.com/Selesfia/ComputerNetwork/blob/main/08-10(18).png
 
10. Back to VM2, `cd .ssh`, `ls`, `vim authorized_keys` and paste the content. To exit and commit the change simply click escape button and input ":wq" 
11. Back to VM1, `ssh root@10.140.0.7`

https://github.com/Selesfia/ComputerNetwork/blob/main/08-10(15).png

**PS : Remember to delete the resources that you created if you don't use it anymore.**

08/10/2024
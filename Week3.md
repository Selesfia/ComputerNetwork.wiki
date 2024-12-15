# How to Add OpenAI Extension on Google Doc

1. Go to this [Google Docs Web](https://docs.google.com/document/u/0/) and open a blank document
2. Go to Extension -> Add-ons -> Get add-ons 

![](https://github.com/Selesfia/ComputerNetwork/blob/main/24-09(1).png)

3. Search ChatGPT on the search bar and install GPT for Google Sheets and Docs

![](https://github.com/Selesfia/ComputerNetwork/blob/main/24-09(2).png)

4. After installing set your API Keys. You can get your API Key [here](https://platform.openai.com/api-keys). Click "Create new secret key" and name your API Key
5. Back to Goole Docs website, go to Extension -> GPT for Sheets and Docs -> Set API Key -> and copy paste the API Key that you just created -> save

![](https://github.com/Selesfia/ComputerNetwork/blob/main/24-09(5).png)

PS： It's only available for OpenAI Platform Paid Account, not for free trial account. 

# Create New Project on Google Cloud
1. Click on "My project" and then click "new project"

![](https://github.com/Selesfia/ComputerNetwork/blob/main/24-09(8).png)

2. Give a name to your new project and set the location to "No Organization" for personal use after that just click "create"

![](https://github.com/Selesfia/ComputerNetwork/blob/main/24-09(9).png) 

3. After creating the new project, change your current workspace to the project that you just created

# Create new VM on Google Cloud
1. Navigate to Compute Engine -> VM instances. If this is your first time using Compute Engine, click Enable to activate the Compute Engine API

![](https://github.com/Selesfia/ComputerNetwork/blob/main/24-09(17).png)

2. Click Create Instance
3. Give your instance a name and choose the region and zone where you want to run your VM (in my case it's "myvm1", "asia-east1 (Taiwan)", "asia-east1-a")

![](https://github.com/Selesfia/ComputerNetwork/blob/main/24-09(7).png)

4. Choose the series of your machine

![](https://github.com/Selesfia/ComputerNetwork/blob/main/24-09(11).png)

5. choose your machine type and availability policies 

![](https://github.com/Selesfia/ComputerNetwork/blob/main/24-09(10).png)

6. Choose the operating system. Click Change to select from options like Debian, Ubuntu, or Windows

![](https://github.com/Selesfia/ComputerNetwork/blob/main/24-09(12).png)

7. Once all the configurations are done click create

PS: Check Allow HTTP traffic and Allow HTTPS traffic if you want to host a web server

# How to Connect Your Virtual Machine

### SSH
1. Navigate to VM Instance and click on "SSH". It will ask you to authorize

![](https://github.com/Selesfia/ComputerNetwork/blob/main/24-09(18).png)

Result:

![](https://github.com/Selesfia/ComputerNetwork/blob/main/24-09(14).png)

### Cloud Shell 
1. Search for "Cloud Shell Editor" on search bar and install it
2. Click "Open Terminal" and input the following command "gcloud compute ssh myvm1 --project=trim-mix-436602-e4 --zone=asia-east1-a". "myvm1" is your VM name, "trim-mix-436602-e4" is your project ID, and "asia-east1-a" is your zone where your VM is running
3. The first time you connect, Cloud Shell may prompt you to create passphrase each time you try to login
Result:

![](https://github.com/Selesfia/ComputerNetwork/blob/main/24-09(15).png)

### Cloud Cli
1. Install the Google Cloud CLI [here](https://cloud.google.com/sdk/docs/install#deb)
2. On the app that you just download input the same command "gcloud compute ssh myvm1 --project=trim-mix-436602-e4 --zone=asia-east1-a"

Result:

![](https://github.com/Selesfia/ComputerNetwork/blob/main/24-09(16).png)

**PS : Remember to delete the resources that you created if you don't use it anymore.**

24/09/2024
---

If you have a Windows PC, but it lacks the hardware necessary to run the programs/projects you want to use (ex: neural-style-pt), then this guide will help you use an AWS server like many artists in your position do.





---

[Computer Setup](https://github.com/ProGamerGov/neural-style-pt/wiki/AWS-Setup-Guide#computer-setup)
* What you need to do on your PC.

[AWS Account Creation](https://github.com/ProGamerGov/neural-style-pt/wiki/AWS-Setup-Guide#aws-account-creation)
* Create an AWS account.

[Ubuntu AMI Selection](https://github.com/ProGamerGov/neural-style-pt/wiki/AWS-Setup-Guide#ami-selection)
* Select an AMI in your desired region.

[Saving Your Newly created AMI](https://github.com/ProGamerGov/neural-style-pt/wiki/AWS-Setup-Guide#saving-your-ami-for-later)
* Every time you boot it up after it's saved, it will be exactly as it was when you saved it. So don't worry about breaking thing once it's saved, because your mistakes aren't going to be saved. 

[Loading A Saved AMI](https://github.com/ProGamerGov/neural-style-pt/wiki/AWS-Setup-Guide#loading-a-saved-ami)


[Terminating/Stopping Your AMI From Running](https://github.com/ProGamerGov/neural-style-pt/wiki/AWS-Setup-Guide#stop-ami-from-running)
* Always stop/terminate an AMI/server that's running, when you aren't using it! It costs money to keep it running!


[Miscellaneous](https://github.com/ProGamerGov/neural-style-pt/wiki/AWS-Setup-Guide#miscellaneous)

---

[Driver Stuff](https://github.com/ProGamerGov/neural-style-pt/wiki/AWS-Setup-Guide#driver-issues-updatingfixinginstallation)

---

---

# Computer Setup

First download and install WinSCP: https://winscp.net/eng/download.php




### PuTTY Setup

Open up this link to download PuTTY: https://www.chiark.greenend.org.uk/~sgtatham/putty/latest.html

Then scroll down to "putty.exe (the SSH and Telnet client itself)", and download either the 32bit or 64bit versions of PuTTY.exe (depending on your OS):

![PuTTY](https://user-images.githubusercontent.com/10626398/66276536-69691480-e851-11e9-9225-6ed262f94906.png)



Navigate to:

```
C:\Program Files
```

And create a folder called PuTTY:

```
C:\Program Files\PuTTY`
```

Place putty.exe in this folder:

```
C:\Program Files\PuTTY\PuTTY.exe
```

It is possible to setup a Ubuntu AMI with a desktop GUI on AWS, and then you use some software that lets you use it like a normal home desktop PC remotely, but that is outside of the scope of this guide. A desktop GUI would also take away precious GPU resources from the projects you want to run. So, this is why we use WinSCP with the PuTTY terminal. 

# AWS Account Creation


If you do not have an AWS already, go to https://aws.amazon.com/, and click on "My Account" on the top right, and then select "AWS Management Console". Then create an account and sign in. 


**REMEMBER TO MAKE SURE THAT YOU HAVE NOT LEFT YOUR AMI RUNNING WHEN NOT USING IT, BECAUSE YOU ARE PAYING BY THE MINUTE/HOUR!**


### AMI Selection

Use this site to find the desired Ubuntu version in the region (zone) you want: https://cloud-images.ubuntu.com/locator/ec2/

Pick your region based on wherever you think is cheapest and not whatever is closest to you. Make sure the region you pick has "p2.xlarge" spot instance available! 

* p2.xlarge spot request instances have a single Tesla K80 GPU with 12GB of memory. They normally cost around $0.20-$0.30 per hour, depending on the region you pick.

* p2.8xlarge spot request instances have 8 Tesla K80 GPUs with 12GB of memory each. They normally cost around $2-$5 per hour, depending on the region you pick.

If you make your AMI in one region and later find out it's cheaper in another region, you can just copy your completed AMI to that cheaper region.

Then click on the "AMI-ID" of the AMI you want and it will take you to AWS' site. You are looking for an AMI that has: `hvm:ebs-ssd` under "Instance Type", and `amd64` under "Arch".

I chose a Ubuntu 16.04 AMI for this guide (for compatibility reasons), but setup is the same for other Ubuntu versions.


When you click on the links under AMI-ID, you'll be taken to this page (if you are already signed into AWS):

![1_step](https://user-images.githubusercontent.com/10626398/66276588-f0b68800-e851-11e9-80bf-36384d21c539.png)

Click on "all Instance types" from the top left and select "GPU instances": 

![2_step](https://user-images.githubusercontent.com/10626398/66276621-31ae9c80-e852-11e9-9b8a-7b546e303042.png)

You'll now be shown this screen:

![3_step](https://user-images.githubusercontent.com/10626398/66276623-33786000-e852-11e9-9de9-f343329d5c78.png)

Scroll down and select "p2.xlarge" and then click "Next: Configure Instance Details":

![4_step](https://user-images.githubusercontent.com/10626398/66276628-3ffcb880-e852-11e9-911b-8690f0071e41.png)

You'll now see this page:

![5_step](https://user-images.githubusercontent.com/10626398/66276630-425f1280-e852-11e9-835c-c9a3bf0d0f5c.png)

Click on the "Request Spot instances" checkbox, and put some like $1 for the "Maximum price", then click "Next: Add Storage":

![6_step](https://user-images.githubusercontent.com/10626398/66276632-4428d600-e852-11e9-9b6a-87e06dc5aa7c.png)

You'll now see this page:

![7_step](https://user-images.githubusercontent.com/10626398/66276634-4ab74d80-e852-11e9-8041-a47b0b7f02ea.png)

Change 8GB to something higher, like 32GB or 64GB, then click "Next: Add Tags":

![8_step](https://user-images.githubusercontent.com/10626398/66276635-4ee36b00-e852-11e9-8c44-86face0d0270.png)

Ignore this page. Click "Next: Configure Security Group":

![9_step](https://user-images.githubusercontent.com/10626398/66276637-50149800-e852-11e9-8eab-14994b2f3884.png)

You'll now see this page: 

![10_step](https://user-images.githubusercontent.com/10626398/66276640-5571e280-e852-11e9-8299-343760e437ce.png)

Under "Source" change "custom" to "My IP", then hit "Review and Launch": 

![11_step](https://user-images.githubusercontent.com/10626398/66276641-56a30f80-e852-11e9-80f6-65178f27deef.png)

Make sure everything looks good, and the click "Launch": 

![12_step](https://user-images.githubusercontent.com/10626398/66276642-57d43c80-e852-11e9-834d-64ba2617679f.png)

If you don't have an existing Key Pair, now is the time to create a new one:
![13_step](https://user-images.githubusercontent.com/10626398/66276643-59056980-e852-11e9-88ef-0a83e357a226.png)

Give your new key pair a name, and then download it: 

![14_step](https://user-images.githubusercontent.com/10626398/66276644-5a369680-e852-11e9-873e-58143bfa379a.png)

Open up WinSCP: 

![15_step](https://user-images.githubusercontent.com/10626398/66276646-5b67c380-e852-11e9-8f7b-f8b4eec1e1c0.png)

Add "ubuntu" to the "User name" section, and then select advanced:

![16_step](https://user-images.githubusercontent.com/10626398/66276649-5dca1d80-e852-11e9-947b-ff3933a2925c.png)

You'll now see WinSCP's advanced settings window:

![17_step](https://user-images.githubusercontent.com/10626398/66276651-5efb4a80-e852-11e9-9e5a-47eee28deb1c.png)

Navigate to "authentication" by clicking the option on the left side of the window. Then click the 3 dots under the private key input section:

![18_step](https://user-images.githubusercontent.com/10626398/66276652-628ed180-e852-11e9-829e-18443f309aab.png)

Now navigate to and select your private key that you previously downloaded from AWS:

![19_step](https://user-images.githubusercontent.com/10626398/66276653-64589500-e852-11e9-9b9c-5f62bb4f24b5.png)

Select "Yes" for converting your private key to PuTTY's format: 

![20_step](https://user-images.githubusercontent.com/10626398/66276654-64589500-e852-11e9-85d3-1f15ff306dc9.png)

Save the newly converted private key: 

![21_step](https://user-images.githubusercontent.com/10626398/66276689-9964e780-e852-11e9-849a-26432a44e501.png)

Click "Okay":

![22_step](https://user-images.githubusercontent.com/10626398/66276690-9964e780-e852-11e9-868b-3153158b8c0b.png)

Click "Okay":

![23_step](https://user-images.githubusercontent.com/10626398/66276691-9964e780-e852-11e9-9afd-a4048590412b.png)

Now select "Save" and you'll see this screen: 

![24_step](https://user-images.githubusercontent.com/10626398/66276692-9964e780-e852-11e9-9099-30e2d6ef62b7.png)

Give your new session a name: 

![25_step](https://user-images.githubusercontent.com/10626398/66276693-99fd7e00-e852-11e9-8e60-89a52334f844.png)

Now go back to AWS and make sure that you have selected the key pair that you made, then click "Request Spot Instances":

![26_step](https://user-images.githubusercontent.com/10626398/66276694-99fd7e00-e852-11e9-8631-d1f57f3e97a1.png)

You'll now see this screen. Click "View Spot Requests" on the right:

![27_step](https://user-images.githubusercontent.com/10626398/66276695-99fd7e00-e852-11e9-8218-8d8241a61d1e.png)

You'll now see this screen:

![28_step](https://user-images.githubusercontent.com/10626398/66276696-99fd7e00-e852-11e9-8a1a-3a65c09e0021.png)

Click on "Instances" on the right hand side: 

![29_step](https://user-images.githubusercontent.com/10626398/66276697-99fd7e00-e852-11e9-8dfd-af75bc2e5ab8.png)

You'll now see this screen. Click on your instance: 

![30_step](https://user-images.githubusercontent.com/10626398/66276698-99fd7e00-e852-11e9-9d3b-c3aa01697dab.png)

Scroll down and look at the information in the bottom bar:

![31_step](https://user-images.githubusercontent.com/10626398/66276699-99fd7e00-e852-11e9-81d4-651dde4a77b4.png)

Copy the public IPv4 address: 

![32_step](https://user-images.githubusercontent.com/10626398/66276700-9a961480-e852-11e9-9c7c-f4d5b44be164.png)

And put that IPv4 address in your WinSCP session's Hostname: 

![33_step](https://user-images.githubusercontent.com/10626398/66276701-9a961480-e852-11e9-80ab-d69b610c758d.png)

Now you'll see this screen. Click "Login":

![34_step](https://user-images.githubusercontent.com/10626398/66276702-9a961480-e852-11e9-89b8-da8aeeb5fdf1.png)

Once your AMI is fully booted, WinSCP will give you this message. Click "Yes": 

![35_step](https://user-images.githubusercontent.com/10626398/66276703-9a961480-e852-11e9-869d-83d6a6779e21.png)

You'll now see this screen. You can easily move files back and fourth between your computer and the AMI/server by simply dragging them from the left/right window in WinSCP to the other window in WinSCP. WinSCP does not automatically check for new files and other changes, so you'll have to use the green arrows at the top to refresh it when creating new files like images:

![36_step](https://user-images.githubusercontent.com/10626398/66276674-979b2400-e852-11e9-822f-4519c248e505.png)

Now click the two tiny PC screens with a lightning bolt in between them on the top left of WinSCP:

![35-putty](https://user-images.githubusercontent.com/10626398/66276704-9a961480-e852-11e9-880b-27cad20d822d.png)

PuTTY should automatically boot up and login to your AMI. If there's a key warning message, click "Yes":

![37_step](https://user-images.githubusercontent.com/10626398/66276675-9833ba80-e852-11e9-9941-c3c2580ecf65.png)

Sometimes AMIs can have issues when you first boot them, so I like to test for that with a simple and useless `sudo apt-get install time` command: 

![38_step](https://user-images.githubusercontent.com/10626398/66276676-9833ba80-e852-11e9-91a9-69822368529a.png)

This is the main issue I was checking for: 

```
ubuntu@ip-Address:~$ sudo apt-get install time
E: Could not get lock /var/lib/dpkg/lock - open (11: Resource temporarily unavailable)
E: Unable to lock the administration directory (/var/lib/dpkg/), is another process using it?
```
Even if that command doesn't have any issues, it's still a good idea to reboot just encase. You should do this every time you boot up your AMI:

![39_step](https://user-images.githubusercontent.com/10626398/66276677-9833ba80-e852-11e9-8974-f5a9f6c080de.png)

After you run the reboot command, PuTTY will stop working and give an error, letting you know it lost connection. Close the PuTTY window: 
 
![40_step](https://user-images.githubusercontent.com/10626398/66276678-9833ba80-e852-11e9-8262-51168b03b4ce.png)

WinSCP will keep looking for the server until it's rebooted. If it stops, you can make it start again:

![41_step](https://user-images.githubusercontent.com/10626398/66276679-98cc5100-e852-11e9-9c27-b26ec913bd36.png)


Now you can install whatever you want on your sever/AMI for later. If you wish to install neural-style-pt, check out the installation guide here: https://github.com/ProGamerGov/neural-style-pt/blob/master/INSTALL.md

I recommend the Github and pip or just simply the pip guide for installing neural-style-pt.


If you run into issues installing things, other people have probably run into those errors as well. So, use a search engine and see if anyone has posted how they fixed the issue. 

### Saving your AMI for later:

Once you have installed everything that you want on your AMI, you now need to save it. Every time you load up the AMI, it will be exactly like it was when you saved it. Nothing is saved unless you create a new AMI from the current AMI.

On the AWS console page, right click on your instance and navigate to "Create Image":
 
![42_step](https://user-images.githubusercontent.com/10626398/66276680-98cc5100-e852-11e9-88ff-95cc71f7cca4.png)

You'll now see this page. Make sure there's enough storage space:

![43_step](https://user-images.githubusercontent.com/10626398/66276681-98cc5100-e852-11e9-9338-f4e43c9d2988.png)

Give the Image a name and description, so that you will know what it contains in the future. Then click "Create Image" in the bottom right: 

![44_step](https://user-images.githubusercontent.com/10626398/66276682-98cc5100-e852-11e9-822c-a61770849d2f.png)

You'll now see this page. Click "Close": 

![45_step](https://user-images.githubusercontent.com/10626398/66276683-98cc5100-e852-11e9-9757-5603cd53bbaa.png)

Your AMI is now saved!

### Loading a saved AMI

Click on "AMIs" on the left panel:

![46_step](https://user-images.githubusercontent.com/10626398/66276684-98cc5100-e852-11e9-9af2-695cbe9ad40a.png)

Right click on the AMI that you want to launch and select "Spot Requests": 

![47_step](https://user-images.githubusercontent.com/10626398/66276685-98cc5100-e852-11e9-9936-5663fadfba59.png)

Now, when you start up your saved instance, it's pretty much just like before, only you don't have to make a new key pair:

![48_step](https://user-images.githubusercontent.com/10626398/66276686-9964e780-e852-11e9-9465-e80c5139eed6.png)

You do however have to replace the Hostname in your WinSCP session with the new IPv4 address from your newly launched spot request. 


### Stop AMI from running

If your AMI has previously been saved, terminating it will not delete it. You will only loose whatever you have done since saving/booting up your AMI. 
 
On the Instances page, right click on your currently running AMI and select "Terminate":
![49_step](https://user-images.githubusercontent.com/10626398/66276687-9964e780-e852-11e9-946d-8d4d69c8f4e4.png)

You'll now see this page. Select "Yes, Terminate":
![50_step](https://user-images.githubusercontent.com/10626398/66276688-9964e780-e852-11e9-870b-73cce785171f.png)



---

# Miscellaneous

If you ever end up on this AWS Console page: 

![51_step](https://user-images.githubusercontent.com/10626398/66277358-6d4d6480-e85a-11e9-8a77-4bcfdf1e4b0b.png)

Simply click on "EC2". 


---

# Driver Issues Updating/Fixing/Installation: 


I found the CUDA driver installation guide from here to be useful for installing/updating drivers for PyTorch: https://askubuntu.com/questions/1077061/how-do-i-install-nvidia-and-cuda-drivers-into-ubuntu/1077063#1077063

There may be better or more applicable guides elsewhere for drivers, but you'll have to search for them.


---
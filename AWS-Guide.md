
# Computer Setup

First download WinSCP: https://winscp.net/eng/download.php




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


# AWS Account Creation


If you do not have an AWS already, go to https://aws.amazon.com/, and click on "My Account" on the top right, and then select "AWS Management Console". Then create an account and sign in. 



### AMI Selection

Use this site to find the desired Ubuntu version in the region (zone) you want: https://cloud-images.ubuntu.com/locator/ec2/

Then click on the "AMI-ID" of the AMI you want and it will take you to AWS' site. You are looking for an AMI that has: `hvm:ebs-ssd` under "Instance Type", and `amd64` under "Arch".






![1_step](https://user-images.githubusercontent.com/10626398/66276577-d54b7d00-e851-11e9-8474-a2ce76116d50.png)




---


```
ubuntu@ip-Address:~$ sudo apt-get install time
E: Could not get lock /var/lib/dpkg/lock - open (11: Resource temporarily unavailable)
E: Unable to lock the administration directory (/var/lib/dpkg/), is another process using it?
```

Then 

```
sudo reboot
```
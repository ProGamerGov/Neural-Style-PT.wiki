Download WinSCP: https://winscp.net/eng/download.php

Go to https://aws.amazon.com/, and click on "My Account" on the top right, and then select "AWS Management Console". Create an account and sign in. 



Use this site to find the desired Ubuntu version in the region (zone) you want: https://cloud-images.ubuntu.com/locator/ec2/
Then click on the "AMI-ID" of the AMI you want and it will take you to AWS' site. You are looking for an AMI that has: `hvm:ebs-ssd` under "Instance Type".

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
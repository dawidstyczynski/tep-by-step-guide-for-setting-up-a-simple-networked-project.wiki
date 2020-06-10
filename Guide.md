Welcome to the step-by-step-guide-for-setting-up-a-simple-networked-project!
First of all you need to install virtual box. Then you need to download ubuntu live server iso. 
Now what you need to do is to create two VM"s, change the network settings to networkbridge and install the iso on both.

# As First we focus on setting up openssh
![](https://github.com/dawidstyczynski/tep-by-step-guide-for-setting-up-a-simple-networked-project/blob/master/Images1/0.JPG)

**Host**: install openssh-server

![](https://github.com/dawidstyczynski/tep-by-step-guide-for-setting-up-a-simple-networked-project/blob/master/Images1/1host%20get%20ssh.JPG)

**Host**: open ssh config

![](https://github.com/dawidstyczynski/tep-by-step-guide-for-setting-up-a-simple-networked-project/blob/master/Images1/2host%20open%20ssh%20config.JPG)

**Host**: look for "Port", remove the # before and change the port

![](https://github.com/dawidstyczynski/tep-by-step-guide-for-setting-up-a-simple-networked-project/blob/master/Images1/3host%20edit%20port.JPG)

**Host**: open the port in the firewall

![](https://github.com/dawidstyczynski/tep-by-step-guide-for-setting-up-a-simple-networked-project/blob/master/Images1/5host%20open%20port.JPG)

**Host**: reboot ssh

![](https://github.com/dawidstyczynski/tep-by-step-guide-for-setting-up-a-simple-networked-project/blob/master/Images1/4host%20reboot%20ssh.JPG)

**Host**: create a new user as shown

![](https://github.com/dawidstyczynski/tep-by-step-guide-for-setting-up-a-simple-networked-project/blob/master/Images1/6host%20setting%20up%20user.JPG)

**Host**: create .ssh direcory for the new user

![](https://github.com/dawidstyczynski/tep-by-step-guide-for-setting-up-a-simple-networked-project/blob/master/Images1/7host%20creating%20ssh%20file.JPG)

**Host**: coppy the root .ssh directory in the new users .ssh directory

![](https://github.com/dawidstyczynski/tep-by-step-guide-for-setting-up-a-simple-networked-project/blob/master/Images1/8host%20coppying%20ssh%20from%20root.JPG)

**Host**: give the ownership of the .ssh directory to the new user

![](https://github.com/dawidstyczynski/tep-by-step-guide-for-setting-up-a-simple-networked-project/blob/master/Images1/9host%20change%20rights.JPG)

**Client**: create an public ssh key

![](https://github.com/dawidstyczynski/tep-by-step-guide-for-setting-up-a-simple-networked-project/blob/master/Images1/10.1client%20generating%20key.JPG)

**Client**: send the public ssh key to the host

![](https://github.com/dawidstyczynski/tep-by-step-guide-for-setting-up-a-simple-networked-project/blob/master/Images1/10.2client%20send%20auth%20key.JPG)

**Client**: check if the key was sent with success

![](https://github.com/dawidstyczynski/tep-by-step-guide-for-setting-up-a-simple-networked-project/blob/master/Images1/10.3client%20checking.JPG)

**Host**: open ssh config

![](https://github.com/dawidstyczynski/tep-by-step-guide-for-setting-up-a-simple-networked-project/blob/master/Images1/2host%20open%20ssh%20config.JPG)

**Host**: Disable password authentification, root login, and challange response authentification

![](https://github.com/dawidstyczynski/tep-by-step-guide-for-setting-up-a-simple-networked-project/blob/master/Images1/13host%20passwordauthJPG.JPG)

![](https://github.com/dawidstyczynski/tep-by-step-guide-for-setting-up-a-simple-networked-project/blob/master/Images1/12host%20permit%20root%20login.JPG)

![](https://github.com/dawidstyczynski/tep-by-step-guide-for-setting-up-a-simple-networked-project/blob/master/Images1/11host%20challangeresponse.JPG)

**Host**: reboot ssh

![](https://github.com/dawidstyczynski/tep-by-step-guide-for-setting-up-a-simple-networked-project/blob/master/Images1/4host%20reboot%20ssh.JPG)

**Client**: Connect

![](https://github.com/dawidstyczynski/tep-by-step-guide-for-setting-up-a-simple-networked-project/blob/master/Images1/14%20client%20connectede.JPG)

# Now we will set up inspIRCd

**Host**: open ports


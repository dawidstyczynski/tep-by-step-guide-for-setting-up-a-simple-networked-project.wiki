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

**Host**: open visudo file

![](https://github.com/dawidstyczynski/tep-by-step-guide-for-setting-up-a-simple-networked-project/blob/master/Images1/open%20visudo.JPG)

**Host**: give the user username permissions to restart, start, stop, and check the status of inspIRCd(not installed yet)

![](https://github.com/dawidstyczynski/tep-by-step-guide-for-setting-up-a-simple-networked-project/blob/master/Images1/host%20-allow%20username%20service%20commands.JPG)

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

**Host**: make ssh start automatically upon reboot

![](https://github.com/dawidstyczynski/tep-by-step-guide-for-setting-up-a-simple-networked-project/blob/master/Images1/15%20start%20on%20reboot.JPG)

**Client**: Connect

![](https://github.com/dawidstyczynski/tep-by-step-guide-for-setting-up-a-simple-networked-project/blob/master/Images1/14%20client%20connectede.JPG)


# Now we will set up inspIRCd

**Host**: open ports

![](https://github.com/dawidstyczynski/tep-by-step-guide-for-setting-up-a-simple-networked-project/blob/master/Images2/1%20host%20ports%20enabling.JPG)

**Host**: install inspIRCd

![](https://github.com/dawidstyczynski/tep-by-step-guide-for-setting-up-a-simple-networked-project/blob/master/Images2/2%20host%20download%20inspircd.JPG)

**Host**: Open inspIRCd config file

![](https://github.com/dawidstyczynski/tep-by-step-guide-for-setting-up-a-simple-networked-project/blob/master/Images2/2.5%20open%20config%20files.JPG)

**Host**: edit the server, admin and oper sections in the file

![](https://github.com/dawidstyczynski/tep-by-step-guide-for-setting-up-a-simple-networked-project/blob/master/Images2/3%20host%20irc%20config.JPG)

![](https://github.com/dawidstyczynski/tep-by-step-guide-for-setting-up-a-simple-networked-project/blob/master/Images2/4%20host%20irc%20config.JPG)

**Host**: restart inspircd

![](https://github.com/dawidstyczynski/tep-by-step-guide-for-setting-up-a-simple-networked-project/blob/master/Images2/5.%20host%20restart%20irc.JPG) 

**Host**: set autostart on reboot

![](https://github.com/dawidstyczynski/tep-by-step-guide-for-setting-up-a-simple-networked-project/blob/master/Images2/autostart%20on%20reboot.JPG)


**Host**: check if inspircd is running

![](https://github.com/dawidstyczynski/tep-by-step-guide-for-setting-up-a-simple-networked-project/blob/master/Images2/6%20host%20check%20if%20running.JPG)

**Client**: install weechat

![](https://github.com/dawidstyczynski/tep-by-step-guide-for-setting-up-a-simple-networked-project/blob/master/Images2/7%20client%20install%20wechat.JPG)

**Client**: open weechat

![](https://github.com/dawidstyczynski/tep-by-step-guide-for-setting-up-a-simple-networked-project/blob/master/Images2/8%20client%20open%20weechat.JPG)

**Client**: client add server /server add [name] [ip address]

![](https://github.com/dawidstyczynski/tep-by-step-guide-for-setting-up-a-simple-networked-project/blob/master/Images2/9%20client%20add%20server.JPG)


**Client**: Server added successfully

![](https://github.com/dawidstyczynski/tep-by-step-guide-for-setting-up-a-simple-networked-project/blob/master/Images2/10%20client%20server%20added.JPG)

**Client**: connect to server /connect [name]

![](https://github.com/dawidstyczynski/tep-by-step-guide-for-setting-up-a-simple-networked-project/blob/master/Images2/11%20client%20connect%20to%20server.JPG)


**Client**: connected successfuly

![](https://github.com/dawidstyczynski/tep-by-step-guide-for-setting-up-a-simple-networked-project/blob/master/Images2/12%20client%20connected.JPG)


**Client**: log in as operator

![](https://github.com/dawidstyczynski/tep-by-step-guide-for-setting-up-a-simple-networked-project/blob/master/Images2/13%20client%20log%20in%20as%20operator.JPG)

**Client**: logged in as operator

![](https://github.com/dawidstyczynski/tep-by-step-guide-for-setting-up-a-simple-networked-project/blob/master/Images2/14%20client%20logged%20in%20as%20opperatorJPG.JPG)

# The last thing is to configure the firewall

**Host**: allow connection from IP at port 15901 (ssh)

![](https://github.com/dawidstyczynski/tep-by-step-guide-for-setting-up-a-simple-networked-project/blob/master/Images4/allow%20from%20client%20at%20port%2015901%20ssh.JPG)

**Host**: allow connection from IP at port 22 (inspircd)

![](https://github.com/dawidstyczynski/tep-by-step-guide-for-setting-up-a-simple-networked-project/blob/master/Images4/allow%20from%20client%20at%20port%2022%20irc.JPG)

**Host**: allow connection from IP at port 6667(inspircd)

![](https://github.com/dawidstyczynski/tep-by-step-guide-for-setting-up-a-simple-networked-project/blob/master/Images4/allow%20from%20client%20at%20port%206667%20irc.JPG)

**Host**: denny connection from any IP at port 22 with udp becouse we only need tcp for inspircd

![](https://github.com/dawidstyczynski/tep-by-step-guide-for-setting-up-a-simple-networked-project/blob/master/Images4/denny%20from%20any%20at%20port%2022%20udp.JPG)

**Host**: denny connection from any IP at port 6667 with udp becouse we only need tcp for inspircd

![](https://github.com/dawidstyczynski/tep-by-step-guide-for-setting-up-a-simple-networked-project/blob/master/Images4/denny%20from%20any%20at%20port%206667%20udp.JPG)


**Host**: enable firewall

![](https://github.com/dawidstyczynski/tep-by-step-guide-for-setting-up-a-simple-networked-project/blob/master/Images4/enable%20firewall.JPG)

**Host**: check status of firewall

![](https://github.com/dawidstyczynski/tep-by-step-guide-for-setting-up-a-simple-networked-project/blob/master/Images4/check%20status.JPG)
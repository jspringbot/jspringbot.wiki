### Setup VM 1

VM 1 will host Jenkins Master CI Server while VM 2 will be our Jenkins Slave Server

1. Update OS  
> `sudo apt-get update`

2. Add jenkins user  
> `sudo adduser jenkins`

3. Add jenkins user in visudo  
> `sudo visudo`  
Add line below:  
> `root    ALL=(ALL)   ALL`  
> `jenkins ALL=(ALL)   ALL`  

3. Create and set jenkins home directory  
> `sudo mkdir /var/lib/jenkins` 
>   
> `sudo chown jenkins:jenkins /var/lib/jenkins/`  
>  
> `sudo usermod -m -d /var/lib/jenkins jenkins`  

4. Installation of the application in the succeeding steps requires using `jenkins` user. Switch to user `jenkins`.  
> `su - jenkins`  

5. Install java  
Required to run Jenkins  
> `sudo apt-get install openjdk-7-jdk`  
>
> `java --version`  
> java version "1.7.0_101"  
> OpenJDK Runtime Environment (IcedTea 2.6.6) (7u101-2.6.6-0ubuntu0.14.04.1)  
> OpenJDK 64-Bit Server VM (build 24.95-b01, mixed mode)  
>
> `vi /etc/default/jenkins`
>
> Add `JAVA_ARGS="-Xmx512m -Djava.net.preferIPv4Stack=true -Djava.awt.headless=true"`

6. Install Git  
> `sudo apt-get install git`  
>  
> `git --version`  
> git version 1.9.1  

7. Install Firefox (latest)  
> `sudo apt-get remove firefox`  
>  
> `sudo apt-get purge firefox`  
>  
> `wget -O firefox-mozilla-build_46.0.1-0ubuntu1_amd64.deb https://sourceforge.net/projects/ubuntuzilla/files/mozilla/apt/pool/main/f/firefox-mozilla-build/firefox-mozilla-build_46.0.1-0ubuntu1_amd64.deb/download`  
>  
> `sudo dpkg -i firefox-mozilla-build_46.0.1-0ubuntu1_amd64.deb`  
> 
> `firefox -version`  
> Mozilla Firefox 46.0.1  
>  
> Switch of automatic updates to prevent firefox from updating to latest version 47 since there are still issue with this version when used against Selenium 2.53.  
>  
> `sudo vi /etc/apt/apt.conf.d/10periodic`  
> Set value to "0"  
> `APT::Periodic::Update-Package-Lists "0";`
> 
> Install adobe flash player  
> `apt-get install pepperflashplugin-nonfree flashplugin-installer`

8. Install Chrome (latest)  
Follow installation instructions here: http://www.howopensource.com/2011/10/install-google-chrome-in-ubuntu-11-10-11-04-10-10-10-04/  
> `wget -q -O - https://dl-ssl.google.com/linux/linux_signing_key.pub | sudo apt-key add -`  
>  
> `sudo sh -c 'echo "deb http://dl.google.com/linux/chrome/deb/ stable main" >> /etc/apt/sources.list.d/google-chrome.list'`
>    
> `sudo apt-get update`  
>  
> `sudo apt-get install google-chrome-stable`  
>   
> `google-chrome -version`  
> Google Chrome 51.0.2704.103  

9. Install TigerVNC Server  
Follow installation instructions here: https://www.digitalocean.com/community/tutorials/how-to-install-and-configure-vnc-on-ubuntu-14-04  
> `sudo apt-get install xfce4 xfce4-goodies tightvncserver`
>  
> `vncserver`  
> You will require a password to access your desktops.  
> Password:   
> Verify:     
> Would you like to enter a view-only password (y/n)? y  
> Password: Hint: 12  
> Verify:     
> xauth:  file /var/lib/jenkins/.Xauthority does not exist  
>
> `vncserver -version`  
> Xvnc version TightVNC-1.3.9  

Note: Click `Use Default Config` when connecting to machine using vncviewer for the first time since there is no preference file on the system yet and the panel won't be able to do anything.  
Reference: ftp://ftp.physik.hu-berlin.de/mounts/ftp/useful/vnc/vnc-latest_doc/vnc_docs/macvnc.html.bck#Qone

Note: Firewall needs to not only allow SSH but also Vnc. Open ports 5910-5999 for vnc.
> Default XVnc Setup in Jenkins Configuration  
> Minimum display number : 10  
> Maximum display number : 99  

### Configure keys and credential  

The steps below needs to be done on VM 1 (Jenkins Master)  

1. Create `.m2` folder in jenkins home.

2. Generate SSH keys in jenkins user (/var/lib/jenkins/.ssh) 
> `ssh-keygen -t rsa -C "<put email>"`  
This will be used later on to grant git authorization and configure Master to be able to launch Slave agent on Unix via SSH.

3. Setup git authorization using ssh-key generated  
> Go to github and add jenkins public key to the `SSH and GPG keys` of projects that you want Jenkins to check out.  
> `https://github.com/settings/keys`  
> Go to `New SSH Key`  
> Copy `/var/lib/jenkins/.ssh/id_rsa.pub` content to `Key`  
>  
> When creating a new job, specify credential for connecting to GIT Repo URL of the project.  
> Click `Add Credentials`  
>  
> Domain: `Global credentials (unrestricted)  
> Kind: `SSH Username with private key`  
> Username: `jenkins`  
> Private Key: Select `Enter directly`  
> Copy `/var/lib/jenkins/.ssh/id_rsa` in `Key`  
> Passphrase: leave blank  
> ID: put ID
> Description: put description
>  
> Once the credential is added, simply reuse it for the other jobs to be created.    
  
### Install Jenkins on VM 1  

1. Follow installation instructions here: https://wiki.jenkins-ci.org/display/JENKINS/Installing+Jenkins+on+Ubuntu  
> `wget -q -O - https://jenkins-ci.org/debian/jenkins-ci.org.key | sudo apt-key add -`  
>  
> `sudo sh -c 'echo deb http://pkg.jenkins-ci.org/debian-stable binary/ > /etc/apt/sources.list.d/jenkins.list'`  
>  
> `sudo apt-get update`  
>  
> `sudo apt-get install jenkins`  

2. Start/Stop Jenkins  
> `sudo /etc/init.d/jenkins start/stop`  

3. Go to Jenkins URL. IP is based on what is configured in the VagrantFile


### Others
1. Install fonts supported by the w88 website
> Thai
>
> `sudo apt-get install fonts-thai-tlwg`
> 
> Korean
>
> `sudo apt-get install fonts-nanum`
>
> Cambodia
>
> `sudo apt-get install fonts-khmeros`

2. Install NTP for time synchronization
> ntpdate time.fu-berlin.de; apt-get install -y ntp
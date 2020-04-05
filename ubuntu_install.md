# Table of content for linux commands
 * [back to ToC](./table_of_content.md)
 * [install and remove](#install-and-remove)
 * [AOC Second Screen](#second_screen)
 * [python](#python)
 * [sublime](#sublime)
 * [grive](#grive)
 * [docker](#docker)
 * [git](#git)
 * [nodejs](#nodejs)
 * [meteor](#meteor)
 * [semantic-ui](#semantic-ui)
 * [eslint](#eslint)
 * [hadoop](#hadoop)
 * [spark](#spark)
 * [sqlite3](#sqlite3)
 * [jekyll](#jekyll)
 * [pycharm](#pycharm)
 * [atom](#atom)
 * [jupyter](#jupyter)
 * [live reload](#live-reload)
 * [tftp server](#tftp-server)
 * [hamster stop watch](#hamster-stop-watch)
 * [haskell](#haskell)

## install and remove
```bash
sudo apt-get install package1 package1	#install multiple things at once
sudo apt-get remove packageName		#uninstall but keep config files
sudo apt-get purge packageName		#clean out config files as well

sudo apt-get update -s packageName 	#simulate dry run
sudo apt-get update -d packageName	#download files but not install

sudo add-apt-repository ppa:<repository>  #webupd8team/sublime-text-3
sudo add-apt-repository -r  ppa:<repository>  #webupd8team/sublime-text-3

```

### Basics 
```bash
sudo apt install curl net-tools
```

### VSCode
```bash
sudo apt update
sudo apt install software-properties-common apt-transport-https wget

#import key
wget -q https://packages.microsoft.com/keys/microsoft.asc -O- | sudo apt-key add -

#enable vscode repository
sudo add-apt-repository "deb [arch=amd64] https://packages.microsoft.com/repos/vscode stable main"

#install
sudo apt update
sudo apt install code
```
### Openconnect
sudo apt-get install openconnect
sudo apt-get install network-manager-openconnect
sudo apt-get install network-manager-openconnect-gnome

## useful changes

### Unity
 * click to minimize
`gsettings set org.compiz.unityshell:/org/compiz/profiles/unity/plugins/unityshell/ launcher-minimize-window true`
 * install unity tweak tool from ubuntu software
   * unity tool --> workspaces --> additional --> focus mode --> mouse
 * menu window not menu bar
 `system settings --> appearance --> behavior --> show menu for window in the windows title bar + menu always visible`

### gnome3

```bash
 sudo apt-get install gnome-tweak-tool
 sudo apt-get install dconf-editor
```

 * click to minimize `gsettings set org.gnome.shell.extensions.dash-to-dock click-action 'minimize' `

 * decrease swap file usage
 ```bash
 #default 60
 cat /proc/sys/vm/swapiness

 gedit admin:///etc/sysctl.conf
 #add in the end
 vm.swapiness = 10
 ```

 * firewall, night mode

 * focus follow mouse` gsettings set org.gnome.desktop.wm.preferences focus-mode 'mouse' `

 * write cache: increase speed by store data in cache before writing
 `search disk --> select HDD --> menu --> drive settings --> write cache --> enable`

 * power management `sudo apt install tlp tlp-rdw` `sudo tlp start`
 * disable guess session `sudo sh -c "echo 'allow-guest=false' >> /usr/share/lightdm/lightdm.conf.d/50-ubuntu.conf"`
 * disk space cleaner `sudo apt-get install bleachbit`
 * disable ipv6 `sudo vim /etc/sysctl.conf`
   * add
```bash
	net.ipv6.conf.all.disable_ipv6 = 1
	net.ipv6.conf.default.disable_ipv6 = 1
	net.ipv6.conf.lo.disable_ipv6 = 1
```
 * remina
```bash
sudo apt-add-repository ppa:remmina-ppa-team/remmina-next
sudo apt-get update
sudo apt-get install remmina remmina-plugin-rdp remmina-plugin-secret
```
 * idea
 * texmaker
 * aescrypt

# second_screen 
https://askubuntu.com/questions/829850/aoc-usb-monitor-support-with-linux/829870
Download latest driver from DisplayLink
```bash
sudo apt-get install dkms
sudo ./displaylink-driver.XXX.run
```
-- reboot
--> go to settings --> devices --> displays

## python
```bash
ls /usr/local/lib/python3.*/dist-packages

sudo apt-get install -y python3-pip
sudo apt-get install -y python-pip
sudo apt-get install -y python3-tk
sudo pip install --upgrade pip
sudo pip3 install --upgrade pip
sudo pip3 install pyperclip
sudo pip3 install craigslist
sudo pip3 install scapy-python3
sudo pip3 install elasticsearch
sudo pip3 install elasticsearch_dsl
sudo pip3 install requests
sudo pip3 install json
sudo pip3 install click
sudo pip3 install numpy
sudo pip3 install matplotlib
sudo pip3 install scipy
sudo pip3 install sklearn
sudo pip3 install pymining
sudo pip3 install PyWavelets
sudo pip3 install quandl	# import financial indicator
sudo pip3 install pandas
sudo pip3 install seaborn	# visualution/ works with pandas
sudo pip3 install fbprophet	# facebook machine learning
sudo pip3 install pygtk         # run matplotlib from remote machine
sudo pip3 install converage	# ceverage test from coverage.py

sudo pip install pandas_datareader
sudo pip3 install pandasticsearch	#pandas for elastic search

```

## sublime
```bash
wget -qO - https://download.sublimetext.com/sublimehq-pub.gpg | sudo apt-key add -

echo "deb https://download.sublimetext.com/ apt/stable/" | sudo tee /etc/apt/sources.list.d/sublime-text.list

sudo apt-get update
sudo apt-get install sublime-text
```

## grive
```bash
sudo add-apt-repository ppa:nilarimogard/webupd8
sudo apt-get update
sudo apt-get install grive

grive -a
```
## [docker](https://www.digitalocean.com/community/tutorials/how-to-install-and-use-docker-on-ubuntu-16-04)
```bash
#remvove docker for fresh install
sudo apt-get remove docker docker-engine docker.io

#add gpg key
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -

#docker repository in apt
sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable"
sudo apt-get udpate

#make sure update is from docker repo instead of default ubuntu repo
apt-cache policy docker-ce

#installation
sudo apt-get install -y docker-ce

#verify docker is running
sudo systemctl status docker
```
## git
```bash
sudo apt-get install git

#set time for password
git config --global credential.helper "cache --timeout=3600"

#enable git push
git config --global push.default matching
git config --global user.name "amaskey"
git config --global user.email "maskey.maskey@gmail.com"
```

## nodejs
```bash
sudo apt install nodejs
sudo apt install npm
```
## meteor
```bash
sudo apt install curl
curl https://install.meteor.com/ | sh
sudo npm install -g gulp
```
## semantic-ui
```bash
sudo npm install semantic-ui --save
```

## eslint
```bash
sudo npm install -g eslint
```


## [hadoop](https://www.digitalocean.com/community/tutorials/how-to-install-hadoop-in-stand-alone-mode-on-ubuntu-16-04)
```bash
sudo apt-get update

#OpenJDK is enough, no need Oracle version
sudo apt-get install default-jdk
java -version

#find best mirror website from apache website [Hadoop](http://www.apache.org/dyn/closer.cgi/hadoop/common/hadoop-2.8.1/hadoop-2.8.1.tar.gz)
wget http://www.trieuvan.com/apache/hadoop/common/hadoop-2.8.1/hadoop-2.8.1.tar.gz

#run sha256 checksum verification and compare to website
shasum -a 256 hadoop-2.8.1.tar.gz

#extract and uncompress
tar -xzvf hadoop-2.8.1.tar.gz

#move extracted files to appropriate place for locally installed software
sudo mv hadoop-2.8.1 /usr/local/hadoop

#find Java_Home
readlink -f /usr/bin/java | sed "s:bin/java::"

#set Hadoop's environmental variable JAVA_HOME
#open
sudo nano /usr/local/hadoop/etc/hadoop/hadoop-env.sh

#remove or comment out
export JAVA_HOME=${JAVA_HOME}

#add
export JAVA_HOME=/usr/lib/jvm/java-8-openjdk-amd64/jre/

#test if following command does not give error
/usr/local/hadoop/bin/hadoop

#test MapReduce - should show some "File System Counters and Map-Reduce Framework"
mkdir ~/input
cp /usr/local/hadoop/etc/hadoop/*.xml ~/input
/usr/local/hadoop/bin/hadoop jar /usr/local/hadoop/share/hadoop/mapreduce/hadoop-mapreduce-examples-2.7.3.jar grep ~/input ~/grep_example 'principal[.]*'
```

## spark
```bash
sudo apt-get install scala
sudo apt-get install git

#download tar.gz from https://spark.apache.org/downloads.html and untar

tar xvf spark...tgz
or
clone straight from github
git clone git://github.com/apache/spark.git -b branch-2.2
```

## sqlite3
```bash
sudo apt-get install sqlite3 libsqlite3-dev
```



## [jekyll](https://www.digitalocean.com/community/tutorials/how-to-set-up-a-jekyll-development-site-on-ubuntu-16-04)
```bash
sudo gem install jekyll bundler
jekyll new jekyll-site
cd jekyll-site
bundle exenjekyll serve
```
## [pyCharm](http://ubuntuhandbook.org/index.php/2016/07/latest-pycharm-ubuntu-16-04-ppa/)
```bash
sudo add-apt-repository ppa:viktor-krivak/pycharm
sudo apt-get update
```

## [atom](http://tipsonubuntu.com/2016/08/05/install-atom-text-editor-ubuntu-16-04/)
```bash
sudo add-apt-repository ppa:webupd8team/atom
sudo apt update; sudo apt install atom

## install package "autocomplete-python"
## install package "platformio-ide-terminal"
sudo apt remove --purge atom
```

## [jupyter](https://jupyter.org/)
```bash
sudo apt-get -y install ipython ipython-notebook
sudo -H pip install jupyter
jupyter notebook		#opens notebook in PWD
```

## live reload
```bash
sudo apt-get install ruby-dev
sudo gem install rdoc -V
sudo gem install guard -V
sudo gem install guard-livereload -V
create file named .Guardfile with following text

# //github.com/guard/guard-livereload
guard :livereload do
  watch(%r{.+.(css|js|html)$})
end
```

## [tftp server](https://help.ubuntu.com/community/TFTP)
```bash
sudo apt-get install tftpd-hpa
sudo service tftpd-hpa status
```

## hamster stop watch
```bash
#install stop watch
sudo apt install hamster-indicator

#show in top bar
gconftool-2 --set "/apps/hamster-indicator/show_label" --type bool "true"
```

## haskell
```bash
curl -sSL https://get.haskellstack.org/ | sh
```
jekyll
liquid
semantic-ui
YAML filess
include with parameters
YAML based links
prince XML for pdf
google site search

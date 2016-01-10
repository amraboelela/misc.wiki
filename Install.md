Parent page: [[Home]]
 
##Install

* Install aptitude, which will be used in installing other packages later.

        $ sudo apt-get update
        $ sudo apt-get upgrade
        $ sudo apt-get install aptitude

* Install the following packages:

        openssh-server 
        vim
        git-core git-doc git-gui git
        subversion
        mplayer gxine gnome-alsamixer
        lsb-core 

##Settings
* Set no need to put password when using sudo:

        $ sudo visudo

  * Add:
        amr ALL=NOPASSWD: ALL

* set vim as default editor:

        ~$ sudo vim .bashrc

     - For Mac:

        ~$ sudo vim .bash_profile

  * Add:

        `alias lh='ls -ltrh'`

        `export EDITOR="vim"`

  * Run:

        ~$ source .bashrc

* Mount mac drive:

        /$ sudo mkdir mac
        /$ sudo chmod 777 mac
        /$ sudo vim mount

  * Write:

        sudo mount -t hfsplus /dev/sda2 /mac

  * Run:

        $ sudo chmod 777 mount

* [Setup git](https://help.github.com/articles/set-up-git/)
* Clone misc project:

    `~$ git clone git@github.com:amraboelela/misc.git`

    `~$ git clone git@github.com:amraboelela/misc.wiki.git`

##Setup prayer


    $ crontab -e

* Add this line:

    0 0 * * * ~/misc/shell/prayer/prayer.sh

###Hamachi

        ~/install$ sudo dpkg -i logmein-hamachi_2.0.1.15-1_i386.deb
        ~/install$ hamachi login
        ~/install$ hamachi set-nick ayesha
        ~/install$ hamachi attach amraboelela@gmail.com
	
* Goto logmein.com then "join request" accept then attach it to the AmrNet network

        ~/install$ hamachi list


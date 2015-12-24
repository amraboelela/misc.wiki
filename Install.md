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

* Arabic font:

        sudo apt-get install ttf-arabeyes xfonts-intl-arabic ttf-kacst msttcorefonts

* Install hp driver:

        ~$ sudo aptitude install -y python-all-dev libcups2-dev libusb-dev libtool libcupsimage2-dev

    * Don't use sudo:

         /hd/install/ubuntu$ ./hplip-3.10.9.run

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

        `alias ll='ls -l'`

        `alias la='ls -a'`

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

###Hamachi

        ~/install$ sudo dpkg -i logmein-hamachi_2.0.1.15-1_i386.deb
        ~/install$ hamachi login
        ~/install$ hamachi set-nick ayesha
        ~/install$ hamachi attach amraboelela@gmail.com
	
* Goto logmein.com then "join request" accept then attach it to the AmrNet network

        ~/install$ hamachi list


Welcome to the RELAX-on-CYP8B1 wiki!

Certain packages can be installed from both the 'apt-utility' of Linux and their official website. The main page tells only how to install them from apt-utility. This project is about how to install them from their official website.

- [PRANK](http://wasabiapp.org/software/prank/prank_installation/)  v.140603

      mkdir ~/programs
      cd ~/programs
      wget http://wasabiapp.org/download/prank/previous_version/prank.linux64.140603.tgz
      tar prank.linux64.140603.tgz
      ./prank/bin/prank
      cp -R /home/$USER/programs/prank/bin/* ~/bin/
      prank 
- [MUSCLE](https://www.drive5.com/muscle/)  v3.8.31

      wget https://www.drive5.com/muscle/downloads3.8.31/muscle3.8.31_i86linux64.tar.gz
      tar xvzf muscle3.8.31_i86linux64.tar.gz
      sudo cp muscle3.8.31_i86linux64 /usr/bin/muscle
      muscle
- [MAFFT](https://mafft.cbrc.jp/alignment/software/)  v7.450
   
      wget https://mafft.cbrc.jp/alignment/software/mafft-7.450-linux.tgz
      tar -xvzf mafft-7.450-linux.tgz 
      sudo cp mafft /usr/bin/
      sudo chmod 777 /usr/bin/mafft
      mafft



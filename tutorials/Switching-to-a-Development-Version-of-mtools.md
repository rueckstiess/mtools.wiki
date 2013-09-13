This page provides the required steps to change your mtools intallation into "development" mode.



Instructions to switch to "development" mode (should only take 1 min)

1. get rid of your pip installation of mtools

        sudo pip uninstall mtools

2. clone the current mtools repo to your computer

        git clone https://github.com/rueckstiess/mtools.git


    This step will create a folder "mtools" under your current folder.
    

3. change into that mtools folder and check out the develop branch
        
        git checkout develop


4. Install scripts in "development" mode 

        sudo python setup.py develop


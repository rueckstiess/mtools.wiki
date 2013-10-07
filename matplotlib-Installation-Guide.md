[mplotqueries](./wiki/mplotqueries) depends on the Python plotting library [matplotlib](http://matplotlib.org).

## Ubuntu 
On Ubuntu, matplotlib can be installed via apt-get:

    sudo apt-get install python-matplotlib

## Mac OS X
On Mac OS X, it can be a little tricky to install. This guide shows how matplotlib can be installed for Lion and Mountain Lion, following [these instructions](http://practicalcomputing.org/node/69).

#### 1. Install Apple's Command Line Tools
Install the Apple Command Line Tools, for example from [here](https://developer.apple.com/downloads/index.action). A (free) developer account may be required to access the file.

#### 2. Install XQuarz / X11
Download the installer for [XQuarz](http://xquartz.macosforge.org/landing/) to get X11 and the necessary libraries. This is only required for Mountain Lion, because Lion ships with X11. 

#### 3. Link Libraries
Run the following commands on your terminal shell:

        sudo mkdir -p /usr/local/include
        sudo ln -s /usr/X11/include/freetype2/freetype /usr/local/include/freetype
        sudo ln -s /usr/X11/include/ft2build.h /usr/local/include/ft2build.h
        sudo ln -s /usr/X11/include/png.h /usr/local/include/png.h
        sudo ln -s /usr/X11/include/pngconf.h /usr/local/include/pngconf.h
        sudo ln -s /usr/X11/include/pnglibconf.h /usr/local/include/pnglibconf.h
        
        sudo mkdir -p /usr/local/lib
        sudo ln -s /usr/X11/lib/libfreetype.dylib /usr/local/lib/libfreetype.dylib
        sudo ln -s /usr/X11/lib/libpng.dylib /usr/local/lib/libpng.dylib

This will link the necessary files to where matplotlib expects them to be.

#### 4. Install pip (with easy_install)
This step is only required if pip is not installed yet.
    
        sudo easy_install pip

#### 5. Install matplotlib (with pip)  
             
        sudo pip install matplotlib


To confirm that everything worked, run `python` and check that `import matplotlib` does not raise any errors.


## Windows

unknown. If you have successfully installed matplotlib on Windows, please let me know the necessary steps.
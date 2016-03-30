# Setup

Update system :

`sudo apt-get update && sudo apt-get upgrade`

Install pygame :

`sudo apt-get install python-pygame`

Install git :

`sudo apt-get install git`

Install and compile libgphoto2 and gphoto2 (for testing installation) from source :

`wget https://raw.githubusercontent.com/gonzalo/gphoto2-updater/master/gphoto2-updater.sh && chmod +x gphoto2-updater.sh && sudo ./gphoto2-updater.sh`

# Test

Connect your DSLR by USB to the raspberry.

`gphoto2 --summary`
# Setup

Update system :

`sudo apt-get update && sudo apt-get upgrade`

Install pygame :

`sudo apt-get install python-pygame`

Install git :

`sudo apt-get install git`

Install and compile libgphoto2 and gphoto2 (for testing installation) from source :

`wget https://raw.githubusercontent.com/gonzalo/gphoto2-updater/master/gphoto2-updater.sh && chmod +x gphoto2-updater.sh && sudo ./gphoto2-updater.sh`

Install python-gphoto2 :

`sudo apt-get install python-dev python-pip`

`sudo pip install gphoto2`

Install dependencies :

`sudo apt-get install python-pil`

# Test

Connect your DSLR by USB to the raspberry.

##gphoto2 

`gphoto2 --auto-detect` => should return your connected DSLR.

`gphoto2 --capture-image-and-download` => should take a picture and save a file in current directory.

`gphoto2 --capture-movie` + CTRL+C after few seconds => should save a mjpeg movie in current directory.

##python-gphoto2

`python /usr/local/share/python-gphoto2/examples/camera-summary.py` => should return your connected DSLR.



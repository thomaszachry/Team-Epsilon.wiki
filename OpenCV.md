This [script] (https://raw.githubusercontent.com/thomaszachry/Team-Epsilon/master/OpenCV/OpenCV.sh) will attempt to install OpenCV **Python 2.7** from Jay Rambhia's repo
````sh
#!/bin/bash
cd 
git clone https://github.com/jayrambhia/Install-OpenCV.git
cd Install-OpenCV
cd Ubuntu
sudo ./opencv_latest.sh
cd
sudo rm -rf Install-OpenCV
pip install imutils
````
After the installation has finished, you can verify and see whether cv2 package is working or not by the following commands:
  - `python` (This will launch the python shell)
  - `import cv2`
  - If no errors showed up, this means the installation has been completed successfully

![](https://raw.githubusercontent.com/thomaszachry/Team-Epsilon/master/Misc/Images/OpenCV-install-end.png)
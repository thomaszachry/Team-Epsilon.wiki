This [script] (https://raw.githubusercontent.com/thomaszachry/Team-Epsilon/master/OpenCV/OpenCVAnaconda.sh) will attempt to install OpenCV and OpenCV3 for **Anaconda Python 3.5**
````sh
#!/bin/bash
sudo apt-get -y install 
conda -y install -c https://conda.binstar.org/menpo opencv
conda -y install -c https://conda.binstar.org/menpo opencv3
pip -y install imutils
````
After the installation has finished, you can verify and see whether cv2 package is working or not by the following commands:
  - `python` (This will launch the python shell)
  - `import cv2`
  - If no errors showed up, this means the installation has been completed successfully

![](https://github.com/thomaszachry/Team-Epsilon/raw/randy/Misc/Images/OpenCV-install-test.png)
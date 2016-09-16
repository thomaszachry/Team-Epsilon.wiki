This [script] (https://raw.githubusercontent.com/thomaszachry/Team-Epsilon/master/OpenCV/OpenCVAnaconda.sh) will attempt to install OpenCV and OpenCV3 for **Anaconda Python 3.5**
````sh
#!/bin/bash
sudo apt-get -y install 
conda -y install -c https://conda.binstar.org/menpo opencv
conda -y install -c https://conda.binstar.org/menpo opencv3
pip -y install imutils
````
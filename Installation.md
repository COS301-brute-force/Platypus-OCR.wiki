# Software Details
Software requirements include Python 2.7 and additional Python modules PIL and OS as well as OpenCV, Flask, Tesseract and its Python wrapper pytesseract. This page includes details for using our docker image for software installation as well as installing all software individually.  

##  Docker 
A Docker image can be used to support all the software required to run the module. Docker software details can be found at https://www.docker.com/ under the Get Docker tab at the top of the page. There are installation details for various Operating Systems. Details of the docker image are as follows: 

Build 

```shell
docker build -t cos301-brute-force/platypus-ocr:source-latest .
```

Run OCR

```shell
docker run \
  -it \
  --rm \
  -e "FLASK_APP=server.py" \
  --name platypus-ocr-source \
  -v $(pwd):/usr/src/app \
  -p 3001:5000 \
  cos301-brute-force/platypus-ocr:source-latest
```

Alternatively, the required software can be installed individually as follows: 

## Python
Python version 2.7 is needed to support the use of OpenCV. Python 2.7 installation details can be found at https://www.python.org/download/releases/2.7/. All python modules, excluding OpenCV and tesseract, can be installed by using pip install xxxx in the command line where xxxx is replaced with the module name. Pip is available pre-installed with Python installations (versions: Python 2 >=2.7.9 or Python 3 >=3.4) or installation details can be found at https://pip.pypa.io/en/stable/installing/.

## OpenCV
OpenCV is required for image enhancement in order to improve character recognition. It can be installed by following the appropriate tutorials on the OpenCV page:

Windows installation: http://docs.opencv.org/3.2.0/d3/d52/tutorial_windows_install.html  

Linux installation: http://docs.opencv.org/trunk/d7/d9f/tutorial_linux_install.html   

IOS installation: http://docs.opencv.org/3.2.0/d5/da3/tutorial_ios_install.html   

## Tesseract 
Tesseract is the software used to recognise characters from an image. Tesseract installations for various Operating Systems can be found on their wiki at https://github.com/tesseract-ocr/tesseract/wiki.  Once tesseract has been installed, the Python wrapper for the engine, pytesseract, can be installed using a pip install pytesseract command. The installation details can be found at https://pypi.python.org/pypi/pytesseract.  

## Flask 
Flask is needed for communication of requests and responses involving the OCR module and other modules. Flask installation details for the various operating systems can be found at http://flask.pocoo.org/docs/0.12/installation/.  

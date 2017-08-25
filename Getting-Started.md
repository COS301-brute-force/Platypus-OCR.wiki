# How OCR works. 

![Deployment Diagram](https://github.com/COS301-brute-force/Platypus-OCR/blob/BasicOCR-NewArchitecture/OCRdeployment.png)

The function of the OCR (Optical Character Recognition) Module is to return recognised character strings. The module has image processing and character recognition capabilities. 
The Module currently consists of two Python scripts

The server.py script is used for communication between the ocr.py script and any module that requests the functionality thereof. The script uses Flask to facilitate this communication. The script receives a GET or POST request from a module. This request contains the name of the bill image to be processed. This name is then sent to the ocr.py script for processing and recognition. ocr.py then returns a JSON object of the data that it is has retrieved. This JSON object is then sent to the requesting module, allowing the application to return to listening for new requests.

The ocr.py script is responsible for the main functionality of the module, i.e. character recognition from an image. The script receives input from the server.py script as parameters. The processImage function is then called and receives the image name as a parameter. This image is then denoised and thresholded using a Gaussian blur using the OpenCV software. The image is saved as a new TIF image and returned. Currenlty the function is set up in such a way that there will only ever be one enhanced image saved at a time to reduce memory usage. The returned image is then analysed for characters and returned as a string. This string is then stripped of unnecessary characters and converted to the JSON format described on the JSON page of this Wiki. This JSON object is then returned to the server.py script for further use.   
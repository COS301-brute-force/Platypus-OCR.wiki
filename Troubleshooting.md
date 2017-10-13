# Troubleshooting the OCR 

## Nothing is displayed when I upload an image?

    The OCR will always return some text if the system is set-up correctly. When no text or garbage text is recognised a JSON string is still returned to the API. Formats of the JSON string can be found [here](https://github.com/COS301-brute-force/Platypus-OCR/wiki/JSON-Object-Format) 
    
    Thus, the API should always return some text to the mobile application. If there is no text returned, check the following: 

    * Ensure you are connected to a network for communication with the server
    * Ensure the server has been configured correctly and is running. See the installation details or API troubleshooting for the API module for this.

    ## The text I am getting is not right?

    If the information displayed to you is incorrect or absent, try taking a new photo that is closer up and has better lighting and alignment. The Tesseract recognition software is not perfect and thus will not yet be able to return exact character information each time. 
# Troubleshooting the OCR 

## There is no text displayed?
If there is no text response after attempting to upload the bill picture, ensure the following:
* Ensure you are connected to a network for communication with the server
* Ensure the server has been configured correctly and is running. See the installation details or troubleshooting for the API module.

## Error message received after uploading an image
When there is an error message, this means the character recognition failed. The Tesseract optical character recognition software is not yet perfect and may at times fail to recognize any meaningful characters or any characters at all. When this happens you can try to take a picture with that is closer up and has better lighting and alignment.

## The text I am getting is not right?
If the information displayed to you is incorrect or absent, try taking a new photo that is closer up and has better lighting and alignment. The Tesseract recognition software is not perfect and thus will not yet be able to return exact character information each time. 
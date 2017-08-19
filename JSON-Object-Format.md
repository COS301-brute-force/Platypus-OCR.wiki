**The OCR module returns the text recognised from a bill in JSON format, the particulars of this object's structure is given below:**

``{``
	``"data": {``
		``"type": "success/failure",``
		``"id": "xxx",``
		``"attributes": {``
			``"data":[``
				``{"id":"1","desc":"description of item 1","price":"xx.xx","quantity":"1"},``
				``{"id":"2","desc":"description of item 2","price":"xx.xx","quantity":"5"},``
				``{"id":"3","desc":"description of item 3","price":"xx.xx","quantity":"3"}``
			``]``
		``},``
		``"relationships": {``
			``"data":{total":"xx.xx"}``
		``}``
	``},``
	``"errors": {``
		``"id": "xxx",``
		``"code": "ERR1",``
		``"title": "semantic description"``
	``}``
``}``


Welcome to the Platypus-OCR wiki!


## Docker

**Environment: `source/default`**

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
  -p 5000:5000 \
  cos301-brute-force/platypus-ocr:source-latest
```
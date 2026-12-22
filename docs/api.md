[Back to the README](../README.md)

# Install and use

## What is inside

- **A web page** to upload a photo (or pick a sample), choose engines, and move a confidence threshold that
  re-colours the boxes instantly. Each engine gets its own panel with its boxes, text, confidence and timing.
- **A JSON API** built with FastAPI, with interactive docs at `/docs`: boxes, text, confidence and per-stage
  timing for every region, or the annotated image as a PNG.
- **Three engines behind one interface.** Adding a fourth is one class ([how](engines.md#adding-an-engine)).
- **A Docker set-up** with Traefik spreading requests over several containers, an HTTPS production mode and an
  optional GPU image.
- **Learning material**: [how scene-text OCR works](pipeline.md), [which engine to choose](engines.md)
  and [a benchmark you can re-run](../eval/README.md).

## Quick start

With Docker (builds the image, downloads the models once, starts Traefik and two OCR containers):

```bash
git clone https://github.com/NatLee/street-scene-ocr.git
cd street-scene-ocr
docker compose up --build
```

Open <http://localhost:8080>, click a sample photo and press **Read text**. The first read of each engine
takes a few extra seconds while it loads its models.

Without Docker, with the lightest engine (Python 3.11 or newer):

```bash
pip install -e ".[rapidocr]"          # or ".[easyocr]", ".[paddleocr]", ".[easyocr,rapidocr,paddleocr]"
OCR_DEFAULT_ENGINE=rapidocr street-scene-ocr serve
```

Then open <http://localhost:8000>. The same install gives you a command line:

```bash
street-scene-ocr read eval/data/photos/noodle-shop-21.jpg --engine rapidocr --annotated out.png
```

## Use the API

```bash
curl -F file=@eval/data/photos/street-name-signs.jpg -F engine=rapidocr http://localhost:8080/api/ocr
```

```json
{
  "engine": "rapidocr",
  "device": "cpu",
  "width": 927,
  "height": 1400,
  "min_confidence": 0.3,
  "regions": [
    {
      "text": "富錦街",
      "confidence": 0.9873,
      "confident": true,
      "polygon": [[285, 393], [402, 376], [409, 425], [293, 442]],
      "bbox": [285, 376, 409, 442]
    },
    {
      "text": "三民路",
      "confidence": 0.9994,
      "confident": true,
      "polygon": [[469, 459], [594, 491], [582, 536], [457, 505]],
      "bbox": [457, 459, 594, 536]
    }
  ],
  "text": "富錦街
三民路",
  "to_traditional": false,
  "stages_ms": {"detection": 228, "direction": 4.4, "recognition": 15},
  "total_ms": 256.4,
  "served_by": "a6c348492821"
}
```

Other endpoints:

| Endpoint | What it returns |
|---|---|
| `POST /api/ocr` | JSON as above. Form fields: `file`, and optionally `engine`, `min_confidence` (0–1) and `to_traditional` (convert Simplified characters with OpenCC). |
| `POST /api/ocr/annotated` | The image as PNG with green (confident) and red (unsure) outlines and labels. Extra field: `show_unsure`. |
| `GET /api/engines` | Engines on this server, whether they are installed and loaded, and the defaults. |
| `GET /healthz` | `{"status": "ok"}`, for Docker and Traefik. |
| `GET /docs` | Interactive API documentation (Swagger UI). |

From Python:

```python
import requests

with open("eval/data/photos/sheng-chun-shop.jpg", "rb") as photo:
    answer = requests.post(
        "http://localhost:8080/api/ocr",
        files={"file": photo},
        data={"engine": "paddleocr", "min_confidence": 0.5},
    ).json()

for region in answer["regions"]:
    print(f"{region['confidence']:.0%}  {region['text']}")
```

Every response carries an `X-Served-By` header with the name of the container that answered, so you can
watch Traefik spread the requests.

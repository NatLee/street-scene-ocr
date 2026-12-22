[Back to the README](../README.md)

# Development

## How it works

```mermaid
flowchart LR
    photo[/"Street photo"/] --> det["1 · Detection<br/>CRAFT or DB finds<br/>text lines"]
    det --> rec["2 · Recognition<br/>CRNN or PP-OCR reads<br/>each line (CTC)"]
    rec --> post["3 · Post-processing<br/>threshold +<br/>reading order"]
    post --> out[/"JSON · overlay · PNG"/]
```

The engines do steps 1 and 2; step 3 is shared code, so every engine is treated the same. The full
explanation, with the detectors' actual heat maps and the recognisers' readings side by side, is in
[docs/pipeline.md](pipeline.md).

![What the detectors see: CRAFT's character and link maps and the PP-OCRv6 text-line map](images/detection-maps.jpg)

## Project layout

```text
src/street_scene_ocr/
  engines/        one class per engine + the shared interface (base.py)
  service.py      loads engines on first use, runs the pipeline
  postprocess.py  confidence threshold, reading order
  render.py       draws boxes and labels (annotated PNG)
  evaluation.py   CER scoring used by the benchmark
  api.py          FastAPI app;  web/  the upload page
eval/             benchmark: photos, synthetic signs, labels, run.py, results/
docs/             pipeline, engines, deployment, history, images (+ figures.py, cover.html)
docker/           engine install script used by the Dockerfile
tests/            unit tests (fake engine) + a real-engine smoke test run in CI
```

## History

This started in 2021 as a take-home test for a job interview: build a scene-text recognition service for
Chinese and English street signs, with a Docker deployment plan. The original question, what the first
version did and its presentation are in [docs/history.md](history.md). Every feature of the 2021 version
is still here.

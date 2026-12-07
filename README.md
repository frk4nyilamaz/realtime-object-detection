![objDetection project cover](assets/project-cover.svg)

# objDetection

An experimental computer vision and camera-systems project exploring USB capture, YOLOv8 inference, CPU/CUDA execution, and localized overlays. It also includes a standalone Linux USB Camera Diagnostic tool for inspecting advertised camera modes and estimating raw bandwidth.

This repository preserves the original technical experiments. Camera, inference, recording, and Android behavior have not been runtime-validated during this portfolio cleanup. Historical development notes are retained in [CHANGELOG.md](CHANGELOG.md).

## Architecture

| Component | Responsibility |
| --- | --- |
| `app/mainCamTest.py` | Interactive source/backend/mode/model selection; sequential capture and inference loop; overlays, FPS, snapshots, and video recording. |
| `app/config.py` | Repository-relative paths, camera presets, GStreamer pipelines, and scrcpy command construction. |
| `app/camera.py` | OpenCV capture wrapper, V4L2 mode settings, frame validation, and release. |
| `app/android_camera.py` | Experimental scrcpy/ADB subprocess session, sink checks, logging, and shutdown. **Not invoked by the main application.** |
| `app/text_renderer.py` | OpenCV FreeType → Pillow → OpenCV Hershey text fallback chain. |
| `tools/label_registry.py` | Normalizes observed object names and assigns persistent local IDs in `labels/source.json`. |
| `tools/label_locale_store.py` | Stores ID-based Turkish translations and `ready`/`pending` status in `labels/tr.json`. |
| `tools/label_translator.py` | Preserved older cache/override experiment; not used by the main loop. Its translation fallback returns the original text. |
| `tools/migrate_legacy_translations.py` | Optional migration from the actual files under `tools/translations[old]`. |
| `tools/Camera_Diagnostic/cam.py` | Queries V4L2 and Linux sysfs, prints tables, and writes Markdown/CSV diagnostic reports. |

The main data path is camera → BGR frame → YOLO prediction → label registration and optional annotation → display/snapshot/recording. There is no training pipeline, tracking algorithm, threaded inference worker, or accuracy evaluation in the application.

`PROJECT_ROOT` is resolved from `app/config.py`, so model, font, label, and output paths follow the checkout location. The `models/` directory and runtime outputs are not supplied in the checkout.

## Camera backends and presets

The capture implementation is Linux-oriented: it uses `/dev/video*`, V4L2, Linux GStreamer sources, and, for diagnostics, `/sys`. It is not a ready-to-run native Windows or macOS camera application.

| Menu option | Actual implementation |
| --- | --- |
| USB / GStreamer | `cv2.CAP_GSTREAMER` with `v4l2src`, mode caps, optional `jpegdec`, `videoconvert`, and `appsink drop=true sync=false`. |
| USB / “FFmpeg-like direct device” | `cv2.CAP_V4L2` with requested FOURCC, width, height, and FPS set through OpenCV properties. The name is historical: this path does **not** launch FFmpeg or use `CAP_FFMPEG`. |
| Android | Opens an existing V4L2 sink through GStreamer without applying USB capture settings. The phone-to-sink producer must already be running. |

USB capture defaults to `/dev/video0`. Presets in `app/config.py` request:

- MJPG: 640 × 480, 800 × 600, or 1024 × 768 at 30 FPS.
- YUYV: 640 × 480 or 800 × 600 at 30 FPS; 1024 × 768 at 10 FPS.

These are requests, not guarantees of negotiated capture settings. The original informational preset text claims both formats reach 30 FPS at 1024 × 768; the committed diagnostic data and the YUYV preset instead show 10 FPS. That original comment/message is retained.

## YOLOv8, engines, and FPS

The startup menu offers `YOLOv8n`, `YOLOv8s`, and comparison mode. Each prediction uses `conf=0.35`; other prediction settings use the installed Ultralytics defaults.

| Selection | Behavior |
| --- | --- |
| YOLOv8n | Loads `models/yolov8n.pt` and displays one annotated stream. |
| YOLOv8s | Loads `models/yolov8s.pt` and displays one annotated stream. |
| Compare | Runs both models **sequentially on the same captured frame**, then opens separate result windows. Snapshots and recordings concatenate the two results horizontally. |

The comparison is a visual experiment, not a dataset accuracy benchmark or a concurrent inference implementation. It does not report separate model timings or measured accuracy claims. See the upstream [YOLOv8 model documentation](https://docs.ultralytics.com/models/yolov8/) for model information.

The initial engine is `cuda` when `torch.cuda.is_available()` is true, otherwise `cpu`. The `e` key switches between them when CUDA is available. The device is passed to `model.predict`; OpenCV's CUDA API is not used. CPU operation does not require CUDA.

The displayed FPS is the arithmetic mean of up to 30 instantaneous `1 / elapsed` samples. Timing starts before camera read and stops after prediction and detection rendering, before information/help panels, display, recording, and keyboard handling. Compare mode times both predictions together and displays the same combined FPS in both windows. It is not camera-advertised FPS, complete-loop throughput, or an isolated GPU benchmark.

## Controls, snapshots, and recordings

Use these lowercase keys while an OpenCV window has focus:

| Key | Action |
| --- | --- |
| `q` | Quit and release capture/recording resources. |
| `i` | Toggle the information panel. |
| `m` | Toggle key help. |
| `e` | Switch CPU/CUDA when available. |
| `l` | Switch English/Turkish object labels. |
| `p` | Save the current annotated view as JPEG. |
| `r` | Start/stop video recording; writing begins with the next processed frame. |
| `x` | Toggle detection boxes and object-label drawing; inference and source-label registration continue. |

Snapshots are written to `outputs/snapshots/snapshot_YYYYMMDD_HHMMSS.jpg`. Recordings use `outputs/recordings/record_YYYYMMDD_HHMMSS.avi`, MJPG encoding, and the actual output frame dimensions. Recording includes the displayed overlays and adds a REC badge to recorded frames; it does not record audio.

The writer's nominal FPS comes from the selected preset, clamped to 1–30 FPS, rather than measured inference throughput. A slower processing loop can therefore produce video whose playback timing differs from elapsed wall time. Filenames have one-second resolution, so closely repeated saves may reuse a filename. Codec availability depends on the installed OpenCV build.

## Label registry and Turkish support

The default language is English. Observed names are lowercased and whitespace-normalized for lookup, then assigned persistent sequential IDs. These are **local registry IDs**, not YOLO/COCO class IDs. `labels/source.json` records unique names, not per-frame detections, timestamps, or bounding-box history.

`labels/tr.json` maps those IDs to entries containing `id`, `label`, `translation`, and `status`. Turkish display uses a nonempty translation only when its status is `ready`. A missing translation encountered during label drawing is marked `pending` and displayed as `...`. Translation is manually maintained; there is no online translation service. Switching language affects object labels, not every prompt or menu string.

The current committed data contains 73 source labels and 69 locale entries: 65 marked `ready` and four `pending`. A `ready` entry is a workflow flag, not a guarantee of translation quality; some existing values remain English. JSON stores can be written during normal use and should not be edited concurrently by multiple application instances.

`TextRenderer` first tries OpenCV FreeType with `assets/fonts/FiraSans-Black.ttf`, then Pillow with that font, then `cv2.putText`. Turkish glyph rendering requires a working Unicode-capable font path through FreeType or Pillow; the final Hershey fallback is not equivalent.

### Legacy translations and migration

The actual legacy inputs are:

- `tools/translations[old]/label_cache.json`
- `tools/translations[old]/label_override.json`

The migration helper merges these dictionaries with override entries taking precedence. Valid Turkish values are upserted as `ready` translations into the current ID-based stores; missing source labels can receive new registry IDs. It does not delete the legacy files or run automatically at startup.

If deliberately needed, back up `labels/source.json` and `labels/tr.json` first, then run from the repository root:

```sh
python -m tools.migrate_legacy_translations
```

This command **writes label data**. It was not executed during this cleanup.

## Environment and installation

### Python and system dependencies

The source syntax requires Python 3.10 or newer. Choose a Python release supported by the PyTorch, Ultralytics, NumPy, Pillow, and OpenCV builds you install; the manifest is not version-locked.

| Dependency | Requirement |
| --- | --- |
| OpenCV Python binding | Native build with HighGUI/display support, V4L2 for direct USB capture, GStreamer for pipeline capture, image codecs, and MJPG/AVI video-writing support. |
| OpenCV FreeType | Optional preferred text renderer from compatible `opencv_contrib`, with FreeType/HarfBuzz build dependencies. Pillow is the implemented fallback. |
| GStreamer | Runtime/plugins providing `v4l2src`, JPEG decoding, video conversion, and appsink, plus build-time development files when compiling OpenCV. |
| PyTorch | CPU or CUDA-enabled build appropriate to the machine; Ultralytics performs inference through it. |
| NVIDIA / CUDA | For CUDA inference: compatible GPU, driver, and CUDA-enabled PyTorch runtime. Installing a CUDA toolkit alone does not make a CPU-only PyTorch build CUDA-capable. |
| V4L2 tools | `v4l2-ctl` from `v4l-utils` for the diagnostic tool; access permissions for the selected device are also required. |
| Android experiment | scrcpy with camera/V4L2 sink support, ADB and an authorized phone, plus a prepared `v4l2loopback` device on Linux. Not required for USB capture. |

Typical Debian/Ubuntu build dependencies include GStreamer base/good plugins and development packages, `v4l-utils`, FreeType/HarfBuzz development files, a compiler/CMake toolchain, and compatible OpenCV/contrib sources. Exact package names and build options depend on the distribution. The original custom OpenCV version/build recipe is not included, so an identical native environment cannot be reconstructed from this repository alone.

### Prepare the environment

From the repository root on Linux:

```sh
python3 -m venv .venv
source .venv/bin/activate
```

Select and install an appropriate CPU/CUDA PyTorch build using the official [PyTorch installation selector](https://pytorch.org/get-started/locally/). Then install the Python-level dependencies:

```sh
python -m pip install -r requirements/base.txt
```

**This pip command does not reproduce the custom OpenCV installation.** Ultralytics declares an `opencv-python` dependency and may install a wheel while resolving dependencies. That wheel can shadow/conflict with a separately built `cv2`; do not assume it provides the intended native capabilities. See the upstream [dependency manifest](https://github.com/ultralytics/ultralytics/blob/main/pyproject.toml).

Before launching, finish configuring the intended native OpenCV binding for this environment and avoid competing wheel/source installations. If it is installed outside the virtual environment, explicitly arrange its visibility; a default isolated venv does not automatically expose it. Use the [OpenCV build configuration reference](https://docs.opencv.org/4.x/db/d05/tutorial_config_reference.html) for GStreamer/V4L2/GUI and compatible extra modules. FreeType-specific prerequisites are described in the [contrib module documentation](https://github.com/opencv/opencv_contrib/blob/4.x/modules/freetype/README.md). Neither `opencv-python` nor `opencv-contrib-python` should be treated as a guaranteed replacement for that custom configuration. A headless build cannot supply the application's display windows.

The Python manifest lists `ultralytics`, `numpy`, `torch`, and `Pillow`; it does not install native GStreamer, V4L2, a GPU driver, or scrcpy. The application uses PyTorch CUDA inference rather than `cv2.cuda`, so compiling OpenCV itself with CUDA is not an application requirement.

### Model weights

Create `models/` and place the appropriate pretrained detection weights there before startup:

```text
models/
├── yolov8n.pt
└── yolov8s.pt
```

A single-model run needs its corresponding file; comparison needs both. Weights are not committed and `*.pt` is ignored. Obtain them separately from the appropriate Ultralytics release/model source and review its terms. Missing files can cause model loading to fail or trigger upstream download behavior; the application does not implement an offline-only guard. No weights were downloaded during this cleanup.

### Run the application

From the repository root, with the environment prepared:

```sh
python -m app.mainCamTest
```

Use module execution so imports from `app` and `tools` resolve correctly. Select USB or Android, the available backend/profile, and a model. USB defaults to `/dev/video0`; device/profile presets remain in `app/config.py`. Model loading occurs before the camera loop's exception-handling block, so loading errors may terminate startup directly.

## Android camera integration status

Android support is **partial and experimental**. The main menu selects an Android profile and reads an existing `/dev/video2` GStreamer stream. It retries capture/frame validation, but it does not import, start, monitor, or stop `AndroidCameraSession`. Selecting Android does not launch scrcpy or create a loopback device.

The preserved session helper checks the executable, looks for authorized ADB devices, checks the sink path, starts scrcpy, and writes `/tmp/android_camera_scrcpy.log`. It prefers an `adb` executable beside scrcpy, otherwise uses ADB from PATH. Its command requests a camera ID/size/FPS, `--v4l2-sink`, `--no-playback`, and `--no-audio`. Its process/shutdown handling is not wired into the main program.

Configure the executable before starting a process that uses this helper:

```sh
export SCRCPY_BINARY_PATH="/absolute/path/to/scrcpy"
```

Resolution order is the nonempty `SCRCPY_BINARY_PATH` environment variable, `scrcpy` found on PATH, then `tools/scrcpy/scrcpy` under the repository. Home-directory expansion and absolute resolution are applied. No binary is bundled; this setting does not complete the missing session integration.

For manual experimentation, Linux must already have a suitable `v4l2loopback` sink and an external scrcpy producer running before selecting Android. Follow the upstream [camera](https://github.com/Genymobile/scrcpy/blob/master/doc/camera.md) and [V4L2 sink](https://github.com/Genymobile/scrcpy/blob/master/doc/v4l2.md) instructions. Camera mirroring requires Android 12 or newer. The preset IDs 0/1 and requested sizes are assumptions about a device, not universally valid front/back camera identifiers; GStreamer does not enforce those selected profile dimensions itself.

## USB Camera Diagnostic

`tools/Camera_Diagnostic/cam.py` is independent of YOLO, PyTorch, and OpenCV. It uses the standard library, runs `v4l2-ctl` queries for driver/current-format/stream-parameter/advertised-mode information, and reads USB metadata through `/sys/class/video4linux`. It inspects device capabilities rather than measuring a running inference pipeline or capturing a timed video benchmark.

With a Linux camera available, a user can run:

```sh
mkdir -p outputs/diagnostics
python tools/Camera_Diagnostic/cam.py --device /dev/video0 --output-prefix outputs/diagnostics/camera_video0
```

The output-prefix parent directory must already exist. Without `--output-prefix`, files use `camera_diag_<device>_<timestamp>` in the current working directory:

| Suffix | Contents |
| --- | --- |
| `_summary.csv` | Device/driver/capability fields, USB identity/link speed, current mode, maximum advertised resolution, and formats. |
| `_modes.csv` | FOURCC, compression flag, resolution, megapixels, nominal bits per pixel, FPS/interval, and estimated raw bandwidth. |
| `_report.md` | Human-readable summary and mode tables. |

The parser calculates numeric rates for discrete intervals. Non-discrete interval specifications retain descriptive values and `n/a` bandwidth; stepwise/continuous size ranges are not exhaustively enumerated. Duplicate advertised rows can remain in reports.

### Bandwidth calculations

For formats with a known nominal bit depth:

```text
megapixels = width × height / 1,000,000
raw Mbps   = width × height × FPS × bits_per_pixel / 1,000,000
raw MB/s   = raw Mbps / 8
```

These use decimal units. Examples from the code's format map:

- YUYV: 16 bits/pixel, so 640 × 480 at 30 FPS is **147.456 Mbps / 18.432 MB/s**.
- BGR3/RGB3: 24 bits/pixel, so the same dimensions/rate would be **221.184 Mbps / 27.648 MB/s**.
- MJPG/JPEG/H.264/HEVC and other unknown/compressed cases have variable or unavailable estimates; resolution and FPS alone do not determine their actual transport bitrate.

The estimate excludes USB/protocol overhead, padding, and contention; it is not measured bus traffic. A reported 480 Mbps USB link is not a guarantee of usable payload capacity. The maximum listed resolution is not proof of the physical sensor's megapixel count.

### Existing reports and privacy

The committed `camera_diag_video0_20260406_140423_*` examples are historical outputs, not tests performed for this cleanup. They list MJPG and YUYV modes, a maximum advertised 3264 × 2448 resolution, and 1024 × 768 at 30 FPS for MJPG versus 10 FPS for YUYV. These are properties of that recorded device, not universal camera recommendations.

The Markdown report and summary CSV retain a USB serial identifier, USB controller/bus topology, vendor/product IDs, manufacturer/product strings, driver version, device path, and a collection timestamp. Their original contents were preserved. Review/redact those fields before redistributing them as anonymous examples. New conventional diagnostic outputs are ignored; existing tracked reports remain in Git.

## Font licensing and preserved assets

The 18 bundled Fira Sans files identify version 4.203, copyright 2012–2016 The Mozilla Foundation and Telefonica S.A., and Open Font License 1.1 or later in their metadata. `NotoSans-Regular.ttf` identifies version 2.004, copyright 2015 Google LLC, and SIL OFL 1.1.

There is no separate full OFL/copyright distribution file in this checkout. Embedded license references and the notices here do not replace checking the complete original distribution notices. Font binaries have not been modified or removed. The [official OFL text](https://openfontlicense.org/open-font-license-official-text/) describes the applicable redistribution conditions; retain the matching upstream license/copyright material when distributing the fonts. These third-party notices do not establish a license for the project's own code.

## Validation and limitations

Only static review, Python syntax checks, JSON/CSV/font-metadata inspection, and Git diff checks were performed for this cleanup. No camera was opened; no migration, package installation, model download, CUDA setup, live inference, recording, or long-running test was executed.

The original architecture, algorithms, comments, presets, and experimental implementations are retained. Apart from path configuration, runtime behavior was not changed. Native OpenCV reproducibility, hardware negotiation, Android session integration, codec availability, manual translation completeness, and runtime CPU/CUDA behavior remain limitations rather than verified compatibility claims.

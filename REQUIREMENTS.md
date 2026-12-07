# Omni-Mask — hardware and system requirements

**Language:** English | [Polski](REQUIREMENTS-PL.md)

This document covers two desktop deployment configurations:

- **A — without the PII model:** FastMasker rule-based masking only.
- **B — with the PII model:** FastMasker plus local entity detection using `radlab/pii-pl-v1.0` through `radlab-pii-classification` (the `anonymizer-model` repository).

> **Requirements status:** dependencies and runtime behaviour were reviewed in source code. CPU, RAM and disk figures below are **planning estimates, not benchmark results or guaranteed vendor minimums**. No installation tests or performance measurements were performed. Memory headroom depends particularly on the text length passed to the model and spreadsheet size.

## 1. At a glance

| Component | A — without the PII model | B — with the PII model |
|---|---|---|
| Purpose | Mask rule-detectable data | Rules plus contextual entity detection |
| CPU — starting configuration for small files | 2 cores, 64-bit processor | 4 cores, 64-bit processor |
| CPU — recommended | 4 or more cores | 8 or more high-performance cores |
| RAM — starting configuration | 4 GB | 16 GB for short text segments and small files |
| RAM — recommended | 8 GB; 16 GB for large spreadsheets/PDFs | 32 GB; long sequences may require more |
| Free disk — environment and cache budget | 2–4 GB | 8–12 GB with a CPU installation |
| Additional data storage | Input files, output files, mapping keys and reports | Same as A |
| GPU / VRAM | Not required | Not required; current inference runs on CPU |
| Internet during processing | Not required after dependency installation | Not required after dependencies and the complete model/tokenizer have been downloaded |
| Initial model download | None | Approximately 1.78 GB for weights and tokenizer |

Disk budgets exclude user data, multiple virtual environments, installer caches, application builds and accidentally installed CUDA libraries. Disabling PII does not shrink an existing environment.

## 2. What changes between configurations?

### A — rule-based masking without using the model

Omni-Mask exposes rules for:

- PESEL, NIP/EU VAT, REGON and KRS identifiers;
- phone numbers, email addresses and URLs;
- IBAN/NRB bank account numbers;
- identity card and passport numbers;
- postal codes.

**The “Address” rule in this version matches postal codes, not complete addresses.** The complete FastMasker library rule catalogue is not the same as the rules connected to the Omni-Mask GUI.

This configuration does not provide contextual detection of names, organisations or locations. Model weights and working PyTorch inference are not required for rule-based processing.

### B — rules plus the PII model

After applying the rules, the model processes these GUI-selectable categories:

- `PERSON` — people;
- `LOCATION` — locations;
- `ORGANIZATION` — organisations;
- `FACILITY` — facilities;
- `PRODUCT` — products;
- `EVENT` — events.

The model loads on first PII use and remains in process memory. Unchecking PII categories after using the model does not automatically release that memory; restart the application for a lighter session.

## 3. System requirements

### Operating system and architecture

Use a 64-bit operating system with a working graphical desktop and Python/Tk:

| Platform | Deployment recommendation | Notes |
|---|---|---|
| Linux x86_64 | A supported distribution, such as Ubuntu 22.04/24.04 LTS | Tkinter and `venv` system packages may need to be installed; a graphical session is required |
| Windows x86_64 | Windows 11, Python with Tcl/Tk support | Launch with `python main.py`; `run.sh` is a Bash script |
| macOS Apple Silicon | A supported macOS release, native arm64 Python and working Tcl/Tk | The repository includes an `.app` build script |
| macOS Intel | An x86_64 environment with compatible packages available | Python/PyTorch compatibility is particularly important for PII; see `BUILD-PL.md` |

These are suggested deployment targets, **not an officially tested compatibility matrix**. The repository does not define a common minimum OS version. Binary package availability on other architectures needs separate verification.

### Python and libraries

- **Suggested starting point: Python 3.11 or 3.12**, in a dedicated virtual environment.
- `omni-mask` itself does not declare `requires-python`; the reviewed plugin package requires Python ≥ 3.10. Unpinned dependencies may raise that requirement.
- **Tkinter/Tcl-Tk is required** and is not normally installed through `pip`.
- Core declarations in `requirements.txt`:

| Package | Repository declaration | Purpose |
|---|---|---|
| `pandas` | `>=2.2.0` | Mapping data and exports |
| `openpyxl` | `>=3.1.2` | XLSX workbooks and mapping keys |
| `python-docx` | `>=1.1.2` | DOCX documents |
| `PyMuPDF` | `>=1.24.0` | PDF extraction and redaction |
| `radlab-llm-router-plugins` | Unpinned | FastMasker and rules |
| `radlab-pii-classification` | Unpinned | PII model integration |

Configuration B also requires working, mutually compatible **PyTorch, Transformers and tokenizer dependencies**. The reviewed `AnonPredictor` imports `torch` and `transformers` directly, although its package metadata lists them under the optional `train` extra. Do not assume the base package installation always provides a working inference environment.

Microsoft Office, LibreOffice, an external LLM server, a database, Docker and an HTTP server are not required. The current interface is a Tkinter desktop application, not a web application.

## 4. Running without the PII model

### Important limitation in the current repository

**“Without the model” primarily means no weight download and no inference, not a guaranteed ML-package-free installation.**

- `requirements.txt` includes the PII package even for rule-only users.
- The reviewed `radlab-llm-router-plugins` package itself depends on `radlab-pii-classification`. Removing one line from `requirements.txt` therefore does not eliminate that package.
- Omni-Mask attempts to import `AnonPredictor` at startup and catches import errors. The model itself only loads when PII is used.
- All PII categories in the GUI are **checked by default**.

### Procedure

```bash
git clone https://github.com/radlab-dev-group/omni-mask.git
cd omni-mask
python3 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
python main.py
```

On Windows, use `python` instead of `python3` and activate the environment in PowerShell:

```powershell
.\.venv\Scripts\Activate.ps1
```

Before processing, **uncheck every category in the “PII (AI)” section**. Keep the desired FastMasker rules enabled. There is currently no documented CLI switch such as `--no-pii`.

If physical absence of `torch`, `transformers` and the PII package is mandatory, a separate dependency profile must be prepared and tested, potentially including changes to the plugin library's dependencies. Bypassing dependencies with `pip --no-deps` is not recommended.

## 5. Running with the PII model

1. Set up the environment as described in section 4.
2. Install a PyTorch version appropriate for your OS. A **CPU build** is sufficient for the current implementation. Use the [PyTorch installation selector](https://pytorch.org/get-started/locally/) to avoid unnecessary CUDA libraries.
3. Install Transformers if it was not installed through dependencies:

```bash
python -m pip install transformers
python -m pip check
```

4. Check the integration imports:

```bash
python -c "import torch, transformers; from pii_classification.inference.inference import AnonPredictor; print('PII import: OK')"
```

5. Download and load the model before working offline. This step needs Hugging Face access and sufficient RAM:

```bash
python -c "from pii_classification.inference.inference import AnonPredictor; AnonPredictor('radlab/pii-pl-v1.0'); print('Model loaded')"
```

6. Run `python main.py`, keep the required PII categories enabled and test with synthetic data.

This procedure is a starting point, not a tested lockfile. The repository does not pin the full dependency set. Once a working environment has been validated, record its versions, for example with `python -m pip freeze > requirements-lock.txt`, and retain the model revision identifier.

### GPU and quantisation: actual implementation

The reviewed `AnonPredictor` accepts `device="cpu"`, but contains a `TODO` for moving the model to the requested device. It also does not move input tensors to CUDA/MPS. Omni-Mask passes only the model identifier to the constructor.

Consequently:

- installing a GPU does not automatically accelerate the current code;
- CUDA, cuDNN and VRAM are not runtime requirements;
- Apple Silicon does not automatically imply MPS acceleration;
- the predictor supports an optional dynamic quantisation path, but Omni-Mask does not enable it; the sizing table assumes no INT8 savings.

## 6. Model size, memory and large documents

`radlab/pii-pl-v1.0` has **441,849,865 FP32 parameters**. Its `model.safetensors` file occupies **1,767,447,700 bytes**, approximately **1.77 GB / 1.65 GiB**. Tokenizer files and configurations bring the download to approximately 1.78 GB.

**Weight size is not the application's total RAM requirement.** The OS, Python, libraries, document structures, tokenisation, intermediate tensors and mapping registry also need memory. The model configuration supports long sequences (8,194 positions, approximately 8,192 content tokens); long inputs can substantially increase memory usage and inference time, depending on the attention backend.

In the current implementation:

- the GUI processes files sequentially in a worker thread; it is not a multiprocess inference service;
- TXT/CSV files are read in full;
- text from all PDF pages is combined into one anonymisation call;
- DOCX uses smaller fragments, including paragraphs, while XLSX processing operates on cells;
- XLSX workbooks use standard `openpyxl` loading, not streaming mode;
- the mapping registry grows with the number of distinct detected values in the session.

**Important coverage limitation:** the predictor uses `truncation=True`, with no visible overlapping-window processing. Text beyond the tokenised range is appended with the `O` label, meaning the model does not detect PII in that suffix. This is particularly relevant to long TXT/CSV files and multipage PDFs. Additional RAM does not fix this limitation; processing logic must change.

No “pages per minute” figure is provided: it would be unreliable without representative benchmarks.

## 7. Offline and isolated environments

Processing can run locally once dependencies and, for configuration B, the complete model and tokenizer have been installed/downloaded.

Prepare the following before deploying to an isolated environment:

1. Python with Tkinter and OS packages for the target platform.
2. Compatible Python installation packages, including transitive dependencies.
3. A complete Hugging Face model cache accessible to the account running the application.
4. Read permissions for input files and write permissions for outputs, keys and cache.

Example settings before downloading the model, followed by offline operation (Bash):

```bash
# Set before downloading and keep the same location when running.
export HF_HOME="$HOME/.cache/omni-mask/huggingface"

# Enable only after the complete cache has been prepared.
export HF_HUB_OFFLINE=1
export TRANSFORMERS_OFFLINE=1
python main.py
```

On Windows, the equivalent is, for example, `$env:HF_HUB_OFFLINE = "1"`. Offline flags do not download missing files. For environments with strict network policies, test with outbound traffic blocked.

## 8. File formats and operational requirements

- **TXT/CSV:** read as UTF-8 with decoding errors ignored; convert other encodings beforehand.
- **DOCX:** handled by `python-docx`. Although the code recognises the `.doc` extension, it has no legacy binary Word converter; convert to DOCX first.
- **XLSX:** handled by `openpyxl`. Legacy `.xls` files likewise need conversion; extension recognition does not imply format support.
- **PDF:** requires text extractable by PyMuPDF. The code does not perform OCR; scans need separate preparation and validation. PDF deanonymisation is not implemented.
- A graphical session is required. Running on a headless server is not a ready-made, documented file-processing CLI mode.
- An SSD, a separate output directory and adequate room for documents and mapping keys are recommended for large datasets. Compressed DOCX/XLSX file size does not reflect in-memory requirements.

### Security

XLSX mapping keys and reports may contain **original sensitive data**. Store them separately from shared outputs, with access control and encryption according to organisational policy. Do not commit them to Git or send them to AI services.

A reversible mapping-based process should be treated as **pseudonymisation**, not guaranteed irreversible anonymisation. Disabling PII reduces detection coverage. The PII model also cannot guarantee complete detection. Prediction errors are caught in the code and may leave text without model-based masking; task completion alone does not prove protection is complete.

## 9. Pre-deployment checklist

- [ ] `python -m tkinter` opens a test window.
- [ ] `python -m pip check` reports no dependency conflicts.
- [ ] Configuration A: all PII categories are unchecked; masking works without downloaded weights or network access.
- [ ] Configuration B: the model loads from the local cache and detects people and organisations in an offline test sample.
- [ ] Representative large files have been checked for peak RAM, processing time, disk usage and output completeness.
- [ ] Text beyond the tokenisation limit has been assessed; segmentation has been implemented or input length restricted.
- [ ] PII error logs and output documents have been reviewed.
- [ ] Dependency versions, repository revision and model revision have been recorded.
- [ ] Keys and reports are protected and excluded from version control.

## 10. Sources and scope

Review date: **7 December 2026**. This document describes the revisions below, not arbitrary future PyPI releases.

- Omni-Mask: [`cd0d1b8805dfcc7a0c4dd22e4cc046c23398899e`](https://github.com/radlab-dev-group/omni-mask/tree/cd0d1b8805dfcc7a0c4dd22e4cc046c23398899e):
  - [`requirements.txt`](https://github.com/radlab-dev-group/omni-mask/blob/cd0d1b8805dfcc7a0c4dd22e4cc046c23398899e/requirements.txt), [`core/logic.py`](https://github.com/radlab-dev-group/omni-mask/blob/cd0d1b8805dfcc7a0c4dd22e4cc046c23398899e/omni_mask/core/logic.py), [`gui/app.py`](https://github.com/radlab-dev-group/omni-mask/blob/cd0d1b8805dfcc7a0c4dd22e4cc046c23398899e/omni_mask/gui/app.py), `loaders/` and `BUILD-PL.md`.
- Anonymizer-model: [`e4534cdb0173dea13bd30a46205cba87dd8d4a13`](https://github.com/radlab-dev-group/anonymizer-model/tree/e4534cdb0173dea13bd30a46205cba87dd8d4a13): `pyproject.toml` and [`inference.py`](https://github.com/radlab-dev-group/anonymizer-model/blob/e4534cdb0173dea13bd30a46205cba87dd8d4a13/pii_classification/inference/inference.py).
- LLM Router Plugins: [`e3a432ed2baaf6d582ae9a3cbb795d556d8b8b0e`](https://github.com/radlab-dev-group/llm-router-plugins/tree/e3a432ed2baaf6d582ae9a3cbb795d556d8b8b0e): `setup.py` and FastMasker implementation.
- Model: [`radlab/pii-pl-v1.0`, revision `97ba763518491bb17dc10ab1870453d3abb4ef09`](https://huggingface.co/radlab/pii-pl-v1.0/tree/97ba763518491bb17dc10ab1870453d3abb4ef09), [file and parameter metadata](https://huggingface.co/api/models/radlab/pii-pl-v1.0?blobs=true) and [configuration](https://huggingface.co/radlab/pii-pl-v1.0/blob/97ba763518491bb17dc10ab1870453d3abb4ef09/config.json).

> Version caveat: dependency repository source code was reviewed. Current PyPI releases were not confirmed to contain identical code. Verify the packages actually installed before deployment.

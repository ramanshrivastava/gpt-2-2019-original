# Installation

Git clone this repository, and `cd` into directory for remaining commands
```
git clone https://github.com/openai/gpt-2.git && cd gpt-2
```

Then, follow instructions for either native or Docker installation.

## Native Installation

### Prerequisites
- Python 3.9, 3.10, or 3.11 (recommended: 3.10)
- [uv](https://github.com/astral-sh/uv) package manager (recommended) or pip

### Setup with uv (Recommended)

1. Create and activate a virtual environment:
```bash
uv venv
source .venv/bin/activate  # On Windows: .venv\Scripts\activate
```

2. Install dependencies (includes TensorFlow 2.x):
```bash
uv pip install -r requirements.txt
```

3. Download a model:
```bash
python download_model.py 124M
```

Available models: `124M`, `355M`, `774M`, `1558M` (larger = better quality, more memory)

### Setup with pip (Alternative)

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
python download_model.py 124M
```

### Model Memory Requirements

| Model | Parameters | ~RAM/VRAM |
|-------|------------|----------|
| 124M  | 124M | ~500MB |
| 355M  | 355M | ~1.5GB |
| 774M  | 774M | ~3GB |
| 1558M | 1.5B | ~6GB |

## Docker Installation

Build the Dockerfile and tag the created image as `gpt-2`:
```
docker build --tag gpt-2 -f Dockerfile.gpu . # or Dockerfile.cpu
```

Start an interactive bash session from the `gpt-2` docker image.

You can opt to use the `--runtime=nvidia` flag if you have access to a NVIDIA GPU
and a valid install of [nvidia-docker 2.0](https://github.com/nvidia/nvidia-docker/wiki/Installation-(version-2.0)).
```
docker run --runtime=nvidia -it gpt-2 bash
```

# Running

| WARNING: Samples are unfiltered and may contain offensive content. |
| --- |

Some of the examples below may include Unicode text characters. Set the environment variable:
```
export PYTHONIOENCODING=UTF-8
```
to override the standard stream settings in UTF-8 mode.

## Unconditional sample generation

To generate unconditional samples from the small model:
```bash
python src/generate_unconditional_samples.py --model_name=124M --nsamples=1
```

For better quality output, tune the sampling parameters:
```bash
python src/generate_unconditional_samples.py --model_name=124M --top_k=40 --temperature=0.7 --nsamples=1
```

To check flag descriptions, use:
```bash
python src/generate_unconditional_samples.py -- --help
```

## Conditional sample generation (Interactive)

To interactively prompt the model and generate completions:
```bash
python src/interactive_conditional_samples.py --model_name=124M
```

For better quality output:
```bash
python src/interactive_conditional_samples.py --model_name=124M --top_k=40 --temperature=0.7
```

To check flag descriptions, use:
```bash
python src/interactive_conditional_samples.py -- --help
```

## Sampling Parameters

- `--temperature`: Controls randomness (0.0 = deterministic, 1.0 = more random). Default: 1.0. Try 0.7 for coherent output.
- `--top_k`: Limits sampling to top k tokens. Default: 0 (no limit). Try 40 for better quality.
- `--top_p`: Nucleus sampling threshold. Default: 1.0.
- `--nsamples`: Number of samples to generate. Default: 1.
- `--length`: Number of tokens to generate. Default: determined by model.

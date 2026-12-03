# SingularityCE 4.1.5: A Beginner's Guide

**A practical guide to Python, machine learning, LLMs, and HPC/Slurm clusters**

This guide is written for readers who are new to Singularity but may have used Docker before. All examples are intended for Linux environments. The version installed on your system is `singularity-ce version 4.1.5`. All examples use the `singularity` command and the default native runtime mode, following the 4.1 documentation series. You do not need to reinstall anything to get started.

## Table of Contents

1. [Core concepts](#1-concepts)
2. [Differences from Docker](#2-docker)
3. [Installation and initial checks](#3-install)
4. [Your first image and container](#4-first)
5. [The run, exec, and shell commands](#5-commands)
6. [Accessing files and directories](#6-bind)
7. [Building an image with a definition file](#7-build)
8. [Converting a Docker image to SIF](#8-convert)
9. [Running Python and using GPUs](#9-gpu)
10. [Running an LLM project](#10-llm)
11. [Running jobs with Slurm](#11-slurm)
12. [Environment, cache, and offline execution](#12-env)
13. [Sandbox and image modification](#13-sandbox)
14. [Troubleshooting common errors](#14-errors)
15. [Equivalent commands and GitHub](#15-git)
16. [Exercises and resources](#16-resources)

<a id="1-concepts"></a>
## 1. Core Concepts

Suppose your application requires Ubuntu, Python, PyTorch, and several other libraries. Instead of reinstalling them on every computer, we create a portable environment.

| Term | Meaning | Example |
|---|---|---|
| Host | The actual system on which the application runs | Linux workstation or HPC node |
| Image | A file or collection of files containing the software environment | `llm-bio.sif` |
| Container | A runtime environment created from an image | Running `python train.py` inside the environment |
| Runtime | Software that runs the environment | SingularityCE |
| Definition File | Instructions for building an image | `python.def` |
| Bind mount | Mapping a host directory to a path inside the container | `/data:/workspace/data` |
| SIF | The standard image format in SingularityCE | Singularity Image Format |

```mermaid
flowchart TD
    A[Definition file or Docker image] -->|build / pull| B[Image: llm-bio.sif]
    B -->|exec / run / shell| C[Running container]
    D[Host project and data] -->|bind mount| C
    C --> E[Python / PyTorch / LLM]
    F[Host Linux kernel and GPU driver] --> C
```

**An image and a container are not the same thing.** A SIF file can remain on disk without running any application. When we execute `exec` or `run`, a runtime environment is created. After the application finishes, the image remains. A typical SIF image is compressed and read-only.

A container is not a full virtual machine: it uses the host's Linux kernel and does not need to boot an independent operating system.

### What is the difference between SingularityCE and Apptainer?

Both projects evolved from the original Singularity project, but they have separate releases and documentation. Your system runs SingularityCE 4.1.5, so this guide uses the `singularity` command rather than `apptainer`.

<a id="2-docker"></a>
## 2. Differences from Docker

| Feature | Docker | SingularityCE 4.1.5 (typical SIF mode) |
|---|---|---|
| Build file | `Dockerfile` | `*.def` or Docker image conversion |
| Image | OCI layers | Usually a single `.sif` file |
| Execution | `docker run` | `singularity exec` / `run` |
| Daemon | Typically the Docker daemon | Not required |
| Runtime user | Depends on image and runtime settings | Typically the same UID/GID as the host user |
| Image filesystem | Writable container layer | Read-only SIF |
| Host directories | Usually mounted with `-v` | Several default binds + `--bind` |
| GPU NVIDIA | `--gpus all` | `--nv` |
| HPC | Requires cluster support and configuration | Well suited to shared computing environments |

Note: Docker can also run in rootless mode. SingularityCE may require fakeroot or administrative privileges to **build** an image; building and running are separate operations.

<a id="3-install"></a>
## 3. Installation and Initial Checks

### Check the installed version

```bash
command -v singularity
singularity --version
```

Your system's output:

```text
singularity-ce version 4.1.5
```

SingularityCE is therefore installed, and you can proceed directly to Section 4. To view help for this version:

```bash
singularity --help
singularity exec --help
singularity build --help
```

### On HPC systems

If the command is unavailable in another shell or compute node and your cluster uses Environment Modules:

```bash
module avail singularity
# Only if the module is available and needed:
module load singularity
singularity --version
```

The exact module name may include a version (for example, `singularity/4.1.5`). Select it from the output of `module avail`. If the command is already available, there is no need to run `module load`. Installing software with `sudo` on a login node is generally not permitted.

### Installation on a personal Linux machine (only if needed)

To install on another machine, obtain the package appropriate for your distribution and architecture from the [4.1.5 release page](https://github.com/sylabs/singularity/releases/tag/v4.1.5). Verify the published checksum before installation. If no suitable package is available, follow the [4.1 installation guide](https://docs.sylabs.io/guides/4.1/admin-guide/installation.html) to build from source. For new installations, also check support status and security updates; version 4.1.5 was selected for this guide to match your existing system.

<a id="4-first"></a>
## 4. Your First Image and Container

Create a test directory:

```bash
mkdir -p ~/singularity-demo
cd ~/singularity-demo
```

Download an Ubuntu image from Docker Hub:

```bash
singularity pull ubuntu.sif docker://ubuntu:24.04
ls -lh ubuntu.sif
```

This command does not install Ubuntu on the host; it creates a local image. Now execute a command inside it:

```bash
singularity exec ubuntu.sif cat /etc/os-release
```

To see the host operating system version, run the same command outside the container:

```bash
cat /etc/os-release
```

You can also run an image without a separate pull step:

```bash
singularity exec docker://ubuntu:24.04 cat /etc/os-release
```

In this case, the runtime retrieves and prepares the image. For repeated or offline execution, a local SIF file is more suitable.

<a id="5-commands"></a>
## 5. Differences Between `exec`, `shell`, and `run`

### exec: Execute a specific command

```bash
singularity exec ubuntu.sif echo 'Hello from container'
singularity exec ubuntu.sif ls /usr/bin
```

Syntax:

```text
singularity exec [OPTIONS] IMAGE COMMAND [ARGUMENTS]
```

For Python projects, we generally use `exec`.

### shell: Enter the environment interactively

```bash
singularity shell ubuntu.sif
```

You can now execute commands in the shell inside the environment:

```bash
whoami
pwd
cat /etc/os-release
exit
```

`exit` leaves the shell but does not delete the image file.

### run: Execute the image's default program

```bash
singularity run ubuntu.sif
```

`run` executes the default behavior defined in the image's runscript. For images converted from Docker, this behavior is generally derived from `ENTRYPOINT` and `CMD`, but you should inspect the runscript to be certain:

```bash
singularity inspect --runscript ubuntu.sif
```

### Do we need to keep the container running as in Docker?

No. For scientific computation, a single `exec` command is usually sufficient. Once it finishes, you can reuse the same SIF. SingularityCE also supports long-running instances, but these are not necessary for ordinary training.

<a id="6-bind"></a>
## 6. Accessing Files and Directories (Bind Mounts)

Python files, data, models, and outputs are best stored outside the SIF file. This allows you to modify your code without rebuilding the image.

```bash
mkdir -p data results
printf 'Hello\n' > data/input.txt
singularity exec --bind "$PWD/data:/data:ro" ubuntu.sif cat /data/input.txt
```

Syntax:

```text
--bind HOST_PATH:CONTAINER_PATH[:ro|rw]
```

- `ro`: Read-only.
- `rw`: Read and write (the default, provided host permissions allow it).

Example with multiple directories:

```bash
singularity exec \
    --bind "$PWD/data:/data:ro" \
    --bind "$PWD/results:/results:rw" \
    ubuntu.sif bash -c 'cat /data/input.txt > /results/output.txt'

cat results/output.txt
```

The output file remains on the host. The user must still have write permission on the host path. Mounting a directory over a path inside the container can temporarily hide the original contents of that path.

By default, the home and current working directories are usually accessible, but this depends on the version and cluster configuration. For reproducible scripts, use explicit bind mounts and `--pwd`.

<a id="7-build"></a>
## 7. Building an Image with a Definition File

Create a file named `python.def`:

```singularity
Bootstrap: docker
From: python:3.12-slim

%post
    python -m pip install --no-cache-dir numpy==2.2.6
    mkdir -p /workspace /data /results

%environment
    export PYTHONUNBUFFERED=1

%runscript
    exec python "$@"

%test
    python -c "import numpy; print(numpy.__version__)"

%labels
    Description Python scientific demo
```

| Section | Purpose |
|---|---|
| `Bootstrap` / `From` | Select the base image |
| `%post` | Install software during the build |
| `%environment` | Set runtime environment variables |
| `%runscript` | Define the default behavior of the run command |
| `%test` | Check the environment during the build or through a separate test |
| `%labels` | Provide descriptive image metadata |
| `%files` | Copy files from the host into the image during the build, if needed |

Build the image:

```bash
singularity build --fakeroot python.sif python.def
```

If fakeroot is not configured on your system, you can use `sudo singularity build python.sif python.def` on a personal Linux machine where you have administrative permission. On HPC, follow the method approved by the cluster administrator or build the image on another machine.

Test the image:

```bash
singularity test python.sif
singularity exec python.sif python --version
singularity exec python.sif python -c 'import numpy as np; print(np.arange(5))'
singularity run python.sif --version
```

### Do we need to rebuild the image after every code change?

No. Rebuild the image when libraries or the software environment change. If only `train.py` has changed, simply execute the new version of the code through a bind mount.

<a id="8-convert"></a>
## 8. Converting a Docker Image to SIF

If you already have `Dockerfile.llm-bio`, you do not necessarily need to maintain a separate `.def` file.

### Method A: An image in a Docker registry

```bash
singularity pull python.sif docker://python:3.12-slim
# Or:
singularity build python.sif docker://python:3.12-slim
```

Treat these two commands as alternatives, not as two required steps.

### Method B: A local Docker image

On a Linux machine where both Docker and SingularityCE are installed:

```bash
docker build -f Dockerfile.llm-bio -t llm-bio:1.0 .
singularity build llm-bio.sif docker-daemon:llm-bio:1.0
```

Access to the Docker daemon is required. If this method fails due to permissions or configuration, try the archive method.

### Method C: Transfer a Docker image as a TAR archive

```bash
docker save -o llm-bio.tar llm-bio:1.0
singularity build llm-bio.sif docker-archive:llm-bio.tar
```

The TAR file is used to transfer the OCI/Docker image, not as the final SIF file. You do not need to keep both large files indefinitely.

### Recommended workflow for HPC

```mermaid
flowchart LR
    A[Dockerfile.llm-bio] --> B[Docker image]
    B --> C[Local Docker testing]
    B --> D[SIF conversion]
    D --> E[Transfer to HPC]
    E --> F[SingularityCE + Slurm]
```

```bash
# Replace the username, address, and path
rsync -avP llm-bio.sif USER@HPC_HOST:~/images/
```

Create the destination directory beforehand. The image must be compatible with the cluster's CPU architecture; for example, an image built for ARM generally cannot run directly on an x86_64 HPC system. On Apple Silicon, explicitly select the target platform when building an x86_64 image and check the limitations of cross-platform builds.

<a id="9-gpu"></a>
## 9. Running Python and Using GPUs

### Run a Python file from the host

File `hello.py`:

```python
import numpy as np

x = np.arange(10)
print(x.mean())
```

Run it using the image built in Section 7:

```bash
singularity exec --bind "$PWD:/workspace" --pwd /workspace \
    python.sif python hello.py
```

### GPU NVIDIA

First, on the host or a GPU-equipped compute node:

```bash
nvidia-smi
```

Then, using an image with compatible PyTorch and CUDA (such as `llm-bio.sif`):

```bash
singularity exec --nv llm-bio.sif nvidia-smi
singularity exec --nv llm-bio.sif python -c 'import torch; print(torch.__version__); print(torch.cuda.is_available()); print(torch.cuda.device_count())'
```

To verify that computation actually takes place on the GPU:

```bash
singularity exec --nv llm-bio.sif python -c 'import torch; x = torch.ones(3, device="cuda"); print(x, x.device)'
```

`--nv` provides access to NVIDIA devices and the necessary host libraries; it does not automatically install PyTorch or a compatible CUDA runtime. The host NVIDIA driver must be compatible with the CUDA version required by the image. On HPC, you must first obtain a GPU allocation from the scheduler.

### GPU usage in Docker versus SingularityCE

```bash
# Docker
docker run --rm --gpus all llm-bio:1.0 nvidia-smi

# SingularityCE
singularity exec --nv llm-bio.sif nvidia-smi
```

Note: `--nv` does not request a GPU allocation from Slurm. On a cluster, you must not bypass the restrictions on GPU devices allocated to you by the scheduler.

<a id="10-llm"></a>
## 10. Running the LLM_Bio Project

The following directory structure is a suggestion; adapt it to your actual project structure:

```text
LLM_Bio/
├── Dockerfile.llm-bio
├── SINGULARITY_GUIDE.md
├── images/
│   └── llm-bio.sif
├── projects/
│   └── example_project/
│       ├── train.py
│       └── inference.py
├── models/
├── data/
└── results/
```

From the project root:

```bash
mkdir -p images models data results
```

Assume that `images/llm-bio.sif` has been built and that `projects/example_project/train.py` exists:

```bash
singularity exec --nv \
    --bind "$PWD:/workspace" \
    --pwd /workspace \
    images/llm-bio.sif \
    python projects/example_project/train.py
```

If your code supports the `--model_path` and `--output_dir` arguments, you can run it as follows:

```bash
singularity exec --nv \
    --bind "$PWD:/workspace" \
    --pwd /workspace \
    images/llm-bio.sif \
    python projects/example_project/inference.py \
    --model_path /workspace/models/my-model \
    --output_dir /workspace/results
```

These arguments are examples and must match the `argparse` configuration of your actual program. If the image stores its Python environment or virtual environment in `/workspace`, do not bind the entire project over that path. Use `/project` instead so that the image's files are not hidden.

<a id="11-slurm"></a>
## 11. Running Jobs with Slurm

### Login nodes and compute nodes

A login node is used for tasks such as file transfers and job preparation. Computationally intensive model training takes place on a compute node. Slurm allocates CPU, GPU, RAM, and time resources, while SingularityCE provides the software environment.

### Interactive execution

Example of requesting one GPU; adapt the partition name and account options to your cluster:

```bash
srun --partition=gpu --gres=gpu:1 \
    --cpus-per-task=4 --mem=16G --time=00:30:00 \
    --pty bash
```

Once resources have been allocated:

```bash
# module load singularity  # Only if needed
nvidia-smi
singularity exec --nv ~/images/llm-bio.sif \
    python -c 'import torch; print(torch.cuda.is_available())'
exit
```

### Batch execution with sbatch

Create a file named `job.slurm` in the project root:

```bash
#!/bin/bash
#SBATCH --job-name=llm-bio
#SBATCH --partition=gpu
#SBATCH --gres=gpu:1
#SBATCH --cpus-per-task=4
#SBATCH --mem=32G
#SBATCH --time=02:00:00
#SBATCH --output=logs/%x-%j.out
#SBATCH --error=logs/%x-%j.err

set -euo pipefail

# module load singularity  # Specify the exact module name if needed

PROJECT_DIR="${SLURM_SUBMIT_DIR}"
IMAGE="${PROJECT_DIR}/images/llm-bio.sif"

srun singularity exec --nv \
    --bind "${PROJECT_DIR}:/workspace" \
    --pwd /workspace \
    "$IMAGE" \
    python projects/example_project/train.py
```

From the project root:

```bash
mkdir -p logs
sbatch job.slurm
squeue -u "$USER"
```

After receiving the job ID:

```bash
scontrol show job JOB_ID
sacct -j JOB_ID
# Cancel the job if necessary:
scancel JOB_ID
```

Replace `JOB_ID` with the actual number. The `--mem` value refers to host RAM, not VRAM. GPU type, partition, account, QoS, availability of `sacct`, and time limits depend on the cluster. For multiple GPUs or multiple nodes, coordinate the distributed training and scheduler settings separately.

<a id="12-env"></a>
## 12. Environment Variables, Cache, and Offline Execution

### Environment variables

```bash
singularity exec --env HF_HOME=/cache/hf python.sif env
```

Alternatively, use the SingularityCE-specific prefix:

```bash
export SINGULARITYENV_HF_HOME=/cache/hf
singularity exec python.sif env
unset SINGULARITYENV_HF_HOME
```

Variables prefixed with `SINGULARITYENV_` configure the environment inside the container. To reduce the influence of host environment variables, you can use `--cleanenv`. For GPU jobs, ensure that device restrictions imposed by the scheduler are preserved and explicitly pass the necessary settings.

### SingularityCE's own cache

The default cache directory is usually `$HOME/.singularity/cache`. This cache is separate from the Hugging Face model cache.

```bash
singularity cache list
# If necessary, inspect and then remove the download cache:
singularity cache clean
```

You can configure the cache and temporary build directories in an appropriate storage location:

```bash
mkdir -p "$HOME/singularity-cache" "$HOME/singularity-tmp"
export SINGULARITY_CACHEDIR="$HOME/singularity-cache"
export SINGULARITY_TMPDIR="$HOME/singularity-tmp"
```

On HPC, it is preferable to use approved scratch storage for large temporary files. Be aware of directories with quotas or automatic cleanup policies.

### Running a Hugging Face model without internet access

Download the complete model and tokenizer to the `models` directory or the HF cache beforehand. Then:

```bash
mkdir -p hf-cache
singularity exec --nv \
    --bind "$PWD:/workspace" \
    --bind "$PWD/hf-cache:/cache/hf" \
    --pwd /workspace \
    --env HF_HOME=/cache/hf \
    --env HF_HUB_OFFLINE=1 \
    --env TRANSFORMERS_OFFLINE=1 \
    images/llm-bio.sif \
    python projects/example_project/inference.py
```

Offline flags do not replace the initial download. Your code must use a local model or a complete cache, and set `local_files_only=True` in `from_pretrained` if needed. A local SIF file can run offline, but the application itself may depend on internet access.

<a id="13-sandbox"></a>
## 13. Sandbox and Image Modification

Because a SIF image is usually read-only, you cannot simply run `apt install` inside it and expect changes to persist.

For experimentation, you can create a writable sandbox:

```bash
singularity build --sandbox --fakeroot python-sandbox/ python.def
singularity shell --fakeroot --writable python-sandbox/
```

Inside the environment, for example:

```bash
python -m pip install requests
exit
```

Convert it back to SIF:

```bash
singularity build --fakeroot python-new.sif python-sandbox/
```

The success of this method depends on fakeroot configuration and permissions. For reproducible research, record dependency changes in the Dockerfile or definition file and rebuild from it. Writable overlays and `--writable-tmpfs` are also available; changes made using tmpfs do not persist after execution ends.

<a id="14-errors"></a>
## 14. Troubleshooting Common Errors

| Error or symptom | Possible cause | How to investigate |
|---|---|---|
| `command not found` | Runtime is not installed or loaded | `module avail` and `command -v` |
| `permission denied` during build | Fakeroot restrictions or file permissions | Build on an authorized machine; check the policy |
| `Read-only file system` | Attempt to modify a SIF image | Bind an output directory, rebuild, or use a sandbox |
| `No space left on device` | Temporary/cache storage or quota issue | `df -h`, `du -sh`, scratch path |
| `No such file or directory` | Path inside the container differs | Check bind mounts and `--pwd` |
| `ModuleNotFoundError` | Package is not installed inside the image | `singularity exec IMAGE python -m pip show PACKAGE` |
| `torch.cuda.is_available() == False` | GPU not allocated, missing `--nv`, or incompatible PyTorch/driver version | `nvidia-smi` and PyTorch test |
| `Exec format error` | Incompatible image architecture | Check `uname -m` and image architecture |
| Hugging Face offline error | Model/cache files are incomplete | Complete the download in an internet-connected environment |

Useful diagnostic commands:

```bash
singularity --version
singularity inspect images/llm-bio.sif
singularity inspect --environment images/llm-bio.sif
singularity exec images/llm-bio.sif which python
singularity exec images/llm-bio.sif python -m pip list
singularity --debug exec images/llm-bio.sif python --version
```

<a id="15-git"></a>
## 15. Cheat Sheet and GitHub

| Goal | Docker | SingularityCE |
|---|---|---|
| Download an image | `docker pull ubuntu:24.04` | `singularity pull ubuntu.sif docker://ubuntu:24.04` |
| Build an image | `docker build -t app .` | `singularity build --fakeroot app.sif app.def` |
| Run an application | `docker run --rm app python train.py` | `singularity exec app.sif python train.py` |
| Shell | `docker run --rm -it app bash` | `singularity shell app.sif` |
| Mount | `-v /host:/container` | `--bind /host:/container` |
| GPU | `--gpus all` | `--nv` |
| Working directory | `-w /workspace` | `--pwd /workspace` |
| Environment variable | `-e KEY=VALUE` | `--env KEY=VALUE` |
| Image information | `docker image inspect app` | `singularity inspect app.sif` |
| Delete an image | `docker image rm app` | Delete the SIF file using `rm app.sif` (after confirming it is no longer needed) |

### What should we put on GitHub?

Keep `Dockerfile`, `*.def`, `*.slurm`, `requirements.txt`, source code, and documentation under version control. Do not directly commit SIF files, models, large or clinical datasets, or access keys. Follow licensing and data protection requirements for research data.

Example `.gitignore` (adapt it to your actual project needs):

```gitignore
*.sif
*.tar
images/
models/
data/
results/
logs/
hf-cache/
.env
__pycache__/
```

To record the exact image version:

```bash
sha256sum images/llm-bio.sif > llm-bio.sif.sha256
# After transfer, use the same relative path or update the checksum file:
sha256sum -c llm-bio.sif.sha256
```

For reproducible research, record the code commit, runtime version, dependency versions, base image digest, seeds, and final image identifier. A tag alone may change in a registry. Store the SIF file in suitable storage or an institution-approved registry.

<a id="16-resources"></a>
## 16. Step-by-Step Exercises

For hands-on learning, the following sequence is recommended:

- [ ] Download `ubuntu.sif` and run `cat /etc/os-release`.
- [ ] Enter the shell and leave it with `exit`.
- [ ] Read data from the host and save output using bind mounts.
- [ ] Build `python.sif` using a definition file.
- [ ] Run a NumPy program from the host.
- [ ] Convert the project's Docker image to SIF.
- [ ] Test PyTorch and GPU access with `--nv`.
- [ ] Submit your first Slurm job and inspect its log.
- [ ] Record the image version and run a model offline.

### Summary

The four main commands you should learn:

```bash
singularity pull image.sif docker://python:3.12-slim
singularity shell image.sif
singularity exec image.sif python --version
singularity run image.sif python --version
```

For a real project, the following pattern is usually sufficient:

```bash
singularity exec --nv --bind "$PWD:/workspace" --pwd /workspace \
    images/llm-bio.sif python projects/example_project/train.py
```

Docker is used to build and test the local environment, SingularityCE to run the same environment on HPC, and Slurm to allocate resources and manage jobs.

### Official Resources (4.1 Series)

- [SingularityCE 4.1 User Guide](https://docs.sylabs.io/guides/4.1/user-guide/)
- [Quick Start](https://docs.sylabs.io/guides/4.1/user-guide/quick_start.html)
- [Build a Container](https://docs.sylabs.io/guides/4.1/user-guide/build_a_container.html)
- [Docker and OCI Compatibility](https://docs.sylabs.io/guides/4.1/user-guide/singularity_and_docker.html)
- [Bind Paths and Mounts](https://docs.sylabs.io/guides/4.1/user-guide/bind_paths_and_mounts.html)
- [GPU Support](https://docs.sylabs.io/guides/4.1/user-guide/gpu.html)
- [Environment and Metadata](https://docs.sylabs.io/guides/4.1/user-guide/environment_and_metadata.html)
- [Build Environment and Cache](https://docs.sylabs.io/guides/4.1/user-guide/build_env.html)
- [Installation](https://docs.sylabs.io/guides/4.1/admin-guide/installation.html)
- [SingularityCE 4.1.5 Release](https://github.com/sylabs/singularity/releases/tag/v4.1.5)
- [Slurm sbatch](https://slurm.schedmd.com/sbatch.html)
- [Slurm srun](https://slurm.schedmd.com/srun.html)

> **Limitation:** These examples are educational and have not been executed on your actual cluster. Adapt module names, partitions, storage paths, fakeroot permissions, and GPU settings to your HPC documentation.

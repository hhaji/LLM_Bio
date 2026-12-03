# آموزش Singularity و Apptainer از صفر

**راهنمای عملی برای Python، یادگیری ماشین، LLM و کلاسترهای HPC/Slurm**

این راهنما برای کسی نوشته شده است که با Singularity آشنا نیست، ولی ممکن است قبلاً از Docker استفاده کرده باشد. همه مثال‌ها برای محیط Linux هستند. در مثال‌های اصلی از دستور `apptainer` استفاده می‌کنیم؛ اگر روی کلاستر شما SingularityCE نصب شده است، در بیشتر مثال‌ها می‌توانید آن را با `singularity` جایگزین کنید. تفاوت نسخه‌ها و سیاست‌های کلاستر را در نظر بگیرید.

## فهرست مطالب

1. [مفاهیم اصلی](#1-concepts)
2. [تفاوت با Docker](#2-docker)
3. [نصب و بررسی اولیه](#3-install)
4. [اولین Image و Container](#4-first)
5. [دستورات run، exec و shell](#5-commands)
6. [دسترسی به فایل‌ها و پوشه‌ها](#6-bind)
7. [ساخت Image با Definition File](#7-build)
8. [تبدیل Docker Image به SIF](#8-convert)
9. [اجرای Python و GPU](#9-gpu)
10. [اجرای پروژه LLM](#10-llm)
11. [اجرای برنامه روی Slurm](#11-slurm)
12. [محیط، Cache و اجرای آفلاین](#12-env)
13. [Sandbox و تغییر Image](#13-sandbox)
14. [رفع خطاهای رایج](#14-errors)
15. [دستورات معادل و GitHub](#15-git)
16. [تمرین و منابع](#16-resources)

<a id="1-concepts"></a>
## ۱. مفاهیم اصلی

فرض کنید برنامه شما به Ubuntu، Python، PyTorch و چند کتابخانه دیگر نیاز دارد. به جای نصب مجدد آن‌ها روی هر کامپیوتر، یک محیط قابل حمل ایجاد می‌کنیم.

| اصطلاح | مفهوم | مثال |
|---|---|---|
| Host | سیستم واقعی که برنامه روی آن اجرا می‌شود | Linux workstation یا HPC node |
| Image | فایل یا مجموعه فایل‌های حاوی محیط نرم‌افزاری | `llm-bio.sif` |
| Container | محیط اجرایی ایجادشده از Image | اجرای `python train.py` داخل محیط |
| Runtime | نرم‌افزاری که محیط را اجرا می‌کند | Apptainer یا SingularityCE |
| Definition File | دستورالعمل ساخت Image | `python.def` |
| Bind mount | اتصال پوشه میزبان به مسیر داخل Container | `/data:/workspace/data` |
| SIF | فرمت معمول Image در Singularity/Apptainer | Singularity Image Format |

```mermaid
flowchart TD
    A[Definition file or Docker image] -->|build / pull| B[Image: llm-bio.sif]
    B -->|exec / run / shell| C[Running container]
    D[Host project and data] -->|bind mount| C
    C --> E[Python / PyTorch / LLM]
    F[Host Linux kernel and GPU driver] --> C
```

**Image و Container یکی نیستند.** فایل SIF می‌تواند بدون اجرای هیچ برنامه‌ای روی دیسک باقی بماند. وقتی دستور `exec` یا `run` را اجرا می‌کنیم، محیط اجرایی ایجاد می‌شود. بعد از پایان برنامه، Image باقی می‌ماند. در حالت معمول، SIF فشرده و فقط‌خواندنی است.

Container ماشین مجازی کامل نیست: هسته Linux میزبان را استفاده می‌کند و لازم نیست یک سیستم‌عامل مستقل را boot کند.

### SingularityCE یا Apptainer؟

Singularity نام اولیه این فناوری است. Apptainer و SingularityCE دو پروژه مرتبط هستند که جداگانه توسعه می‌یابند؛ هر دو از SIF و بسیاری از دستورات مشابه پشتیبانی می‌کنند. برای استفاده روی HPC، همان برنامه و نسخه‌ای را انتخاب کنید که مدیر کلاستر پشتیبانی می‌کند.

<a id="2-docker"></a>
## ۲. تفاوت با Docker

| ویژگی | Docker | SingularityCE / Apptainer (حالت معمول SIF) |
|---|---|---|
| فایل ساخت | `Dockerfile` | `*.def` یا تبدیل Docker Image |
| Image | لایه‌های OCI | معمولاً یک فایل `.sif` |
| اجرا | `docker run` | `apptainer exec` / `run` |
| Daemon | معمولاً Docker daemon | نیاز ندارد |
| کاربر هنگام اجرا | بر اساس تنظیمات Image و runtime | معمولاً همان UID/GID کاربر میزبان |
| فایل‌سیستم Image | لایه writable برای Container | SIF فقط‌خواندنی |
| پوشه‌های میزبان | معمولاً با `-v` | تعدادی bind پیش‌فرض + `--bind` |
| GPU NVIDIA | `--gpus all` | `--nv` |
| HPC | نیازمند پشتیبانی و تنظیم کلاستر | مناسب برای محیط‌های اشتراکی |

نکته: Docker نیز می‌تواند rootless باشد. Apptainer نیز ممکن است برای **ساخت** Image به fakeroot یا دسترسی مدیریتی نیاز داشته باشد؛ اجرا و ساخت دو عملیات متفاوت هستند.

<a id="3-install"></a>
## ۳. نصب و بررسی اولیه

### روی HPC

ابتدا بررسی کنید که نرم‌افزار از قبل نصب شده است یا خیر:

```bash
command -v apptainer
command -v singularity
apptainer --version
# یا، اگر SingularityCE نصب است:
singularity --version
```

اگر کلاستر از Environment Modules استفاده می‌کند:

```bash
module avail apptainer
module avail singularity
# فقط یکی را بسته به نتیجه و مستندات کلاستر load کنید:
module load apptainer
# module load singularity
```

نام ماژول ممکن است شامل نسخه باشد. اگر ماژول وجود ندارد، از مدیر HPC سؤال کنید؛ نصب با `sudo` روی login node معمولاً مجاز نیست.

### روی Linux شخصی

برای Ubuntu، یکی از روش‌های نصب Apptainer استفاده از بسته PPA است (در صورت پشتیبانی از نسخه Ubuntu شما):

```bash
sudo apt update
sudo apt install -y software-properties-common
sudo add-apt-repository ppa:apptainer/ppa
sudo apt update
sudo apt install -y apptainer
apptainer --version
```

برای SingularityCE یا سایر توزیع‌ها، روش نصب رسمی را دنبال کنید. روی macOS و Windows معمولاً به محیط Linux مجازی یا WSL2 نیاز دارید؛ قابلیت GPU در این محیط‌ها شرایط متفاوتی دارد.

<a id="4-first"></a>
## ۴. اولین Image و Container

یک پوشه آزمایشی بسازید:

```bash
mkdir -p ~/apptainer-demo
cd ~/apptainer-demo
```

یک Ubuntu Image از Docker Hub دریافت کنید:

```bash
apptainer pull ubuntu.sif docker://ubuntu:24.04
ls -lh ubuntu.sif
```

این دستور Ubuntu را روی سیستم میزبان نصب نمی‌کند؛ یک Image محلی می‌سازد. اکنون یک دستور داخل آن اجرا کنید:

```bash
apptainer exec ubuntu.sif cat /etc/os-release
```

برای مشاهده نسخه سیستم میزبان، همان دستور را خارج از Container اجرا کنید:

```bash
cat /etc/os-release
```

می‌توانید یک Image را بدون مرحله pull جداگانه نیز اجرا کنید:

```bash
apptainer exec docker://ubuntu:24.04 cat /etc/os-release
```

در این حالت runtime دریافت و آماده‌سازی Image را انجام می‌دهد؛ برای اجرای تکراری یا آفلاین، استفاده از فایل SIF محلی مناسب‌تر است.

<a id="5-commands"></a>
## ۵. تفاوت `exec`، `shell` و `run`

### exec: اجرای یک دستور مشخص

```bash
apptainer exec ubuntu.sif echo 'Hello from container'
apptainer exec ubuntu.sif ls /usr/bin
```

ساختار:

```text
apptainer exec [OPTIONS] IMAGE COMMAND [ARGUMENTS]
```

برای پروژه‌های Python، معمولاً از `exec` استفاده می‌کنیم.

### shell: ورود تعاملی به محیط

```bash
apptainer shell ubuntu.sif
```

اکنون می‌توانید در shell داخل محیط دستور اجرا کنید:

```bash
whoami
pwd
cat /etc/os-release
exit
```

`exit` از shell خارج می‌شود، اما فایل Image را پاک نمی‌کند.

### run: اجرای برنامه پیش‌فرض Image

```bash
apptainer run ubuntu.sif
```

`run` رفتار پیش‌فرض تعریف‌شده در runscript Image را اجرا می‌کند. در Imageهای تبدیل‌شده از Docker، این رفتار معمولاً از `ENTRYPOINT` و `CMD` به دست می‌آید، ولی برای اطمینان باید runscript را بررسی کرد:

```bash
apptainer inspect --runscript ubuntu.sif
```

### آیا باید Container را مانند Docker زنده نگه داریم؟

خیر. برای یک محاسبه علمی معمولاً یک `exec` کافی است. پس از پایان آن، می‌توانید دوباره از همان SIF استفاده کنید. Apptainer از instanceهای طولانی‌مدت هم پشتیبانی می‌کند، اما برای training معمولی ضروری نیست.

<a id="6-bind"></a>
## ۶. دسترسی به فایل‌ها و پوشه‌ها (Bind Mount)

فایل‌های Python، داده‌ها، مدل‌ها و خروجی‌ها بهتر است خارج از SIF ذخیره شوند. بدین ترتیب بدون ساخت مجدد Image می‌توانید کد را تغییر دهید.

```bash
mkdir -p data results
printf 'Hello\n' > data/input.txt
apptainer exec --bind "$PWD/data:/data:ro" ubuntu.sif cat /data/input.txt
```

ساختار:

```text
--bind HOST_PATH:CONTAINER_PATH[:ro|rw]
```

- `ro`: فقط خواندن.
- `rw`: خواندن و نوشتن (حالت پیش‌فرض، در صورت داشتن مجوز میزبان).

مثال چند پوشه:

```bash
apptainer exec \
    --bind "$PWD/data:/data:ro" \
    --bind "$PWD/results:/results:rw" \
    ubuntu.sif bash -c 'cat /data/input.txt > /results/output.txt'

cat results/output.txt
```

فایل خروجی روی Host باقی می‌ماند. کاربر همچنان باید در مسیر میزبان مجوز نوشتن داشته باشد. Mount کردن یک پوشه روی مسیری در Container می‌تواند محتوای اصلی آن مسیر را موقتاً بپوشاند.

به طور پیش‌فرض معمولاً home و پوشه جاری در دسترس هستند، اما این رفتار به نسخه و پیکربندی کلاستر بستگی دارد. برای اسکریپت‌های قابل تکرار از bind و `--pwd` صریح استفاده کنید.

<a id="7-build"></a>
## ۷. ساخت Image با Definition File

یک فایل با نام `python.def` ایجاد کنید:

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

| بخش | کارکرد |
|---|---|
| `Bootstrap` / `From` | انتخاب Image پایه |
| `%post` | نصب نرم‌افزار هنگام build |
| `%environment` | تنظیم متغیرها هنگام اجرا |
| `%runscript` | رفتار پیش‌فرض دستور run |
| `%test` | بررسی محیط در زمان ساخت یا تست جداگانه |
| `%labels` | اطلاعات توصیفی Image |
| `%files` | در صورت نیاز، کپی فایل از Host به Image هنگام build |

ساخت Image:

```bash
apptainer build --fakeroot python.sif python.def
```

اگر fakeroot روی سیستم شما پیکربندی نشده باشد، روی Linux شخصی با مجوز مدیریتی می‌توان از `sudo apptainer build python.sif python.def` استفاده کرد. روی HPC از روش مورد تأیید مدیر کلاستر استفاده کنید یا Image را در ماشین دیگری بسازید.

تست:

```bash
apptainer test python.sif
apptainer exec python.sif python --version
apptainer exec python.sif python -c 'import numpy as np; print(np.arange(5))'
apptainer run python.sif --version
```

### آیا باید برای هر تغییر کد دوباره Image بسازیم؟

خیر. وقتی کتابخانه یا محیط نرم‌افزاری تغییر می‌کند، Image را rebuild کنید. وقتی فقط `train.py` تغییر کرده است، کافی است نسخه جدید کد را از طریق bind mount اجرا کنید.

<a id="8-convert"></a>
## ۸. تبدیل Docker Image به SIF

اگر از قبل `Dockerfile.llm-bio` دارید، نیازی نیست حتماً یک فایل `.def` دیگر نگهداری کنید.

### روش A: Image موجود در Docker Registry

```bash
apptainer pull python.sif docker://python:3.12-slim
# یا:
apptainer build python.sif docker://python:3.12-slim
```

این دو دستور را به عنوان دو گزینه جایگزین در نظر بگیرید، نه دو مرحله ضروری.

### روش B: Docker Image محلی

روی ماشین Linux که Docker و Apptainer هر دو نصب شده‌اند:

```bash
docker build -f Dockerfile.llm-bio -t llm-bio:1.0 .
apptainer build llm-bio.sif docker-daemon:llm-bio:1.0
```

دسترسی به Docker daemon لازم است. اگر این روش به دلیل مجوز یا پیکربندی کار نکرد، روش archive را امتحان کنید.

### روش C: انتقال Docker Image به صورت TAR

```bash
docker save -o llm-bio.tar llm-bio:1.0
apptainer build llm-bio.sif docker-archive:llm-bio.tar
```

فایل TAR برای انتقال OCI/Docker image است، نه فایل SIF نهایی. لازم نیست هر دو فایل بزرگ را برای همیشه نگهداری کنید.

### روش پیشنهادی برای HPC

```mermaid
flowchart LR
    A[Dockerfile.llm-bio] --> B[Docker image]
    B --> C[Local Docker testing]
    B --> D[SIF conversion]
    D --> E[Transfer to HPC]
    E --> F[Apptainer + Slurm]
```

```bash
# نام کاربری، آدرس و مسیر را جایگزین کنید
rsync -avP llm-bio.sif USER@HPC_HOST:~/images/
```

پوشه مقصد را از قبل بسازید. Image باید با معماری CPU کلاستر سازگار باشد؛ مثلاً Image ساخته‌شده برای ARM روی HPC با CPU x86_64 معمولاً قابل اجرای مستقیم نیست. روی Apple Silicon برای ساخت Image مناسب x86_64 باید platform هدف را صریح انتخاب کنید و محدودیت‌های cross-build را بررسی کنید.

<a id="9-gpu"></a>
## ۹. اجرای Python و GPU

### اجرای فایل Python از Host

فایل `hello.py`:

```python
import numpy as np

x = np.arange(10)
print(x.mean())
```

اجرا با Image ساخته‌شده در بخش ۷:

```bash
apptainer exec --bind "$PWD:/workspace" --pwd /workspace \
    python.sif python hello.py
```

### GPU NVIDIA

ابتدا روی Host یا compute node دارای GPU:

```bash
nvidia-smi
```

سپس با Image دارای PyTorch و CUDA مناسب (مثل `llm-bio.sif`):

```bash
apptainer exec --nv llm-bio.sif nvidia-smi
apptainer exec --nv llm-bio.sif python -c 'import torch; print(torch.__version__); print(torch.cuda.is_available()); print(torch.cuda.device_count())'
```

برای اطمینان از انجام واقعی محاسبه روی GPU:

```bash
apptainer exec --nv llm-bio.sif python -c 'import torch; x = torch.ones(3, device="cuda"); print(x, x.device)'
```

`--nv` دسترسی به دستگاه‌های NVIDIA و کتابخانه‌های لازم میزبان را فراهم می‌کند؛ PyTorch یا CUDA runtime مناسب را به صورت خودکار نصب نمی‌کند. درایور NVIDIA روی Host باید با CUDA موردنیاز Image سازگار باشد. در HPC باید GPU را ابتدا از scheduler دریافت کنید.

### تفاوت GPU در Docker و Apptainer

```bash
# Docker
docker run --rm --gpus all llm-bio:1.0 nvidia-smi

# Apptainer
apptainer exec --nv llm-bio.sif nvidia-smi
```

نکته: `--nv` درخواست تخصیص GPU از Slurm نیست. همچنین روی کلاستر نباید محدودیت GPUهایی را که scheduler به شما اختصاص داده است دور بزنید.

<a id="10-llm"></a>
## ۱۰. اجرای پروژه LLM_Bio

ساختار نمونه زیر پیشنهادی است؛ با ساختار واقعی پروژه خود تطبیق دهید:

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

از ریشه پروژه:

```bash
mkdir -p images models data results
```

فرض کنید `images/llm-bio.sif` ساخته شده و `projects/example_project/train.py` وجود دارد:

```bash
apptainer exec --nv \
    --bind "$PWD:/workspace" \
    --pwd /workspace \
    images/llm-bio.sif \
    python projects/example_project/train.py
```

اگر کد شما از آرگومان‌های `--model_path` و `--output_dir` پشتیبانی می‌کند، می‌توانید مثلاً این‌گونه اجرا کنید:

```bash
apptainer exec --nv \
    --bind "$PWD:/workspace" \
    --pwd /workspace \
    images/llm-bio.sif \
    python projects/example_project/inference.py \
    --model_path /workspace/models/my-model \
    --output_dir /workspace/results
```

این آرگومان‌ها نمونه هستند و باید با `argparse` برنامه واقعی شما تطبیق داده شوند. اگر Image محیط Python یا venv خود را در `/workspace` نگهداری می‌کند، کل پروژه را روی آن مسیر bind نکنید؛ به‌جای آن از `/project` استفاده کنید تا فایل‌های Image پنهان نشوند.

<a id="11-slurm"></a>
## ۱۱. اجرای برنامه روی Slurm

### Login node و Compute node

Login node برای کارهایی مثل انتقال فایل و آماده‌سازی job است. آموزش سنگین مدل روی compute node انجام می‌شود. Slurm منابع CPU، GPU، RAM و زمان را تخصیص می‌دهد و Apptainer محیط نرم‌افزاری را فراهم می‌کند.

### اجرای تعاملی

نمونه درخواست یک GPU؛ نام partition و گزینه‌های account را مطابق کلاستر تغییر دهید:

```bash
srun --partition=gpu --gres=gpu:1 \
    --cpus-per-task=4 --mem=16G --time=00:30:00 \
    --pty bash
```

پس از تخصیص منابع:

```bash
module load apptainer
nvidia-smi
apptainer exec --nv ~/images/llm-bio.sif \
    python -c 'import torch; print(torch.cuda.is_available())'
exit
```

### اجرای batch با sbatch

فایل `job.slurm` در ریشه پروژه:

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

module load apptainer  # اگر ماژول لازم نیست، این خط را حذف کنید

PROJECT_DIR="${SLURM_SUBMIT_DIR}"
IMAGE="${PROJECT_DIR}/images/llm-bio.sif"

srun apptainer exec --nv \
    --bind "${PROJECT_DIR}:/workspace" \
    --pwd /workspace \
    "$IMAGE" \
    python projects/example_project/train.py
```

از ریشه پروژه:

```bash
mkdir -p logs
sbatch job.slurm
squeue -u "$USER"
```

پس از دریافت Job ID:

```bash
scontrol show job JOB_ID
sacct -j JOB_ID
# لغو job در صورت نیاز:
scancel JOB_ID
```

`JOB_ID` را با عدد واقعی عوض کنید. مقدار `--mem` مربوط به RAM میزبان است، نه VRAM. نوع GPU، partition، account، QoS، وجود `sacct` و سقف زمان به کلاستر وابسته‌اند. برای چند GPU یا چند node باید تنظیمات distributed training و scheduler را جداگانه هماهنگ کنید.

<a id="12-env"></a>
## ۱۲. متغیرهای محیطی، Cache و اجرای آفلاین

### متغیرهای محیطی

```bash
apptainer exec --env HF_HOME=/cache/hf python.sif env
```

یا با prefix مخصوص Apptainer:

```bash
export APPTAINERENV_HF_HOME=/cache/hf
apptainer exec python.sif env
unset APPTAINERENV_HF_HOME
```

در SingularityCE معمولاً prefix متناظر `SINGULARITYENV_` است. برای کاهش تأثیر متغیرهای Host می‌توانید از `--cleanenv` استفاده کنید؛ در jobهای GPU مطمئن شوید محدودیت دستگاه اختصاص‌یافته توسط scheduler حفظ شود و تنظیمات لازم را صریح منتقل کنید.

### Cache خود Apptainer

```bash
apptainer cache list
# در صورت نیاز و پس از بررسی، حذف cache دانلودها:
apptainer cache clean
```

می‌توانید مسیر cache و فایل‌های موقت build را در فضای مناسب تنظیم کنید:

```bash
mkdir -p "$HOME/apptainer-cache" "$HOME/apptainer-tmp"
export APPTAINER_CACHEDIR="$HOME/apptainer-cache"
export APPTAINER_TMPDIR="$HOME/apptainer-tmp"
```

روی HPC بهتر است از scratch تأییدشده برای فایل‌های موقت حجیم استفاده کنید. از مسیرهایی که quota یا پاک‌سازی خودکار دارند آگاه باشید.

### اجرای مدل Hugging Face بدون اینترنت

مدل و tokenizer را از قبل در پوشه `models` یا HF cache دانلود و کامل کنید. سپس:

```bash
mkdir -p hf-cache
apptainer exec --nv \
    --bind "$PWD:/workspace" \
    --bind "$PWD/hf-cache:/cache/hf" \
    --pwd /workspace \
    --env HF_HOME=/cache/hf \
    --env HF_HUB_OFFLINE=1 \
    --env TRANSFORMERS_OFFLINE=1 \
    images/llm-bio.sif \
    python projects/example_project/inference.py
```

فلگ‌های offline جایگزین دانلود اولیه نیستند. کد باید مدل محلی یا cache کامل را استفاده کند و برای `from_pretrained` در صورت نیاز `local_files_only=True` تنظیم شود. فایل SIF محلی می‌تواند آفلاین اجرا شود، ولی خود برنامه ممکن است به اینترنت وابسته باشد.

<a id="13-sandbox"></a>
## ۱۳. Sandbox و تغییر Image

چون SIF معمولاً فقط‌خواندنی است، نمی‌توان به شکل عادی داخل آن `apt install` کرد و انتظار داشت تغییر دائمی باشد.

برای آزمایش می‌توانید یک sandbox قابل نوشتن بسازید:

```bash
apptainer build --sandbox --fakeroot python-sandbox/ python.def
apptainer shell --fakeroot --writable python-sandbox/
```

داخل محیط، مثلاً:

```bash
python -m pip install requests
exit
```

تبدیل به SIF:

```bash
apptainer build --fakeroot python-new.sif python-sandbox/
```

موفقیت این روش به تنظیم fakeroot و مجوزها بستگی دارد. برای کار پژوهشی قابل تکرار، تغییر وابستگی‌ها را در Dockerfile یا Definition File ثبت کنید و از آن rebuild بگیرید. گزینه‌های writable overlay و `--writable-tmpfs` هم وجود دارند؛ تغییرات tmpfs پس از پایان اجرا باقی نمی‌مانند.

<a id="14-errors"></a>
## ۱۴. رفع خطاهای رایج

| خطا یا علامت | علت احتمالی | راه بررسی |
|---|---|---|
| `command not found` | Runtime نصب یا load نشده است | `module avail` و `command -v` |
| `permission denied` هنگام build | محدودیت fakeroot یا مجوز فایل | ساخت روی ماشین مجاز، بررسی policy |
| `Read-only file system` | تلاش برای تغییر SIF | bind خروجی، rebuild یا sandbox |
| `No space left on device` | فضای tmp/cache یا quota | `df -h`، `du -sh`، مسیر scratch |
| `No such file or directory` | مسیر داخل Container متفاوت است | بررسی bind و `--pwd` |
| `ModuleNotFoundError` | پکیج داخل Image نصب نیست | `apptainer exec IMAGE python -m pip show PACKAGE` |
| `torch.cuda.is_available() == False` | GPU تخصیص نیافته، `--nv` جا افتاده یا نسخه PyTorch/driver نامناسب است | `nvidia-smi` و تست PyTorch |
| `Exec format error` | معماری Image ناسازگار است | بررسی `uname -m` و معماری Image |
| Hugging Face offline error | فایل‌های مدل/cache ناقص هستند | دانلود کامل در محیط دارای اینترنت |

دستورات مفید برای تشخیص خطا:

```bash
apptainer --version
apptainer inspect images/llm-bio.sif
apptainer inspect --environment images/llm-bio.sif
apptainer exec images/llm-bio.sif which python
apptainer exec images/llm-bio.sif python -m pip list
apptainer --debug exec images/llm-bio.sif python --version
```

<a id="15-git"></a>
## ۱۵. Cheat Sheet و GitHub

| هدف | Docker | Apptainer |
|---|---|---|
| دانلود Image | `docker pull ubuntu:24.04` | `apptainer pull ubuntu.sif docker://ubuntu:24.04` |
| ساخت Image | `docker build -t app .` | `apptainer build --fakeroot app.sif app.def` |
| اجرای برنامه | `docker run --rm app python train.py` | `apptainer exec app.sif python train.py` |
| Shell | `docker run --rm -it app bash` | `apptainer shell app.sif` |
| Mount | `-v /host:/container` | `--bind /host:/container` |
| GPU | `--gpus all` | `--nv` |
| مسیر کاری | `-w /workspace` | `--pwd /workspace` |
| متغیر محیطی | `-e KEY=VALUE` | `--env KEY=VALUE` |
| اطلاعات Image | `docker image inspect app` | `apptainer inspect app.sif` |
| حذف Image | `docker image rm app` | حذف فایل SIF با `rm app.sif` (پس از اطمینان) |

### چه چیزهایی را در GitHub قرار دهیم؟

فایل‌های `Dockerfile`، `*.def`، `*.slurm`، `requirements.txt`، کد و مستندات را version control کنید. فایل SIF، مدل‌ها، داده‌های حجیم یا داده‌های بالینی و کلیدهای دسترسی را مستقیماً commit نکنید. برای داده‌های پژوهشی، مجوز و الزامات حفاظت داده را رعایت کنید.

نمونه `.gitignore` (با نیاز واقعی پروژه هماهنگ کنید):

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

برای ثبت نسخه دقیق Image:

```bash
sha256sum images/llm-bio.sif > llm-bio.sif.sha256
# پس از انتقال، از همان مسیر نسبی یا با اصلاح فایل checksum:
sha256sum -c llm-bio.sif.sha256
```

برای پژوهش قابل بازتولید، commit کد، نسخه runtime، نسخه وابستگی‌ها، digest Image پایه، seedها و شناسه Image نهایی را ثبت کنید. Tag به تنهایی ممکن است در registry تغییر کند. فایل SIF را در فضای ذخیره‌سازی مناسب یا registry مورد تأیید سازمان نگهداری کنید.

<a id="16-resources"></a>
## ۱۶. تمرین مرحله‌ای

برای یادگیری عملی، این ترتیب پیشنهاد می‌شود:

- [ ] دریافت `ubuntu.sif` و اجرای `cat /etc/os-release`.
- [ ] ورود به shell و خروج با `exit`.
- [ ] خواندن داده از Host و ذخیره خروجی با bind.
- [ ] ساخت `python.sif` با Definition File.
- [ ] اجرای یک برنامه NumPy از Host.
- [ ] تبدیل Docker Image پروژه به SIF.
- [ ] بررسی PyTorch و GPU با `--nv`.
- [ ] ارسال اولین Slurm job و بررسی log.
- [ ] ثبت نسخه Image و اجرای مدل به صورت آفلاین.

### جمع‌بندی

چهار دستور اصلی که باید یاد بگیرید:

```bash
apptainer pull image.sif docker://python:3.12-slim
apptainer shell image.sif
apptainer exec image.sif python --version
apptainer run image.sif --version
```

برای اجرای پروژه واقعی، معمولاً همین الگو کافی است:

```bash
apptainer exec --nv --bind "$PWD:/workspace" --pwd /workspace \
    images/llm-bio.sif python projects/example_project/train.py
```

Docker برای ساخت و تست محیط محلی، Apptainer برای اجرای همان محیط روی HPC، و Slurm برای تخصیص منابع و مدیریت job استفاده می‌شود.

### منابع رسمی

- [SingularityCE Quick Start](https://docs.sylabs.io/guides/main/user-guide/quick_start.html)
- [SingularityCE User Guide](https://docs.sylabs.io/guides/latest/user-guide/)
- [SingularityCE Build a Container](https://docs.sylabs.io/guides/main/user-guide/build_a_container.html)
- [Apptainer Quick Start](https://apptainer.org/docs/user/main/quick_start.html)
- [Apptainer Installation](https://apptainer.org/docs/admin/main/installation.html)
- [Apptainer Build a Container](https://apptainer.org/docs/user/main/build_a_container.html)
- [Apptainer Bind Paths and Mounts](https://apptainer.org/docs/user/main/bind_paths_and_mounts.html)
- [Apptainer GPU Support](https://apptainer.org/docs/user/main/gpu.html)
- [Slurm sbatch](https://slurm.schedmd.com/sbatch.html)
- [Slurm srun](https://slurm.schedmd.com/srun.html)

> **محدودیت:** مثال‌ها آموزشی هستند و روی کلاستر واقعی شما اجرا نشده‌اند. نام ماژول، partition، مسیر ذخیره‌سازی، نسخه runtime و تنظیمات GPU را با مستندات HPC خود تطبیق دهید.

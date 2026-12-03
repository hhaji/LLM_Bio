# آموزش SingularityCE 4.1.5 از صفر

**راهنمای عملی برای Python، یادگیری ماشین، LLM و کلاسترهای HPC/Slurm**

این راهنما برای کسی نوشته شده است که با Singularity آشنا نیست، ولی ممکن است قبلاً از Docker استفاده کرده باشد. همه مثال‌ها برای محیط Linux هستند. نسخه نصب‌شده روی سیستم شما `singularity-ce version 4.1.5` است. تمام مثال‌ها از دستور `singularity` و حالت اجرایی پیش‌فرض Native استفاده می‌کنند و با مستندات سری 4.1 تنظیم شده‌اند. برای شروع نیازی به نصب مجدد ندارید.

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
| Runtime | نرم‌افزاری که محیط را اجرا می‌کند | SingularityCE |
| Definition File | دستورالعمل ساخت Image | `python.def` |
| Bind mount | اتصال پوشه میزبان به مسیر داخل Container | `/data:/workspace/data` |
| SIF | فرمت معمول Image در SingularityCE | Singularity Image Format |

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

### SingularityCE و Apptainer چه تفاوتی دارند؟

این دو پروژه از ریشه مشترک Singularity توسعه یافته‌اند، ولی انتشار و مستندات جداگانه دارند. نسخه نصب‌شده روی سیستم شما SingularityCE 4.1.5 است؛ بنابراین در این راهنما از دستور `singularity` استفاده می‌کنیم، نه `apptainer`.

<a id="2-docker"></a>
## ۲. تفاوت با Docker

| ویژگی | Docker | SingularityCE 4.1.5 (حالت معمول SIF) |
|---|---|---|
| فایل ساخت | `Dockerfile` | `*.def` یا تبدیل Docker Image |
| Image | لایه‌های OCI | معمولاً یک فایل `.sif` |
| اجرا | `docker run` | `singularity exec` / `run` |
| Daemon | معمولاً Docker daemon | نیاز ندارد |
| کاربر هنگام اجرا | بر اساس تنظیمات Image و runtime | معمولاً همان UID/GID کاربر میزبان |
| فایل‌سیستم Image | لایه writable برای Container | SIF فقط‌خواندنی |
| پوشه‌های میزبان | معمولاً با `-v` | تعدادی bind پیش‌فرض + `--bind` |
| GPU NVIDIA | `--gpus all` | `--nv` |
| HPC | نیازمند پشتیبانی و تنظیم کلاستر | مناسب برای محیط‌های اشتراکی |

نکته: Docker نیز می‌تواند rootless باشد. SingularityCE نیز ممکن است برای **ساخت** Image به fakeroot یا دسترسی مدیریتی نیاز داشته باشد؛ اجرا و ساخت دو عملیات متفاوت هستند.

<a id="3-install"></a>
## ۳. نصب و بررسی اولیه

### بررسی نسخه نصب‌شده

```bash
command -v singularity
singularity --version
```

خروجی سیستم شما:

```text
singularity-ce version 4.1.5
```

بنابراین SingularityCE نصب است و می‌توانید مستقیماً به بخش ۴ بروید. برای دیدن راهنمای همین نسخه:

```bash
singularity --help
singularity exec --help
singularity build --help
```

### روی HPC

اگر در یک shell یا compute node دیگر دستور در دسترس نبود و کلاستر از Environment Modules استفاده می‌کند:

```bash
module avail singularity
# تنها اگر ماژول موجود است و لازم است:
module load singularity
singularity --version
```

نام دقیق ماژول ممکن است نسخه‌دار باشد (مثلاً `singularity/4.1.5`). آن را از خروجی `module avail` انتخاب کنید. اگر دستور در دسترس است، نیازی به `module load` نیست. نصب با `sudo` روی login node معمولاً مجاز نیست.

### نصب روی Linux شخصی (فقط در صورت نیاز)

برای نصب روی یک ماشین دیگر، بسته مناسب توزیع و معماری خود را از [صفحه انتشار 4.1.5](https://github.com/sylabs/singularity/releases/tag/v4.1.5) دریافت کنید. پیش از نصب، checksum منتشرشده را بررسی کنید. اگر بسته مناسب موجود نیست از [راهنمای نصب سری 4.1](https://docs.sylabs.io/guides/4.1/admin-guide/installation.html) برای ساخت از source استفاده کنید. در نصب جدید، وضعیت پشتیبانی و به‌روزرسانی‌های امنیتی را نیز بررسی کنید؛ نسخه 4.1.5 در این راهنما برای هماهنگی با سیستم موجود انتخاب شده است.

<a id="4-first"></a>
## ۴. اولین Image و Container

یک پوشه آزمایشی بسازید:

```bash
mkdir -p ~/singularity-demo
cd ~/singularity-demo
```

یک Ubuntu Image از Docker Hub دریافت کنید:

```bash
singularity pull ubuntu.sif docker://ubuntu:24.04
ls -lh ubuntu.sif
```

این دستور Ubuntu را روی سیستم میزبان نصب نمی‌کند؛ یک Image محلی می‌سازد. اکنون یک دستور داخل آن اجرا کنید:

```bash
singularity exec ubuntu.sif cat /etc/os-release
```

برای مشاهده نسخه سیستم میزبان، همان دستور را خارج از Container اجرا کنید:

```bash
cat /etc/os-release
```

می‌توانید یک Image را بدون مرحله pull جداگانه نیز اجرا کنید:

```bash
singularity exec docker://ubuntu:24.04 cat /etc/os-release
```

در این حالت runtime دریافت و آماده‌سازی Image را انجام می‌دهد؛ برای اجرای تکراری یا آفلاین، استفاده از فایل SIF محلی مناسب‌تر است.

<a id="5-commands"></a>
## ۵. تفاوت `exec`، `shell` و `run`

### exec: اجرای یک دستور مشخص

```bash
singularity exec ubuntu.sif echo 'Hello from container'
singularity exec ubuntu.sif ls /usr/bin
```

ساختار:

```text
singularity exec [OPTIONS] IMAGE COMMAND [ARGUMENTS]
```

برای پروژه‌های Python، معمولاً از `exec` استفاده می‌کنیم.

### shell: ورود تعاملی به محیط

```bash
singularity shell ubuntu.sif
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
singularity run ubuntu.sif
```

`run` رفتار پیش‌فرض تعریف‌شده در runscript Image را اجرا می‌کند. در Imageهای تبدیل‌شده از Docker، این رفتار معمولاً از `ENTRYPOINT` و `CMD` به دست می‌آید، ولی برای اطمینان باید runscript را بررسی کرد:

```bash
singularity inspect --runscript ubuntu.sif
```

### آیا باید Container را مانند Docker زنده نگه داریم؟

خیر. برای یک محاسبه علمی معمولاً یک `exec` کافی است. پس از پایان آن، می‌توانید دوباره از همان SIF استفاده کنید. SingularityCE از instanceهای طولانی‌مدت هم پشتیبانی می‌کند، اما برای training معمولی ضروری نیست.

<a id="6-bind"></a>
## ۶. دسترسی به فایل‌ها و پوشه‌ها (Bind Mount)

فایل‌های Python، داده‌ها، مدل‌ها و خروجی‌ها بهتر است خارج از SIF ذخیره شوند. بدین ترتیب بدون ساخت مجدد Image می‌توانید کد را تغییر دهید.

```bash
mkdir -p data results
printf 'Hello\n' > data/input.txt
singularity exec --bind "$PWD/data:/data:ro" ubuntu.sif cat /data/input.txt
```

ساختار:

```text
--bind HOST_PATH:CONTAINER_PATH[:ro|rw]
```

- `ro`: فقط خواندن.
- `rw`: خواندن و نوشتن (حالت پیش‌فرض، در صورت داشتن مجوز میزبان).

مثال چند پوشه:

```bash
singularity exec \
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
singularity build --fakeroot python.sif python.def
```

اگر fakeroot روی سیستم شما پیکربندی نشده باشد، روی Linux شخصی با مجوز مدیریتی می‌توان از `sudo singularity build python.sif python.def` استفاده کرد. روی HPC از روش مورد تأیید مدیر کلاستر استفاده کنید یا Image را در ماشین دیگری بسازید.

تست:

```bash
singularity test python.sif
singularity exec python.sif python --version
singularity exec python.sif python -c 'import numpy as np; print(np.arange(5))'
singularity run python.sif --version
```

### آیا باید برای هر تغییر کد دوباره Image بسازیم؟

خیر. وقتی کتابخانه یا محیط نرم‌افزاری تغییر می‌کند، Image را rebuild کنید. وقتی فقط `train.py` تغییر کرده است، کافی است نسخه جدید کد را از طریق bind mount اجرا کنید.

<a id="8-convert"></a>
## ۸. تبدیل Docker Image به SIF

اگر از قبل `Dockerfile.llm-bio` دارید، نیازی نیست حتماً یک فایل `.def` دیگر نگهداری کنید.

### روش A: Image موجود در Docker Registry

```bash
singularity pull python.sif docker://python:3.12-slim
# یا:
singularity build python.sif docker://python:3.12-slim
```

این دو دستور را به عنوان دو گزینه جایگزین در نظر بگیرید، نه دو مرحله ضروری.

### روش B: Docker Image محلی

روی ماشین Linux که Docker و SingularityCE هر دو نصب شده‌اند:

```bash
docker build -f Dockerfile.llm-bio -t llm-bio:1.0 .
singularity build llm-bio.sif docker-daemon:llm-bio:1.0
```

دسترسی به Docker daemon لازم است. اگر این روش به دلیل مجوز یا پیکربندی کار نکرد، روش archive را امتحان کنید.

### روش C: انتقال Docker Image به صورت TAR

```bash
docker save -o llm-bio.tar llm-bio:1.0
singularity build llm-bio.sif docker-archive:llm-bio.tar
```

فایل TAR برای انتقال OCI/Docker image است، نه فایل SIF نهایی. لازم نیست هر دو فایل بزرگ را برای همیشه نگهداری کنید.

### روش پیشنهادی برای HPC

```mermaid
flowchart LR
    A[Dockerfile.llm-bio] --> B[Docker image]
    B --> C[Local Docker testing]
    B --> D[SIF conversion]
    D --> E[Transfer to HPC]
    E --> F[SingularityCE + Slurm]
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
singularity exec --bind "$PWD:/workspace" --pwd /workspace \
    python.sif python hello.py
```

### GPU NVIDIA

ابتدا روی Host یا compute node دارای GPU:

```bash
nvidia-smi
```

سپس با Image دارای PyTorch و CUDA مناسب (مثل `llm-bio.sif`):

```bash
singularity exec --nv llm-bio.sif nvidia-smi
singularity exec --nv llm-bio.sif python -c 'import torch; print(torch.__version__); print(torch.cuda.is_available()); print(torch.cuda.device_count())'
```

برای اطمینان از انجام واقعی محاسبه روی GPU:

```bash
singularity exec --nv llm-bio.sif python -c 'import torch; x = torch.ones(3, device="cuda"); print(x, x.device)'
```

`--nv` دسترسی به دستگاه‌های NVIDIA و کتابخانه‌های لازم میزبان را فراهم می‌کند؛ PyTorch یا CUDA runtime مناسب را به صورت خودکار نصب نمی‌کند. درایور NVIDIA روی Host باید با CUDA موردنیاز Image سازگار باشد. در HPC باید GPU را ابتدا از scheduler دریافت کنید.

### تفاوت GPU در Docker و SingularityCE

```bash
# Docker
docker run --rm --gpus all llm-bio:1.0 nvidia-smi

# SingularityCE
singularity exec --nv llm-bio.sif nvidia-smi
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
singularity exec --nv \
    --bind "$PWD:/workspace" \
    --pwd /workspace \
    images/llm-bio.sif \
    python projects/example_project/train.py
```

اگر کد شما از آرگومان‌های `--model_path` و `--output_dir` پشتیبانی می‌کند، می‌توانید مثلاً این‌گونه اجرا کنید:

```bash
singularity exec --nv \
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

Login node برای کارهایی مثل انتقال فایل و آماده‌سازی job است. آموزش سنگین مدل روی compute node انجام می‌شود. Slurm منابع CPU، GPU، RAM و زمان را تخصیص می‌دهد و SingularityCE محیط نرم‌افزاری را فراهم می‌کند.

### اجرای تعاملی

نمونه درخواست یک GPU؛ نام partition و گزینه‌های account را مطابق کلاستر تغییر دهید:

```bash
srun --partition=gpu --gres=gpu:1 \
    --cpus-per-task=4 --mem=16G --time=00:30:00 \
    --pty bash
```

پس از تخصیص منابع:

```bash
# module load singularity  # فقط اگر لازم است
nvidia-smi
singularity exec --nv ~/images/llm-bio.sif \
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

# module load singularity  # در صورت نیاز نام دقیق ماژول را وارد کنید

PROJECT_DIR="${SLURM_SUBMIT_DIR}"
IMAGE="${PROJECT_DIR}/images/llm-bio.sif"

srun singularity exec --nv \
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
singularity exec --env HF_HOME=/cache/hf python.sif env
```

یا با prefix مخصوص SingularityCE:

```bash
export SINGULARITYENV_HF_HOME=/cache/hf
singularity exec python.sif env
unset SINGULARITYENV_HF_HOME
```

متغیرهای دارای پیشوند `SINGULARITYENV_` برای تنظیم محیط داخل Container هستند. برای کاهش تأثیر متغیرهای Host می‌توانید از `--cleanenv` استفاده کنید؛ در jobهای GPU مطمئن شوید محدودیت دستگاه اختصاص‌یافته توسط scheduler حفظ شود و تنظیمات لازم را صریح منتقل کنید.

### Cache خود SingularityCE

مسیر پیش‌فرض cache معمولاً `$HOME/.singularity/cache` است. این cache با cache مدل‌های Hugging Face متفاوت است.

```bash
singularity cache list
# در صورت نیاز و پس از بررسی، حذف cache دانلودها:
singularity cache clean
```

می‌توانید مسیر cache و فایل‌های موقت build را در فضای مناسب تنظیم کنید:

```bash
mkdir -p "$HOME/singularity-cache" "$HOME/singularity-tmp"
export SINGULARITY_CACHEDIR="$HOME/singularity-cache"
export SINGULARITY_TMPDIR="$HOME/singularity-tmp"
```

روی HPC بهتر است از scratch تأییدشده برای فایل‌های موقت حجیم استفاده کنید. از مسیرهایی که quota یا پاک‌سازی خودکار دارند آگاه باشید.

### اجرای مدل Hugging Face بدون اینترنت

مدل و tokenizer را از قبل در پوشه `models` یا HF cache دانلود و کامل کنید. سپس:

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

فلگ‌های offline جایگزین دانلود اولیه نیستند. کد باید مدل محلی یا cache کامل را استفاده کند و برای `from_pretrained` در صورت نیاز `local_files_only=True` تنظیم شود. فایل SIF محلی می‌تواند آفلاین اجرا شود، ولی خود برنامه ممکن است به اینترنت وابسته باشد.

<a id="13-sandbox"></a>
## ۱۳. Sandbox و تغییر Image

چون SIF معمولاً فقط‌خواندنی است، نمی‌توان به شکل عادی داخل آن `apt install` کرد و انتظار داشت تغییر دائمی باشد.

برای آزمایش می‌توانید یک sandbox قابل نوشتن بسازید:

```bash
singularity build --sandbox --fakeroot python-sandbox/ python.def
singularity shell --fakeroot --writable python-sandbox/
```

داخل محیط، مثلاً:

```bash
python -m pip install requests
exit
```

تبدیل به SIF:

```bash
singularity build --fakeroot python-new.sif python-sandbox/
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
| `ModuleNotFoundError` | پکیج داخل Image نصب نیست | `singularity exec IMAGE python -m pip show PACKAGE` |
| `torch.cuda.is_available() == False` | GPU تخصیص نیافته، `--nv` جا افتاده یا نسخه PyTorch/driver نامناسب است | `nvidia-smi` و تست PyTorch |
| `Exec format error` | معماری Image ناسازگار است | بررسی `uname -m` و معماری Image |
| Hugging Face offline error | فایل‌های مدل/cache ناقص هستند | دانلود کامل در محیط دارای اینترنت |

دستورات مفید برای تشخیص خطا:

```bash
singularity --version
singularity inspect images/llm-bio.sif
singularity inspect --environment images/llm-bio.sif
singularity exec images/llm-bio.sif which python
singularity exec images/llm-bio.sif python -m pip list
singularity --debug exec images/llm-bio.sif python --version
```

<a id="15-git"></a>
## ۱۵. Cheat Sheet و GitHub

| هدف | Docker | SingularityCE |
|---|---|---|
| دانلود Image | `docker pull ubuntu:24.04` | `singularity pull ubuntu.sif docker://ubuntu:24.04` |
| ساخت Image | `docker build -t app .` | `singularity build --fakeroot app.sif app.def` |
| اجرای برنامه | `docker run --rm app python train.py` | `singularity exec app.sif python train.py` |
| Shell | `docker run --rm -it app bash` | `singularity shell app.sif` |
| Mount | `-v /host:/container` | `--bind /host:/container` |
| GPU | `--gpus all` | `--nv` |
| مسیر کاری | `-w /workspace` | `--pwd /workspace` |
| متغیر محیطی | `-e KEY=VALUE` | `--env KEY=VALUE` |
| اطلاعات Image | `docker image inspect app` | `singularity inspect app.sif` |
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
singularity pull image.sif docker://python:3.12-slim
singularity shell image.sif
singularity exec image.sif python --version
singularity run image.sif python --version
```

برای اجرای پروژه واقعی، معمولاً همین الگو کافی است:

```bash
singularity exec --nv --bind "$PWD:/workspace" --pwd /workspace \
    images/llm-bio.sif python projects/example_project/train.py
```

Docker برای ساخت و تست محیط محلی، SingularityCE برای اجرای همان محیط روی HPC، و Slurm برای تخصیص منابع و مدیریت job استفاده می‌شود.

### منابع رسمی (سری 4.1)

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

> **محدودیت:** مثال‌ها آموزشی هستند و روی کلاستر واقعی شما اجرا نشده‌اند. نام ماژول، partition، مسیر ذخیره‌سازی، مجوز fakeroot و تنظیمات GPU را با مستندات HPC خود تطبیق دهید.

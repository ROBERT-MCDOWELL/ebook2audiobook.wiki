## Help! torch library is not compatible with My NVIDIA/ROCm/XPU/Jetson GPU!

### Check if the toolkit and which version is installed

```bash
# CUDA
nvcc --version

# ROCm
rocminfo

# XPU
sycl-ls

```
- Check if your version is compatible with the min/max version of ebook2audiobook in lib/conf.py.<br>
  Once your toolkit version is compatible, you can go to the next step.

>[!NOTE]
  **Replace [XXX] in the commands below by your gpu and version.<br>
  example: cu128 for cuda 12.8, rocm6.2 for rocm 6.2 etc.<br>
  xpu, mps and cpu don't need a version.**

### Native mode
First of all delete completely any previous ebook2audiobook folder.
Then clone again the ebook2audiobook git repo or the last version and make a first run
to create the python virtual environment.

```bash
cd ebook2audiobook

# Windows
    # Hardware autodetection
    ebook2audiobook.cmd
    # Hardware tagged
    set DEVICE_TAG=[XXX] && ebook2audiobook.cmd

# Linux/MacOS
    # Hardware autodetection
    ./ebook2audiobook.sh
    # Hardware tagged
    DEVICE_TAG=[XXX] ./ebook2audiobook.sh
```

### Docker mode

1. Build

```bash
# for All CPU/GPU/MPS

# Windows
    # Hardware autodetection
    ebook2audiobook.cmd --script_mode build_docker
    # Hardware tagged
    set DEVICE_TAG=[XXX] && ebook2audiobook.cmd --script_mode build_docker

# Linux/MacOS
    # Hardware autodetection
    ./ebook2audiobook.sh --script_mode build_docker
    # Hardware tagged
    DEVICE_TAG=[XXX] ./ebook2audiobook.sh --script_mode build_docker
```

2. Run
```bash
# GUI mode
        # CPU:
        docker run --rm -it -p 7860:7860 ebook2audiobook:cpu
        # CUDA:
        docker run --gpus all --rm -it -p 7860:7860 ebook2audiobook:cu[118/121/128 etc..]
        # ROCM:
        docker run --device=/dev/kfd --device=/dev/dri --rm -it -p 7860:7860 ebook2audiobook:rocm[6.0/6.1/6.4 etc..]
        # XPU:
        docker run --device=/dev/dri --rm -it -p 7860:7860 ebook2audiobook:xpu
        # JETSON:
        docker run --runtime nvidia  --rm -it -p 7860:7860 ebook2audiobook:jetson[60/61 etc...]

# Headless mode
# Windows Users: you must use "\" rather than "/" for all paths but device path
        # CPU:
        docker run --rm -it -v "/my/real/ebooks/folder/absolute/path:/app/ebooks" -v "/my/real/output/folder/absolute/path:/app/audiobooks" -p 7860:7860 ebook2audiobook:cpu --headless --ebook "/app/ebooks/myfile.pdf" [--voice /app/my/voicepath/voice.mp3 etc..]
        # CUDA:
        docker run --gpus all --rm -it -v "/my/real/ebooks/folder/absolute/path:/app/ebooks" -v "/my/real/output/folder/absolute/path:/app/audiobooks" -p 7860:7860 ebook2audiobook:cu[118/122/126 etc..] --headless --ebook "/app/ebooks/myfile.pdf" [--voice /app/my/voicepath/voice.mp3 etc..]
        # ROCM:
        docker run --device=/dev/kfd --device=/dev/dri --rm -it -v "/my/real/ebooks/folder/absolute/path:/app/ebooks" -v "/my/real/output/folder/absolute/path:/app/audiobooks" -p 7860:7860 ebook2audiobook:rocm[6.0/6.1/6.4 etc..] --headless --ebook "/app/ebooks/myfile.pdf" [--voice /app/my/voicepath/voice.mp3 etc..]
        # XPU:
        docker run --device=/dev/dri --rm -it -v "/my/real/ebooks/folder/absolute/path:/app/ebooks" -v "/my/real/output/folder/absolute/path:/app/audiobooks" -p 7860:7860 ebook2audiobook:xpu --headless --ebook "/app/ebooks/myfile.pdf" [--voice /app/my/voicepath/voice.mp3 etc..]
        # JETSON:
        docker run --runtime nvidia --rm -it -v "/my/real/ebooks/folder/absolute/path:/app/ebooks" -v "/my/real/output/folder/absolute/path:/app/audiobooks" -p 7860:7860 ebook2audiobook:jetson[60/61 etc...] --headless --ebook "/app/ebooks/myfile.pdf" [--voice /app/my/voicepath/voice.mp3 etc..]
```

### Docker Compose

1. Build

```bash

# i.e. cuda 12.8

DEVICE_TAG=cu128 docker compose --progress plain --profile gpu up -d --build

```

2. Run

```bash

# GUI mode
DEVICE_TAG=cu128 docker compose --profile gpu up -d

# Headless mode
DEVICE_TAG=cu128 docker compose --profile gpu run --rm ebook2audiobook --headless --ebook "/app/ebooks/myfile.pdf" [--voice /app/my/voicepath/voice.mp3 etc..]

```


### Podman Compose

1. Build

```bash

# i.e. cuda 12.8

DEVICE_TAG=cu128 podman-compose -f podman-compose.yml up -d --build

```

2. Run

```bash

# GUI mode
DEVICE_TAG=cu128 podman-compose -f podman-compose.yml up -d

# Headless mode
DEVICE_TAG=cu128 podman-compose -f podman-compose.yml run --rm ebook2audiobook --headless --ebook "/app/ebooks/myfile.pdf" [--voice /app/my/voicepath/voice.mp3 etc..]

```
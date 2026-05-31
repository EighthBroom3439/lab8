[![CMake CI](https://github.com/EighthBroom3439/lab8/actions/workflows/ci.yml/badge.svg)](https://github.com/EighthBroom3439/lab8/actions/workflows/ci.yml)
# Laboratory work VIII

Цель данной лабораторной работы заключалась в том, чтобы ознакомиться с системами автоматизации развертывания и управления приложениями на примере Docker.
B данной работе было выполнено следующее:

## 1. Был скопирован репозиторий из предыдущей лабораторной работы
```bash
vdeo@deo:~$ export GITHUB_USERNAME=EighthBroom3439
vdeo@deo:~$ cd ${GITHUB_USERNAME}/workspace/
vdeo@deo:~/EighthBroom3439/workspace$ git clone https://github.com/${GITHUB_USERNAME}/lab7 projects/lab08
Клонирование в «projects/lab08»...
remote: Enumerating objects: 138, done.
remote: Counting objects: 100% (138/138), done.
remote: Compressing objects: 100% (68/68), done.
remote: Total 138 (delta 51), reused 135 (delta 48), pack-reused 0 (from 0)
Получение объектов: 100% (138/138), 45.09 КиБ | 659.00 КиБ/с, готово.
Определение изменений: 100% (51/51), готово.
vdeo@deo:~/EighthBroom3439/workspace$ cd projects/lab08
vdeo@deo:~/EighthBroom3439/workspace/projects/lab08$ git remote remove origin
vdeo@deo:~/EighthBroom3439/workspace/projects/lab08$ git remote add origin https://github.com/${GITHUB_USERNAME}/lab8
```

## 2. Был написан Dockerfile
```bash
vdeo@deo:~/EighthBroom3439/workspace/projects/lab08$ cat > Dockerfile << 'EOF'
> FROM ubuntu:20.04
> 
> ENV DEBIAN_FRONTEND=noninteractive
> ENV TZ=Etc/UTC
> 
> RUN apt update
> RUN apt install -yy gcc g++ cmake git
> 
> COPY . print/
> WORKDIR print
> 
> RUN cmake -H. -B_build -DCMAKE_BUILD_TYPE=Release -DCMAKE_INSTALL_PREFIX=_install
> RUN cmake --build _build
> RUN cmake --build _build --target install
> 
> ENV LOG_PATH /home/logs/log.txt
> 
> VOLUME /home/logs
> 
> WORKDIR _install/bin
> 
> ENTRYPOINT ./demo
> EOF
```
## 3. Был установлен сам Docker
```bash
vdeo@deo:~/EighthBroom3439/workspace/projects/lab08$ sudo mkdir -p /etc/apt/keyrings
vdeo@deo:~/EighthBroom3439/workspace/projects/lab08$ curl -fsSL https://download.docker.com/linux/debian/gpg | sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg
vdeo@deo:~/EighthBroom3439/workspace/projects/lab08$ sudo apt install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
Установка:                                                        
  containerd.io         docker-ce      docker-compose-plugin
  docker-buildx-plugin  docker-ce-cli

Установка зависимостей:
  docker-ce-rootless-extras  iptables  libip4tc2  libip6tc2  pigz

Предлагаемые пакеты:
  cgroupfs-mount  | cgroup-lite  docker-model-plugin  firewalld

Сводка:
  Обновление: 0, Установка: 10, Удаление: 0, Пропуск обновления: 205
  Объём загрузки: 99,5 MB
  Требуемое пространство: 381 MB / 21,1 GB доступно

Пол:1 http://deb.debian.org/debian trixie/main amd64 libip4tc2 amd64 1.8.11-2 [20,0 kB]
Пол:2 http://deb.debian.org/debian trixie/main amd64 libip6tc2 amd64 1.8.11-2 [20,3 kB]
Пол:3 https://download.docker.com/linux/debian bookworm/stable amd64 containerd.io amd64 2.2.4-1~debian.12~bookworm [23,6 MB]
Пол:4 http://deb.debian.org/debian trixie/main amd64 iptables amd64 1.8.11-2 [361 kB]
Пол:5 http://deb.debian.org/debian trixie/main amd64 pigz amd64 2.8-1 [62,7 kB]
Пол:6 https://download.docker.com/linux/debian bookworm/stable amd64 docker-ce-cli amd64 5:29.5.2-1~debian.12~bookworm [17,0 MB]
Пол:7 https://download.docker.com/linux/debian bookworm/stable amd64 docker-ce amd64 5:29.5.2-1~debian.12~bookworm [22,9 MB]
Пол:8 https://download.docker.com/linux/debian bookworm/stable amd64 docker-buildx-plugin amd64 0.34.1-1~debian.12~bookworm [17,2 MB]
Пол:9 https://download.docker.com/linux/debian bookworm/stable amd64 docker-ce-rootless-extras amd64 5:29.5.2-1~debian.12~bookworm [10,2 MB]
Пол:10 https://download.docker.com/linux/debian bookworm/stable amd64 docker-compose-plugin amd64 5.1.4-1~debian.12~bookworm [8 127 kB]
Получено 99,5 MB за 15с (6 836 kB/s)                                           
Выбор ранее не выбранного пакета containerd.io.
(Чтение базы данных … на данный момент установлено 146248 файлов и каталогов.)
Подготовка к распаковке …/0-containerd.io_2.2.4-1~debian.12~bookworm_amd64.deb …
Распаковывается containerd.io (2.2.4-1~debian.12~bookworm) …
Выбор ранее не выбранного пакета docker-ce-cli.
Подготовка к распаковке …/1-docker-ce-cli_5%3a29.5.2-1~debian.12~bookworm_amd64.
deb …
Распаковывается docker-ce-cli (5:29.5.2-1~debian.12~bookworm) …
Выбор ранее не выбранного пакета libip4tc2:amd64.
Подготовка к распаковке …/2-libip4tc2_1.8.11-2_amd64.deb …
Распаковывается libip4tc2:amd64 (1.8.11-2) …
Выбор ранее не выбранного пакета libip6tc2:amd64.
Подготовка к распаковке …/3-libip6tc2_1.8.11-2_amd64.deb …
Распаковывается libip6tc2:amd64 (1.8.11-2) …
Выбор ранее не выбранного пакета iptables.
Подготовка к распаковке …/4-iptables_1.8.11-2_amd64.deb …
Распаковывается iptables (1.8.11-2) …
Выбор ранее не выбранного пакета docker-ce.
Подготовка к распаковке …/5-docker-ce_5%3a29.5.2-1~debian.12~bookworm_amd64.deb 
…
Распаковывается docker-ce (5:29.5.2-1~debian.12~bookworm) …
Выбор ранее не выбранного пакета pigz.
Подготовка к распаковке …/6-pigz_2.8-1_amd64.deb …
Распаковывается pigz (2.8-1) …
Выбор ранее не выбранного пакета docker-buildx-plugin.
Подготовка к распаковке …/7-docker-buildx-plugin_0.34.1-1~debian.12~bookworm_amd
64.deb …
Распаковывается docker-buildx-plugin (0.34.1-1~debian.12~bookworm) …
Выбор ранее не выбранного пакета docker-ce-rootless-extras.
Подготовка к распаковке …/8-docker-ce-rootless-extras_5%3a29.5.2-1~debian.12~boo
kworm_amd64.deb …
Распаковывается docker-ce-rootless-extras (5:29.5.2-1~debian.12~bookworm) …
Выбор ранее не выбранного пакета docker-compose-plugin.
Подготовка к распаковке …/9-docker-compose-plugin_5.1.4-1~debian.12~bookworm_amd
64.deb …
Распаковывается docker-compose-plugin (5.1.4-1~debian.12~bookworm) …
Настраивается пакет libip4tc2:amd64 (1.8.11-2) …
Настраивается пакет libip6tc2:amd64 (1.8.11-2) …
Настраивается пакет docker-buildx-plugin (0.34.1-1~debian.12~bookworm) …
Настраивается пакет containerd.io (2.2.4-1~debian.12~bookworm) …
Created symlink '/etc/systemd/system/multi-user.target.wants/containerd.service'
 → '/usr/lib/systemd/system/containerd.service'.
Настраивается пакет docker-compose-plugin (5.1.4-1~debian.12~bookworm) …
Настраивается пакет docker-ce-cli (5:29.5.2-1~debian.12~bookworm) …
Настраивается пакет pigz (2.8-1) …
Настраивается пакет docker-ce-rootless-extras (5:29.5.2-1~debian.12~bookworm) …
Настраивается пакет iptables (1.8.11-2) …
update-alternatives: используется /usr/sbin/iptables-legacy для предоставления /
usr/sbin/iptables (iptables) в автоматическом режиме
update-alternatives: используется /usr/sbin/ip6tables-legacy для предоставления 
/usr/sbin/ip6tables (ip6tables) в автоматическом режиме
update-alternatives: используется /usr/sbin/iptables-nft для предоставления /usr
/sbin/iptables (iptables) в автоматическом режиме
update-alternatives: используется /usr/sbin/ip6tables-nft для предоставления /us
r/sbin/ip6tables (ip6tables) в автоматическом режиме
update-alternatives: используется /usr/sbin/arptables-nft для предоставления /us
r/sbin/arptables (arptables) в автоматическом режиме
update-alternatives: используется /usr/sbin/ebtables-nft для предоставления /usr
/sbin/ebtables (ebtables) в автоматическом режиме
Настраивается пакет docker-ce (5:29.5.2-1~debian.12~bookworm) …
Created symlink '/etc/systemd/system/multi-user.target.wants/docker.service' → '
/usr/lib/systemd/system/docker.service'.
Created symlink '/etc/systemd/system/sockets.target.wants/docker.socket' → '/usr
/lib/systemd/system/docker.socket'.
Обрабатываются триггеры для man-db (2.13.1-1) …
Обрабатываются триггеры для libc-bin (2.41-12+deb13u3) …
```
## 4. Пользователь был добавлен в группу Docker, а также была произведена проверка корректности установки Docker
```bash
vdeo@deo:~/EighthBroom3439/workspace/projects/lab08$ sudo usermod -aG docker $USER
vdeo@deo:~/EighthBroom3439/workspace/projects/lab08$ newgrp docker
vdeo@deo:~/EighthBroom3439/workspace/projects/lab08$ docker --version
Docker version 29.5.2, build 79eb04c
vdeo@deo:~/EighthBroom3439/workspace/projects/lab08$ docker run hello-world
Unable to find image 'hello-world:latest' locally
latest: Pulling from library/hello-world
4f55086f7dd0: Pull complete 
d5e71e642bf5: Download complete 
Digest: sha256:0e760fdfbc48ba8041e7c6db999bb40bfca508b4be580ac75d32c4e29d202ce1
Status: Downloaded newer image for hello-world:latest

Hello from Docker!
This message shows that your installation appears to be working correctly.

To generate this message, Docker took the following steps:
 1. The Docker client contacted the Docker daemon.
 2. The Docker daemon pulled the "hello-world" image from the Docker Hub.
    (amd64)
 3. The Docker daemon created a new container from that image which runs the
    executable that produces the output you are currently reading.
 4. The Docker daemon streamed that output to the Docker client, which sent it
    to your terminal.

To try something more ambitious, you can run an Ubuntu container with:
 $ docker run -it ubuntu bash

Share images, automate workflows, and more with a free Docker ID:
 https://hub.docker.com/

For more examples and ideas, visit:
 https://docs.docker.com/get-started/

```

## 5. Был собран Docker-образ
```bash
vdeo@deo:~/EighthBroom3439/workspace/projects/lab08$ docker build --no-cache -t logger .
[+] Building 117.7s (14/14) FINISHED                             docker:default
 => [internal] load build definition from Dockerfile                       0.0s
 => => transferring dockerfile: 434B                                       0.0s
 => [internal] load metadata for docker.io/library/ubuntu:20.04            2.4s
 => [internal] load .dockerignore                                          0.0s
 => => transferring context: 2B                                            0.0s
 => [1/9] FROM docker.io/library/ubuntu:20.04@sha256:8feb4d8ca5354def3d8f  5.2s
 => => resolve docker.io/library/ubuntu:20.04@sha256:8feb4d8ca5354def3d8f  0.0s
 => => sha256:13b7e930469f6d3575a320709035c6acf6f5485a7 27.51MB / 27.51MB  4.3s
 => => extracting sha256:13b7e930469f6d3575a320709035c6acf6f5485a76abcf03  0.9s
 => [internal] load build context                                          0.1s
 => => transferring context: 156.10kB                                      0.0s
 => [2/9] RUN apt update                                                   9.8s
 => [3/9] RUN apt install -yy gcc g++ cmake git                           42.3s 
 => [4/9] COPY . print/                                                    2.5s 
 => [5/9] WORKDIR print                                                    0.3s 
 => [6/9] RUN cmake -H. -B_build -DCMAKE_BUILD_TYPE=Release -DCMAKE_INSTA  6.6s 
 => [7/9] RUN cmake --build _build                                        22.5s 
 => [8/9] RUN cmake --build _build --target install                        0.8s 
 => [9/9] WORKDIR _install/bin                                             0.3s 
 => exporting to image                                                    24.6s 
 => => exporting layers                                                   19.3s 
 => => exporting manifest sha256:3e9e6a1ddce98f73949b37c5b2dd7df5b56f701b  0.0s 
 => => exporting config sha256:c40122fa2caf4cd75470534eec1f76a037a84cd8e5  0.0s
 => => exporting attestation manifest sha256:a6f11268c7ccc1c3d28fd58e3f0a  0.0s
 => => exporting manifest list sha256:4b78c8a110576df442efe8aa36433efcff1  0.0s
 => => naming to docker.io/library/logger:latest                           0.0s
 => => unpacking to docker.io/library/logger:latest                        5.2s

 3 warnings found (use docker --debug to expand):
 - WorkdirRelativePath: Relative workdir "print" can have unexpected results if the base image changes (line 10)
 - LegacyKeyValueFormat: "ENV key=value" should be used instead of legacy "ENV key value" format (line 16)
 - JSONArgsRecommended: JSON arguments recommended for ENTRYPOINT to prevent unintended behavior related to OS signals (line 22)
```

## 6. Был запущен контейнер
```bash
vdeo@deo:~/EighthBroom3439/workspace/projects/lab08$ mkdir -p logs
vdeo@deo:~/EighthBroom3439/workspace/projects/lab08$ docker run -it -v "$(pwd)/logs/:/home/logs/" logger
text1
text2
text3
vdeo@deo:~/EighthBroom3439/workspace/projects/lab08$ cat logs/log.txt 
text1
text2
text3
```
Результат представлен ниже:
```bash
vdeo@deo:~/EighthBroom3439/workspace/projects/lab08$ sudo docker inspect logger
[sudo] пароль для vdeo: 
[
    {
        "Id": "sha256:4b78c8a110576df442efe8aa36433efcff13ff3e39fdb4215b7b6f6a0398ee5c",
        "RepoTags": [
            "logger:latest"
        ],
        "RepoDigests": [
            "logger@sha256:4b78c8a110576df442efe8aa36433efcff13ff3e39fdb4215b7b6f6a0398ee5c"
        ],
        "Comment": "buildkit.dockerfile.v0",
        "Created": "2026-05-31T17:19:45.485475681+03:00",
        "Config": {
            "Env": [
                "PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin",
                "DEBIAN_FRONTEND=noninteractive",
                "TZ=Etc/UTC",
                "LOG_PATH=/home/logs/log.txt"
            ],
            "Entrypoint": [
                "/bin/sh",
                "-c",
                "./demo"
            ],
            "Volumes": {
                "/home/logs": {}
            },
            "WorkingDir": "/print/_install/bin",
            "Labels": {
                "org.opencontainers.image.ref.name": "ubuntu",
                "org.opencontainers.image.version": "20.04"
            }
        },
        "Architecture": "amd64",
        "Os": "linux",
        "Size": 214923304,
        "RootFS": {
            "Type": "layers",
            "Layers": [
                "sha256:470b66ea5123c93b0d5606e4213bf9e47d3d426b640d32472e4ac213186c4bb6",
                "sha256:50304e4d3d4f714732df305cf6e97733f5757a204b15d2459fdf5289f47dcc26",
                "sha256:6f6393e31668241d6cdf57c366c51587e6f4c16d5c557ecc6106807ee0c61b24",
                "sha256:db589748115cc6c47b1439c7c58250681a85c91e0d59e5ec54af4918d2fa5a28",
                "sha256:5f70bf18a086007016e948b04aed3b82103a36bea41755b6cddfaf10ace3c6ef",
                "sha256:666b6984ec7acb12cc91ad48e031d66e26629d7e1f1d2d8985e2503ebe5024b4",
                "sha256:1c19af52265351faffe827206037efd73f02df502afa0cd31cb53bce02023a4a",
                "sha256:f4c3b59cab88c186d3e4c820a6ce9c4b8390f1386e6c220ffb34300b578a19a0",
                "sha256:5f70bf18a086007016e948b04aed3b82103a36bea41755b6cddfaf10ace3c6ef"
            ]
        },
        "Metadata": {
            "LastTagTime": "2026-05-31T14:20:04.883791399Z"
        },
        "Descriptor": {
            "mediaType": "application/vnd.oci.image.index.v1+json",
            "digest": "sha256:4b78c8a110576df442efe8aa36433efcff13ff3e39fdb4215b7b6f6a0398ee5c",
            "size": 856
        },
        "Identity": {
            "Build": [
                {
                    "Ref": "xsl6b3mor3pcy5cpayr36cq5o",
                    "CreatedAt": "2026-05-31T17:20:10.056306224+03:00"
                }
            ]
        }
    }
]
```

## 7. Был отредактирован .github/workflows/ci.yml
```bash
vdeo@deo:~/EighthBroom3439/workspace/projects/lab08$ cat .github/workflows/ci.yml 
name: CMake CI

on:
  push:
    branches: [ master, main ]
  pull_request:
    branches: [ master, main ]

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
    - name: Checkout code
      uses: actions/checkout@v4
      with:
        submodules: true
    - name: Install CMake
      run: |
        sudo apt-get update
        sudo apt-get install -y cmake cmake-data
    - name: Configure CMake
      run: cmake -H. -B_build -DCMAKE_INSTALL_PREFIX=_install -DBUILD_TESTS=ON
    - name: Build
      run: cmake --build _build
    - name: Install
      run: cmake --build _build --target install
    - name: Run tests
      run: cmake --build _build --target test -- ARGS=--verbose

  docker:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Build Docker image
        run: docker build -t logger .

```

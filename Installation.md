Installing Aucboard is simple. On your Pi Zero 2 W, you will need an internet connection, sudo permissions, Bash and Python.
These instructions are only available for Linux. Further modification may be needed if you consider using a different host device other than the Raspberry Pi Zero 2 W.

1. Clone the repository to your **local home directory**:
  ```bash
cd $HOME && git clone https://github.com/JustAnEric/aucboard && cd aucboard
  ```
2. Enter the firmware directory:
  ```bash
cd firmware/
  ```
3. Run the `install.sh` script with _SUDO PERMISSIONS_ (for all you nerds out there, this uses the Bash interpreter at `/bin/bash`):
  ```bash
chmod +x install.sh && sudo ./install.sh
  ```
4. You should see an output similar to this structure:
<details>
<summary>
Click to expand example terminal output...
</summary>

  ```
pi@penguin:~/aucboard/firmware $ sudo ./install.sh 
AUCBOARD INSTALL
----------------------------------

VERIFICATION
Hardware Configuration File: /boot/firmware/config.txt

PACKAGE INSTALL (net required)
----------------------------------

Note, selecting 'libfreetype-dev' instead of 'libfreetype6-dev'
build-essential is already the newest version (12.12).
liblgpio-dev is already the newest version (0.2.2-1~rpt1+trixie).
python3-dev is already the newest version (3.13.5-1).
swig is already the newest version (4.3.0-1).
python3-pip is already the newest version (25.1.1+dfsg-1+rpt1).
python3-pil is already the newest version (11.1.0-5+deb13u4).
libfreetype-dev is already the newest version (2.13.3+dfsg-1+deb13u1).
libjpeg-dev is already the newest version (1:2.1.5-4).
libopenjp2-7 is already the newest version (2.5.3-2.1~deb13u2).
libtiff6 is already the newest version (4.7.0-3+deb13u3).
libtiff6 set to manually installed.
curl is already the newest version (8.14.1-2+deb13u5).
wget is already the newest version (1.25.0-2).
The following packages were automatically installed and are no longer required:
  libwoff1                              linux-headers-6.12.74+deb13+1-arm64   linux-image-6.12.74+deb13+1-arm64  python3-dotenv
  linux-headers-6.12.62+rpt-common-rpi  linux-headers-6.12.74+deb13+1-common  linux-kbuild-6.12.62+rpt           python3-itsdangerous
  linux-headers-6.12.62+rpt-rpi-2712    linux-image-6.12.62+rpt-rpi-2712      linux-kbuild-6.12.74+deb13+1       python3-werkzeug
  linux-headers-6.12.62+rpt-rpi-v8      linux-image-6.12.62+rpt-rpi-v8        python3-asgiref                    slirp4netns
Use 'sudo apt autoremove' to remove them.

Upgrading:
  ffmpeg          libavcodec61   libavfilter10    libavformat61  libavutil59    libswresample-dev  libswscale-dev
  libavcodec-dev  libavdevice61  libavformat-dev  libavutil-dev  libpostproc58  libswresample5     libswscale8

Summary:
  Upgrading: 14, Installing: 0, Removing: 0, Not Upgrading: 381
  Download size: 29.3 MB
  Space needed: 65.5 kB / 225 GB available

Get:1 http://archive.raspberrypi.com/debian trixie/main arm64 libpostproc58 arm64 8:7.1.5-0+deb13u1+rpt2 [94.3 kB]
Get:2 http://archive.raspberrypi.com/debian trixie/main arm64 libavformat-dev arm64 8:7.1.5-0+deb13u1+rpt2 [2,071 kB]
Get:3 http://archive.raspberrypi.com/debian trixie/main arm64 libavcodec-dev arm64 8:7.1.5-0+deb13u1+rpt2 [8,633 kB]
Get:4 http://archive.raspberrypi.com/debian trixie/main arm64 libswresample-dev arm64 8:7.1.5-0+deb13u1+rpt2 [130 kB]
Get:5 http://archive.raspberrypi.com/debian trixie/main arm64 libswresample5 arm64 8:7.1.5-0+deb13u1+rpt2 [113 kB]
Get:6 http://archive.raspberrypi.com/debian trixie/main arm64 libavfilter10 arm64 8:7.1.5-0+deb13u1+rpt2 [5,307 kB]
Get:7 http://archive.raspberrypi.com/debian trixie/main arm64 libavdevice61 arm64 8:7.1.5-0+deb13u1+rpt2 [151 kB]                                                           
Get:8 http://archive.raspberrypi.com/debian trixie/main arm64 libswscale-dev arm64 8:7.1.5-0+deb13u1+rpt2 [313 kB]                                                          
Get:9 http://archive.raspberrypi.com/debian trixie/main arm64 libswscale8 arm64 8:7.1.5-0+deb13u1+rpt2 [269 kB]                                                             
Get:10 http://archive.raspberrypi.com/debian trixie/main arm64 libavutil-dev arm64 8:7.1.5-0+deb13u1+rpt2 [768 kB]                                                          
Get:11 http://archive.raspberrypi.com/debian trixie/main arm64 libavformat61 arm64 8:7.1.5-0+deb13u1+rpt2 [1,475 kB]                                                        
Get:12 http://archive.raspberrypi.com/debian trixie/main arm64 libavcodec61 arm64 8:7.1.5-0+deb13u1+rpt2 [7,237 kB]                                                         
Get:13 http://archive.raspberrypi.com/debian trixie/main arm64 libavutil59 arm64 8:7.1.5-0+deb13u1+rpt2 [505 kB]                                                            
Get:14 http://archive.raspberrypi.com/debian trixie/main arm64 ffmpeg arm64 8:7.1.5-0+deb13u1+rpt2 [2,220 kB]                                                               
Fetched 29.3 MB in 8s (3,590 kB/s)                                                                                                                                          
apt-listchanges: Reading changelogs...
(Reading database ... 452198 files and directories currently installed.)
Preparing to unpack .../00-libpostproc58_8%3a7.1.5-0+deb13u1+rpt2_arm64.deb ...
Unpacking libpostproc58:arm64 (8:7.1.5-0+deb13u1+rpt2) over (8:7.1.5-0+deb13u1+rpt1) ...
Preparing to unpack .../01-libavformat-dev_8%3a7.1.5-0+deb13u1+rpt2_arm64.deb ...
Unpacking libavformat-dev:arm64 (8:7.1.5-0+deb13u1+rpt2) over (8:7.1.5-0+deb13u1+rpt1) ...
Preparing to unpack .../02-libavcodec-dev_8%3a7.1.5-0+deb13u1+rpt2_arm64.deb ...
Unpacking libavcodec-dev:arm64 (8:7.1.5-0+deb13u1+rpt2) over (8:7.1.5-0+deb13u1+rpt1) ...
Preparing to unpack .../03-libswresample-dev_8%3a7.1.5-0+deb13u1+rpt2_arm64.deb ...
Unpacking libswresample-dev:arm64 (8:7.1.5-0+deb13u1+rpt2) over (8:7.1.5-0+deb13u1+rpt1) ...
Preparing to unpack .../04-libswresample5_8%3a7.1.5-0+deb13u1+rpt2_arm64.deb ...
Unpacking libswresample5:arm64 (8:7.1.5-0+deb13u1+rpt2) over (8:7.1.5-0+deb13u1+rpt1) ...
Preparing to unpack .../05-libavfilter10_8%3a7.1.5-0+deb13u1+rpt2_arm64.deb ...
Unpacking libavfilter10:arm64 (8:7.1.5-0+deb13u1+rpt2) over (8:7.1.5-0+deb13u1+rpt1) ...
Preparing to unpack .../06-libavdevice61_8%3a7.1.5-0+deb13u1+rpt2_arm64.deb ...
Unpacking libavdevice61:arm64 (8:7.1.5-0+deb13u1+rpt2) over (8:7.1.5-0+deb13u1+rpt1) ...
Preparing to unpack .../07-libswscale-dev_8%3a7.1.5-0+deb13u1+rpt2_arm64.deb ...
Unpacking libswscale-dev:arm64 (8:7.1.5-0+deb13u1+rpt2) over (8:7.1.5-0+deb13u1+rpt1) ...
Preparing to unpack .../08-libswscale8_8%3a7.1.5-0+deb13u1+rpt2_arm64.deb ...
Unpacking libswscale8:arm64 (8:7.1.5-0+deb13u1+rpt2) over (8:7.1.5-0+deb13u1+rpt1) ...
Preparing to unpack .../09-libavutil-dev_8%3a7.1.5-0+deb13u1+rpt2_arm64.deb ...
Unpacking libavutil-dev:arm64 (8:7.1.5-0+deb13u1+rpt2) over (8:7.1.5-0+deb13u1+rpt1) ...
Preparing to unpack .../10-libavformat61_8%3a7.1.5-0+deb13u1+rpt2_arm64.deb ...
Unpacking libavformat61:arm64 (8:7.1.5-0+deb13u1+rpt2) over (8:7.1.5-0+deb13u1+rpt1) ...
Preparing to unpack .../11-libavcodec61_8%3a7.1.5-0+deb13u1+rpt2_arm64.deb ...
Unpacking libavcodec61:arm64 (8:7.1.5-0+deb13u1+rpt2) over (8:7.1.5-0+deb13u1+rpt1) ...
Preparing to unpack .../12-libavutil59_8%3a7.1.5-0+deb13u1+rpt2_arm64.deb ...
Unpacking libavutil59:arm64 (8:7.1.5-0+deb13u1+rpt2) over (8:7.1.5-0+deb13u1+rpt1) ...
Preparing to unpack .../13-ffmpeg_8%3a7.1.5-0+deb13u1+rpt2_arm64.deb ...
Unpacking ffmpeg (8:7.1.5-0+deb13u1+rpt2) over (8:7.1.5-0+deb13u1+rpt1) ...
Setting up libavutil59:arm64 (8:7.1.5-0+deb13u1+rpt2) ...
Setting up libpostproc58:arm64 (8:7.1.5-0+deb13u1+rpt2) ...
Setting up libswresample5:arm64 (8:7.1.5-0+deb13u1+rpt2) ...
Setting up libswscale8:arm64 (8:7.1.5-0+deb13u1+rpt2) ...
Setting up libavcodec61:arm64 (8:7.1.5-0+deb13u1+rpt2) ...
Setting up libavutil-dev:arm64 (8:7.1.5-0+deb13u1+rpt2) ...
Setting up libswresample-dev:arm64 (8:7.1.5-0+deb13u1+rpt2) ...
Setting up libavcodec-dev:arm64 (8:7.1.5-0+deb13u1+rpt2) ...
Setting up libavformat61:arm64 (8:7.1.5-0+deb13u1+rpt2) ...
Setting up libswscale-dev:arm64 (8:7.1.5-0+deb13u1+rpt2) ...
Setting up libavfilter10:arm64 (8:7.1.5-0+deb13u1+rpt2) ...
Setting up libavdevice61:arm64 (8:7.1.5-0+deb13u1+rpt2) ...
Setting up libavformat-dev:arm64 (8:7.1.5-0+deb13u1+rpt2) ...
Setting up ffmpeg (8:7.1.5-0+deb13u1+rpt2) ...
Processing triggers for man-db (2.13.1-1) ...
Processing triggers for libc-bin (2.41-12+rpt1+deb13u3) ...
----------------------------------

AUCBOARD USER+GROUP
----------------------------------

COPY PROJ
----------------------------------

PERMISSIONS
----------------------------------

PROJ SETUP
Looking in indexes: https://pypi.org/simple, https://www.piwheels.org/simple
Collecting sounddevice (from -r /opt/aucboard/requirements.txt (line 1))
  Using cached https://www.piwheels.org/simple/sounddevice/sounddevice-0.5.6-py3-none-any.whl.metadata (1.4 kB)
Collecting soundfile (from -r /opt/aucboard/requirements.txt (line 2))
  Using cached soundfile-0.14.0-py2.py3-none-manylinux_2_28_aarch64.whl.metadata (18 kB)
Collecting tinytag (from -r /opt/aucboard/requirements.txt (line 3))
  Downloading https://www.piwheels.org/simple/tinytag/tinytag-2.3.2-py3-none-any.whl.metadata (24 kB)
Collecting numpy (from -r /opt/aucboard/requirements.txt (line 4))
  Using cached numpy-2.5.3-cp313-cp313-manylinux_2_27_aarch64.manylinux_2_28_aarch64.whl.metadata (6.6 kB)
Collecting pygame (from -r /opt/aucboard/requirements.txt (line 5))
  Using cached pygame-2.6.1-cp313-cp313-manylinux_2_17_aarch64.manylinux2014_aarch64.whl.metadata (12 kB)
Collecting luma.core (from -r /opt/aucboard/requirements.txt (line 6))
  Using cached https://www.piwheels.org/simple/luma-core/luma_core-2.6.0-py3-none-any.whl.metadata (30 kB)
Collecting luma.oled (from -r /opt/aucboard/requirements.txt (line 7))
  Downloading https://www.piwheels.org/simple/luma-oled/luma_oled-3.16.0-py3-none-any.whl.metadata (28 kB)
Collecting gpiozero (from -r /opt/aucboard/requirements.txt (line 8))
  Using cached https://www.piwheels.org/simple/gpiozero/gpiozero-2.0.1.post3-py3-none-any.whl.metadata (9.9 kB)
Collecting rpi-lgpio (from -r /opt/aucboard/requirements.txt (line 9))
  Using cached https://www.piwheels.org/simple/rpi-lgpio/rpi_lgpio-0.6-py3-none-any.whl.metadata (2.5 kB)
Collecting RPi.GPIO (from -r /opt/aucboard/requirements.txt (line 10))
  Using cached rpi_gpio-0.7.1-cp313-cp313-linux_aarch64.whl
Collecting miniaudio (from -r /opt/aucboard/requirements.txt (line 11))
  Downloading miniaudio-1.71.tar.gz (1.1 MB)
     ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ 1.1/1.1 MB 16.0 MB/s eta 0:00:00
  Installing build dependencies ... done
  Getting requirements to build wheel ... done
  Preparing metadata (pyproject.toml) ... done
Collecting scipy (from -r /opt/aucboard/requirements.txt (line 12))
  Downloading scipy-1.18.1-cp313-cp313-manylinux_2_27_aarch64.manylinux_2_28_aarch64.whl.metadata (62 kB)
Collecting quart (from -r /opt/aucboard/requirements.txt (line 13))
  Downloading https://www.piwheels.org/simple/quart/quart-0.23.1-py3-none-any.whl.metadata (4.1 kB)
Collecting uvicorn (from -r /opt/aucboard/requirements.txt (line 14))
  Downloading https://www.piwheels.org/simple/uvicorn/uvicorn-0.54.0-py3-none-any.whl.metadata (6.6 kB)
Collecting cffi (from sounddevice->-r /opt/aucboard/requirements.txt (line 1))
  Using cached cffi-2.1.1-cp313-cp313-manylinux2014_aarch64.manylinux_2_17_aarch64.whl.metadata (2.5 kB)
Collecting typing-extensions (from soundfile->-r /opt/aucboard/requirements.txt (line 2))
  Using cached https://www.piwheels.org/simple/typing-extensions/typing_extensions-4.16.0-py3-none-any.whl.metadata (3.3 kB)
Collecting pillow>=9.2.0 (from luma.core->-r /opt/aucboard/requirements.txt (line 6))
  Using cached pillow-12.3.0-cp313-cp313-manylinux_2_27_aarch64.manylinux_2_28_aarch64.whl.metadata (9.1 kB)
Collecting smbus2 (from luma.core->-r /opt/aucboard/requirements.txt (line 6))
  Using cached https://www.piwheels.org/simple/smbus2/smbus2-0.6.1-py2.py3-none-any.whl.metadata (7.1 kB)
Collecting cbor2 (from luma.core->-r /opt/aucboard/requirements.txt (line 6))
  Using cached cbor2-6.1.5-cp313-cp313-manylinux_2_28_aarch64.whl.metadata (5.5 kB)
Collecting colorzero (from gpiozero->-r /opt/aucboard/requirements.txt (line 8))
  Using cached https://www.piwheels.org/simple/colorzero/colorzero-2.0-py2.py3-none-any.whl.metadata (4.1 kB)
Collecting lgpio>=0.1.0.1 (from rpi-lgpio->-r /opt/aucboard/requirements.txt (line 9))
  Using cached lgpio-0.2.2.0-cp313-cp313-linux_aarch64.whl
Collecting aiofiles (from quart->-r /opt/aucboard/requirements.txt (line 13))
  Using cached https://www.piwheels.org/simple/aiofiles/aiofiles-25.1.0-py3-none-any.whl.metadata (6.3 kB)
Collecting blinker>=1.6 (from quart->-r /opt/aucboard/requirements.txt (line 13))
  Using cached https://www.piwheels.org/simple/blinker/blinker-1.9.0-py3-none-any.whl.metadata (1.6 kB)
Collecting click>=8.0 (from quart->-r /opt/aucboard/requirements.txt (line 13))
  Downloading https://www.piwheels.org/simple/click/click-8.5.0-py3-none-any.whl.metadata (2.6 kB)
Collecting flask>=3.0 (from quart->-r /opt/aucboard/requirements.txt (line 13))
  Using cached https://www.piwheels.org/simple/flask/flask-3.1.3-py3-none-any.whl.metadata (3.2 kB)
Collecting hypercorn>=0.11.2 (from quart->-r /opt/aucboard/requirements.txt (line 13))
  Using cached https://www.piwheels.org/simple/hypercorn/hypercorn-0.18.0-py3-none-any.whl.metadata (5.1 kB)
Collecting itsdangerous (from quart->-r /opt/aucboard/requirements.txt (line 13))
  Using cached https://www.piwheels.org/simple/itsdangerous/itsdangerous-2.2.0-py3-none-any.whl.metadata (1.9 kB)
Collecting jinja2 (from quart->-r /opt/aucboard/requirements.txt (line 13))
  Using cached https://www.piwheels.org/simple/jinja2/jinja2-3.1.6-py3-none-any.whl.metadata (2.9 kB)
Collecting markupsafe (from quart->-r /opt/aucboard/requirements.txt (line 13))
  Downloading markupsafe-3.0.4-cp313-cp313-manylinux2014_aarch64.manylinux_2_17_aarch64.manylinux_2_28_aarch64.whl.metadata (2.7 kB)
Collecting werkzeug>=3.0 (from quart->-r /opt/aucboard/requirements.txt (line 13))
  Downloading https://www.piwheels.org/simple/werkzeug/werkzeug-3.1.9-py3-none-any.whl.metadata (4.1 kB)
Collecting h11>=0.8 (from uvicorn->-r /opt/aucboard/requirements.txt (line 14))
  Using cached https://www.piwheels.org/simple/h11/h11-0.16.0-py3-none-any.whl.metadata (8.3 kB)
Collecting pycparser (from cffi->sounddevice->-r /opt/aucboard/requirements.txt (line 1))
  Using cached https://www.piwheels.org/simple/pycparser/pycparser-3.0-py3-none-any.whl.metadata (8.2 kB)
Collecting h2>=4.3.0 (from hypercorn>=0.11.2->quart->-r /opt/aucboard/requirements.txt (line 13))
  Downloading https://www.piwheels.org/simple/h2/h2-4.4.1-py3-none-any.whl.metadata (3.8 kB)
Collecting priority (from hypercorn>=0.11.2->quart->-r /opt/aucboard/requirements.txt (line 13))
  Using cached https://www.piwheels.org/simple/priority/priority-2.0.0-py3-none-any.whl.metadata (6.6 kB)
Collecting wsproto>=0.14.0 (from hypercorn>=0.11.2->quart->-r /opt/aucboard/requirements.txt (line 13))
  Using cached https://www.piwheels.org/simple/wsproto/wsproto-1.3.2-py3-none-any.whl.metadata (5.2 kB)
Collecting hyperframe<7,>=6.1 (from h2>=4.3.0->hypercorn>=0.11.2->quart->-r /opt/aucboard/requirements.txt (line 13))
  Using cached https://www.piwheels.org/simple/hyperframe/hyperframe-6.1.0-py3-none-any.whl.metadata (4.3 kB)
Collecting hpack<5,>=4.2 (from h2>=4.3.0->hypercorn>=0.11.2->quart->-r /opt/aucboard/requirements.txt (line 13))
  Using cached https://www.piwheels.org/simple/hpack/hpack-4.2.0-py3-none-any.whl.metadata (3.3 kB)
Collecting setuptools (from colorzero->gpiozero->-r /opt/aucboard/requirements.txt (line 8))
  Using cached https://www.piwheels.org/simple/setuptools/setuptools-84.0.0-py3-none-any.whl.metadata (6.6 kB)
Using cached https://www.piwheels.org/simple/sounddevice/sounddevice-0.5.6-py3-none-any.whl (32 kB)
Using cached soundfile-0.14.0-py2.py3-none-manylinux_2_28_aarch64.whl (1.2 MB)
Downloading https://www.piwheels.org/simple/tinytag/tinytag-2.3.2-py3-none-any.whl (37 kB)
Using cached numpy-2.5.3-cp313-cp313-manylinux_2_27_aarch64.manylinux_2_28_aarch64.whl (15.7 MB)
Using cached pygame-2.6.1-cp313-cp313-manylinux_2_17_aarch64.manylinux2014_aarch64.whl (13.6 MB)
Using cached https://www.piwheels.org/simple/luma-core/luma_core-2.6.0-py3-none-any.whl (72 kB)
Downloading https://www.piwheels.org/simple/luma-oled/luma_oled-3.16.0-py3-none-any.whl (34 kB)
Using cached https://www.piwheels.org/simple/gpiozero/gpiozero-2.0.1.post3-py3-none-any.whl (151 kB)
Using cached https://www.piwheels.org/simple/rpi-lgpio/rpi_lgpio-0.6-py3-none-any.whl (11 kB)
Downloading scipy-1.18.1-cp313-cp313-manylinux_2_27_aarch64.manylinux_2_28_aarch64.whl (34.0 MB)
   ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ 34.0/34.0 MB 27.6 MB/s eta 0:00:00
Downloading https://www.piwheels.org/simple/quart/quart-0.23.1-py3-none-any.whl (79 kB)
Downloading https://www.piwheels.org/simple/uvicorn/uvicorn-0.54.0-py3-none-any.whl (87 kB)
Using cached https://www.piwheels.org/simple/blinker/blinker-1.9.0-py3-none-any.whl (8.5 kB)
Using cached cffi-2.1.1-cp313-cp313-manylinux2014_aarch64.manylinux_2_17_aarch64.whl (222 kB)
Downloading https://www.piwheels.org/simple/click/click-8.5.0-py3-none-any.whl (125 kB)
Using cached https://www.piwheels.org/simple/flask/flask-3.1.3-py3-none-any.whl (103 kB)
Using cached https://www.piwheels.org/simple/h11/h11-0.16.0-py3-none-any.whl (37 kB)
Using cached https://www.piwheels.org/simple/hypercorn/hypercorn-0.18.0-py3-none-any.whl (61 kB)
Downloading https://www.piwheels.org/simple/h2/h2-4.4.1-py3-none-any.whl (62 kB)
Using cached https://www.piwheels.org/simple/hpack/hpack-4.2.0-py3-none-any.whl (34 kB)
Using cached https://www.piwheels.org/simple/hyperframe/hyperframe-6.1.0-py3-none-any.whl (13 kB)
Using cached https://www.piwheels.org/simple/itsdangerous/itsdangerous-2.2.0-py3-none-any.whl (16 kB)
Using cached https://www.piwheels.org/simple/jinja2/jinja2-3.1.6-py3-none-any.whl (134 kB)
Downloading markupsafe-3.0.4-cp313-cp313-manylinux2014_aarch64.manylinux_2_17_aarch64.manylinux_2_28_aarch64.whl (24 kB)
Using cached pillow-12.3.0-cp313-cp313-manylinux_2_27_aarch64.manylinux_2_28_aarch64.whl (6.3 MB)
Downloading https://www.piwheels.org/simple/werkzeug/werkzeug-3.1.9-py3-none-any.whl (228 kB)
Using cached https://www.piwheels.org/simple/wsproto/wsproto-1.3.2-py3-none-any.whl (24 kB)
Using cached https://www.piwheels.org/simple/aiofiles/aiofiles-25.1.0-py3-none-any.whl (14 kB)
Using cached cbor2-6.1.5-cp313-cp313-manylinux_2_28_aarch64.whl (450 kB)
Using cached https://www.piwheels.org/simple/colorzero/colorzero-2.0-py2.py3-none-any.whl (26 kB)
Using cached https://www.piwheels.org/simple/priority/priority-2.0.0-py3-none-any.whl (8.9 kB)
Using cached https://www.piwheels.org/simple/pycparser/pycparser-3.0-py3-none-any.whl (48 kB)
Using cached https://www.piwheels.org/simple/setuptools/setuptools-84.0.0-py3-none-any.whl (818 kB)
Using cached https://www.piwheels.org/simple/smbus2/smbus2-0.6.1-py2.py3-none-any.whl (11 kB)
Using cached https://www.piwheels.org/simple/typing-extensions/typing_extensions-4.16.0-py3-none-any.whl (45 kB)
Building wheels for collected packages: miniaudio
  Building wheel for miniaudio (pyproject.toml) ... done
  Created wheel for miniaudio: filename=miniaudio-1.71-cp313-cp313-linux_aarch64.whl size=625528 sha256=4d4c2aa3729072e4bf441e72715e4c3294ce57063fc185f3f713375c4185abe8
  Stored in directory: /root/.cache/pip/wheels/df/d9/e1/7bdc44194e821ca5535f4d2a2df57811f104f6381af866b41f
Successfully built miniaudio
Installing collected packages: smbus2, RPi.GPIO, lgpio, typing-extensions, tinytag, setuptools, rpi-lgpio, pygame, pycparser, priority, pillow, numpy, markupsafe, itsdangerous, hyperframe, hpack, h11, click, cbor2, blinker, aiofiles, wsproto, werkzeug, uvicorn, scipy, luma.core, jinja2, h2, colorzero, cffi, soundfile, sounddevice, miniaudio, luma.oled, hypercorn, gpiozero, flask, quart
Successfully installed RPi.GPIO-0.7.1 aiofiles-25.1.0 blinker-1.9.0 cbor2-6.1.5 cffi-2.1.1 click-8.5.0 colorzero-2.0 flask-3.1.3 gpiozero-2.0.1.post3 h11-0.16.0 h2-4.4.1 hpack-4.2.0 hypercorn-0.18.0 hyperframe-6.1.0 itsdangerous-2.2.0 jinja2-3.1.6 lgpio-0.2.2.0 luma.core-2.6.0 luma.oled-3.16.0 markupsafe-3.0.4 miniaudio-1.71 numpy-2.5.3 pillow-12.3.0 priority-2.0.0 pycparser-3.0 pygame-2.6.1 quart-0.23.1 rpi-lgpio-0.6 scipy-1.18.1 setuptools-84.0.0 smbus2-0.6.1 sounddevice-0.5.6 soundfile-0.14.0 tinytag-2.3.2 typing-extensions-4.16.0 uvicorn-0.54.0 werkzeug-3.1.9 wsproto-1.3.2
----------------------------------

RASPI CONFIG
----------------------------------

SYSTEMD
Creating systemd file...
Systemd configured.
Creating systemd file...
Systemd configured.
----------------------------------

done! please reboot to enable this service!
  ```

</details>

> [!NOTE]
> This output was gathered on a Raspberry Pi 5 running Debian Trixie and Raspberry Pi OS Desktop. This is not the exact output you should expect to receive all the time, as versions change.

## More details about the installation

The files that Aucboard modifies on your installation of Linux include:

* the `/opt/aucboard` directory
* parts of your **$HOME** (`/home/user`) directory`*`
* systemd files
  * `/etc/systemd/system/aucboard.service`,
  * `/etc/systemd/system/aucboard-boot.service`,
  * etc.
* network connectivity settings (Bluetooth, Wi-Fi)
* Raspberry Pi config settings
  * `/boot/firmware/config.txt`
  * `/boot/config.txt`
  * `sudo raspi-config`
* GPIO pin states (`HIGH`/`LOW`, i2C, SPI, etc.)

No telemetry is gathered/harvested and sent abroad about your installation. Please [create an issue](https://github.com/JustAnEric/aucboard/issues/new) if you are experiencing problems. Files may be downloaded to your system from our GitHub to aid in the installation process.
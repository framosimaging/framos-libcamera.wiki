This document contains installation instructions for libcamera and rpicam-apps using an automated installation script. The script covers the installation of libcamera, rpicam-apps, and the required libraries, dependencies, etc.

For more details or the manual build process, you can refer to [Raspberry Pi - Build libcamera and rpicam-apps](https://www.raspberrypi.com/documentation/computers/camera_software.html#build-libcamera-and-rpicam-apps)
#
> [!IMPORTANT]  
> **Prerequisites:**
>   - :white_check_mark: Target system with the FRAMOS sensor driver installed
>   - :white_check_mark: Target system with internet access, required for the automatic installation of dependencies
#

> [!NOTE]
> All steps below are to be performed on the Raspberry Pi.
#


1. Clone the Framos git repository to the Home directory on the Raspberry Pi:
    ```
    cd ~

    git clone https://github.com/framosimaging/framos-libcamera.git
    ```
2. Checkout to correct "framos-libcamera branch" for the desired Raspberry Pi OS.
        
    - **Example:** For Raspberry Pi OS (64-bit) 2025-11-24 checkout to the framos-libcamera branch framos_v0.5.2+rpt20250903
        ```
        cd ~/framos-libcamera
        git checkout framos_v0.5.2+rpt20250903
        ```
    - "framos-libcamera branch" for desired Raspberry Pi OS can be found at [Supported Raspberry Pi OS versions and Framos libcamera branch compatibility](https://github.com/framosimaging/framos-libcamera#supported-raspberry-pi-os-versions-and-framos-libcamera-branch-compatibility)
    
3. Execute automated installation script. Script covers the installation of libcamera, rpicam-apps and other required libraries
    ```
    sudo ./install_libcamera.sh
    ```
    
4. Show a preview of the video feed from the connected camera
    ```
    rpicam-hello --timeout 0
    ```

5. Read [Short libcamera and rpicam-apps guide](https://github.com/framosimaging/framos-libcamera/wiki/FRAMOS-libcamera-and-rpicam%E2%80%90apps-short-guide)
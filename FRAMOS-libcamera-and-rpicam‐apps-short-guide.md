This document provides a short guide on how to use libcamera and rpicam-apps on Raspberry Pi to get you started.

Rpicam-apps are CLI applications, built on top of libcamera to capture images and video from a camera. These applications include:

- **rpicam-hello:** A "hello world"-equivalent for cameras, which starts a camera preview stream and displays it on the screen.
- **rpicam-jpeg:** Runs a preview window, then captures high-resolution still images.
- **rpicam-still:** Emulates many of the features of the original raspistill application.
- **rpicam-vid:** Captures video.
- **rpicam-raw:** Captures raw (unprocessed Bayer) frames directly from the sensor.

#
> [!TIP]
> This document does not cover all rpicam-apps applications. For more details, refer to the [Raspberry Pi - rpicam-apps](https://www.raspberrypi.com/documentation/computers/camera_software.html#rpicam-apps)
#

## rpicam-hello

rpicam-hello briefly displays a preview window containing the video feed from a connected camera. To use rpicam-hello to display a preview window for five seconds, run the following command:
```
rpicam-hello
```

You can pass an optional duration (in milliseconds) with the timeout option. A value of 0 runs the preview indefinitely:
```
rpicam-hello -t 0
```

## rpicam-jpeg
rpicam-jpeg helps you capture images on Raspberry Pi devices.
 To capture a full resolution JPEG image and save it to a file named test.jpg, run the following command:
 ```
rpicam-jpeg --output test.jpg
```
You should see a preview window for five seconds. Then, rpicam-jpeg captures a full resolution JPEG image and saves it.

## rpicam-still

rpicam-still, like rpicam-jpeg, helps you capture images on Raspberry Pi devices. rpicam-still can save images in multiple formats, including png, bmp, and both RGB and YUV binary pixel dumps.

To capture PNG image and save it to a file named test.png, run the following command:
 ```
rpicam-still --encoding png --output test.png
```

**Capture raw images with rpicam-still**

Raw images are the images produced directly by the image sensor, before any processing is applied to them either by the Image Signal Processor (ISP) or CPU. Colour image sensors usually use the Bayer format. Use the raw option to capture raw images.

 ```
rpicam-still --raw --output test.jpg
```

**Capture long exposures**

To capture very long exposure images, disable the Automatic Exposure/Gain Control (AEC/AGC) and Auto White Balance (AWB). These algorithms will otherwise force the user to wait for a number of frames while they converge.

To disable these algorithms, supply explicit values for gain and AWB. Because long exposures take plenty of time already, it often makes sense to skip the preview phase entirely with the [immediate](https://www.raspberrypi.com/documentation/computers/camera_software.html#immediate) option.

First set FPS to minimum value:
 ```
v4l-ctl -d /dev/v4l-subdev<n> -c frame_rate=1000000
 ```
`<n>` - number of a sub-device (camera)

Use rpicam-still and set shuttter time to 1000000 for 1 secon exposure time:
 ```
rpicam-still -o long_exp.jpg --shutter 1000000 --gain 1 --immediate
 ```

## rpicam-vid

rpicam-vid helps you capture video on Raspberry Pi devices. rpicam-vid displays a preview window and writes an encoded bitstream to the specified output.

following command writes a ten-second video to a file named test.h264:
 ```
rpicam-vid -t 10s -o test.h264
```
following command writes a ten-second video to a file named test.mp4:
 ```
rpicam-vid  -t 10s -o test.mp4
```

## rpicam-raw

rpicam-raw records video as raw Bayer frames directly from the sensor. It does not show a preview window. To record a two second raw clip to a file named test.raw, run the following command: 
```
rpicam-raw -t 2000 -o test.raw
```

# rpicam-apps options reference

The following options apply across all the rpicam-apps with similar or identical semantics, unless otherwise noted.

To pass one of the following options to an application, prefix the option name with --. If the option requires a value, pass the value immediately after the option name, separated by a single space. If the value contains a space, surround the value in quotes.

Some options have shorthand aliases, for example -h instead of --help. Use these shorthand aliases instead of the full option name to save space and time at the expense of readability.

#
> [!TIP]
> This documment does not cover all rpicam-apps options. For more details, refer to the [Raspberry Pi - rpicam-apps options reference](https://www.raspberrypi.com/documentation/computers/camera_software.html#rpicam-apps-options-reference)
#

## list-cameras

Lists the detected cameras attached to Raspberry Pi and their available sensor modes.

**Example:** Lists the detected cameras with **rpicam-hello:**

```
rpicam-hello --list-cameras
```

The following output displays information about an IMX678:
```
Available cameras
-----------------
0 : fr_imx678 [3856x2180 12-bit RGGB] (/base/axi/pcie@120000/rp1/i2c@80000/imx678@1a)
    Modes: 'SRGGB10_CSI2P' : 1920x1080 [117.40 fps - (972, 548)/1920x1080 crop]
                             2608x1964 [55.31 fps - (628, 108)/2608x1964 crop]
                             3856x2180 [30.00 fps - (0, 0)/3856x2180 crop]
           'SRGGB12_CSI2P' : 1920x1080 [97.83 fps - (972, 548)/1920x1080 crop]
                             1928x1090 [60.00 fps - (0, 0)/3856x2180 crop]
                             2608x1964 [55.31 fps - (628, 108)/2608x1964 crop]
                             3856x2180 [30.00 fps - (0, 0)/3856x2180 crop]

```

## camera

Select the camera to use in case of multiple cameras. Specify an index from the `--list-cameras`

**Example:** 

**`rpicam-hello --camera 0`** - use camera 0 from the `--list-cameras`

**`rpicam-hello --camera 1`** - use camera 1 from the `--list-cameras`

## mode

Allows you to specify a camera mode in the following colon-separated format: `<width>:<height>:<bit-depth>:<packing>`. The system selects the closest available option for the sensor if there is not an exact match for a provided value. You can use the packed (`P`) or unpacked (`U`) packing formats. Impacts the format of stored videos and stills, but not the format of frames passed to the preview window.

Bit-depth and packing are optional. Bit-depth defaults to 12. Packing defaults to `P` (packed).

**Example:** 
- **`3856:2180:12:P`** - 3856×2180 resolution, 12 bits per pixel, packed.
- **`1920:1080:10:P`** - 1920×1080 resolution, 10 bits per pixel, packed.
- **`3856:2180:12:U`** - 3856×2180 resolution, 12 bits per pixel, unpacked.

## width and height

Each accepts a single number defining the dimensions, in pixels, of the captured image.

For `rpicam-still`, `rpicam-jpeg` and `rpicam-vid`, specifies output resolution.

For `rpicam-raw`, specifies raw frame resolution.

For `rpicam-hello`, has no effect.

**Examples:**

`rpicam-vid -o test.h264 --width 1920 --height 1080` captures 1080p video.


`rpicam-still -raw -o test.jpg --width 3856 --height 2180` captures a 3856×2180 resolution in JPEG and RAW format

## viewfinder-mode

Identical to the mode option, but it applies to the data passed to the preview window.

**Example:** Display a preview window with `rpicam-hello` containing the video feed from IMX678 with resolution of 3856x2180, 12 Bit-depth and unpacked format.

```
rpicam-hello -t 0 --viewfinder-mode 3856:2180:12:U
```

## viewfinder-width and viewfinder-height

Each accepts a single number defining the dimensions, in pixels, of the image displayed in the preview window. Does not effect the preview window dimensions, since images are resized to fit. Does not affect captured still images or videos.

When using `rpicam-hello` in combination with `viewfinder-mode`, we recomend to use `viewfinder-width` and `viewfinder-height` to specify the resolution of preview window.

**Example:** Display a preview window with `rpicam-hello` containing the video feed from IMX678 with resolution of 3856x2180, 12 Bit-depth and unpacked format. To display correct aspect ratio, specify the same resolution for preview window.

```
rpicam-hello -t 0 --viewfinder-mode 3856:2180:12:U --viewfinder-width 3856 --viewfinder-height 2180
```

## hflip, vflip and rotation

- **`hflip`** - flips the image horizontally. Does not accept a value.
- **`vflip`** - flips the image vertically. Does not accept a value.
- **`rotation`** - rotates the image extracted from the sensor. Accepts only the values 0 or 180.

## shutter

Specifies the exposure time, using the shutter, in microseconds. Gain can still vary when you use this option. If the camera runs at a framerate so fast it does not allow for the specified exposure time (for instance, a framerate of 1fps and an exposure time of 10000 microseconds), the sensor will use the maximum exposure time allowed by the framerate.

**Example:** Display a preview window with `rpicam-hello` containing the video feed from IMX678 with resolution of 3856x2180, 12 Bit-depth and unpacked format. To display correct aspect ratio, specify the same resolution for preview window. Set the exposure time to 300us.

```
rpicam-hello -t 0 --viewfinder-mode 3856:2180:12:U --viewfinder-width 3856 --viewfinder-height 2180 --shutter 300
```

## gain

Sets the combined analogue and digital gain. When the sensor driver can provide the requested gain, only uses analogue gain. When analogue gain reaches the maximum value, the ISP applies digital gain. Accepts a numeric value.

Sometimes, digital gain can exceed 1.0 even when the analogue gain limit is not exceeded. This can occur in the following situations:

- Either of the colour gains drops below 1.0, which will cause the digital gain to settle to 1.0/min(red_gain,blue_gain). This keeps the total digital gain applied to any colour channel above 1.0 to avoid discolouration artefacts.

- Slight variances during Automatic Exposure/Gain Control (AEC/AGC) changes.

**Example:** Display a preview window with `rpicam-hello` containing the video feed from IMX678 with resolution of 3856x2180, 12 Bit-depth, unpacked format and gain value of 10. To display correct aspect ratio, specify the same resolution for preview window.

```
rpicam-hello -t 0 --viewfinder-mode 3856:2180:12:U --viewfinder-width 3856 --viewfinder-height 2180 --gain 10
```

# Additional driver features

The rpicam-apps package does not include all the additional features of the Framos camera sensor module driver. To access and enable these advanced features, the `v4l-ctl` tool is used, offering more control and configuration options beyond the scope of rpicam-apps.

## Find camera sub-device

To configure additional controls, first identify the camera sub-device.

1. List all available sub-devices:
    ```
    ls /dev/v4l-subdev*
    ```
2. loop through all available v4l-subdev\<n> with command: 
    ```
    v4l2-ctl -d /dev/v4l-subdev<n> --all
    ```
    `<n>` - number of a sub-device from step one.
    
You can recognize the camera sub-device by controls such as frame_rate, exposure, black_level, test_pattern, etc.

## Frame Rate control

Before starting the stream, set the frame rate using v4l2-ctl command:

```
v4l2-ctl -d /dev/v4l-subdev<n> -c frame_rate=<x>
```
  
`<n>` - sub-device number

`<x>` - desired frame rate multiplied by 1000000

**Example:** Set frame rate to 15FPS on v4l-subdev2
```
v4l2-ctl -d /dev/v4l-subdev2 -c frame_rate=15000000
```

**Frame Rate and Exposure Range Relationship:**
- **Increasing Frame Rate:** As the frame rate increases, the exposure range must decrease to accommodate the higher number of frames per second (FPS). This results in a shorter exposure time, which may reduce the amount of light hitting the sensor and potentially affect image brightness and noise levels.

- **Decreasing Frame Rate:** When the frame rate decreases, the exposure range is increased. This allows more time for the sensor to gather light, improving exposure in low-light conditions but potentially introducing motion blur if the scene contains fast-moving objects.

## Black Level control

Before starting the stream, set the black level with v4l2-ctl command:

```
v4l2-ctl -d /dev/v4l-subdev<n> -c black_level=<x>
```

`<n>` - sub-device number

`<x>` - desired black level

**Example:** Set black level to 100 on v4l-subdev2
```
v4l2-ctl -d /dev/v4l-subdev2 -c black_level=100
```

## Test Pattern control

Before starting the stream, set test pattern with v4l2-ctl command:
 
```
v4l2-ctl -d /dev/v4l-subdev<n> -c test_pattern=<x>
```
  
`<n>` - sub-device number

`<x>` - test pattern mode

**Example:** Set test pattern 3 on v4l-subdev2
```
v4l2-ctl -d /dev/v4l-subdev2 -c test_pattern=3
```

## Multi-Sensor Synchronization

### Master-Master Synchronization

1. Connect two identical camera sensor modules to the Raspberry Pi
2. Connect the XVS signals using the J4/J5 connector in FPA-A/P22-V2A
3. Find sub-devices of camera modules and list all controls as described in [Find camera sub-device](#find-camera-sub-device)
    - operation_mode and sync_mode controls should be present on both sub-devices:
        ```
        operation_mode 0x009819b2 (menu)   : min=0 max=1 default=0 value=0 (Master Mode)
        0: Master Mode
        1: Slave Mode
        sync_mode 0x009819b3 (menu)   : min=0 max=2 default=0 value=0 (No Sync)
        0: No Sync
        1: Internal Sync
        2: External Sync
        ```
        
4. The synchronization controls can be set using the `v4L2-ctl` tool. The
    control settings - `operation_mode` and `sync_mode`, should be modified as follows: 

    | Control settings | Sensor Internal Sync Master Mode | Sensor External Sync Master Mode |
    |------------------|----------------------------------|----------------------------------|
    |  operation_mode  |            Master Mode           |             Master Mode          |
    |    sync_mode     |           Internal Sync          |             External Sync        |
    
5. Start stream on sensor module configured as Sensor Internal Sync Master Mode
6. Start stream on sensor module configured as Sensor External Sync Master Mode

#
> [!IMPORTANT]
> - Both streams must use identical `--mode` or `--viewfinder-mode` setting
> - Starting the stream first on a sensor module configured as the Sensor External Sync Master Mode will crash libcamera and rpicam-apps
#

**Example:**
1. It has been identified that one sensor module is using v4l-subdev2 and the other one is using v4l-subdev5
2. Set operation_mode to Master Mode and sync_mode to Internal Sync on v4l-subdev2
    ```
    v4l2-ctl -d /dev/v4l-subdev2 -c operation_mode=0
    v4l2-ctl -d /dev/v4l-subdev2 -c sync_mode=1
    ```
3. Set operation_mode to Master Mode and sync_mode to External Sync on v4l-subdev5
    ```
    v4l2-ctl -d /dev/v4l-subdev5 -c operation_mode=0
    v4l2-ctl -d /dev/v4l-subdev5 -c sync_mode=2
    ```
4. Start stream on sensor module configured as Sensor Internal Sync Master Mode (v4l-subdev2)
    ```
    rpicam-hello -t 0 --camera 0 --viewfinder-mode 3856:2180:12:U --viewfinder-width 3856 --viewfinder-height 2180
    ```
5. Start stream on sensor module configured as Sensor External Sync Master Mode (v4l-subdev5)
    ```
    rpicam-hello -t 0 --camera 1 --viewfinder-mode 3856:2180:12:U --viewfinder-width 3856 --viewfinder-height 2180
    ```


### Master-Slave Synchronization

1. Connect two identical camera sensor modules to the Raspberry Pi
2. Connect the XVS and XHS signals using the J4/J5 connector in FPA-A/P22-V2A
3. Find sub-devices of camera modules and list all controls as described in [Find camera sub-device](#find-camera-sub-device)
    - operation_mode and sync_mode controls should be present on both sub-devices:
        ```
        operation_mode 0x009819b2 (menu)   : min=0 max=1 default=0 value=0 (Master Mode)
        0: Master Mode
        1: Slave Mode
        sync_mode 0x009819b3 (menu)   : min=0 max=2 default=0 value=0 (No Sync)
        0: No Sync
        1: Internal Sync
        2: External Sync
        ```
        
4. The synchronization controls can be set using the `v4L2-ctl` tool. The
    control settings - `operation_mode` and `sync_mode`, should be modified as follows: 

    | Control settings |         Sensor Master Mode       |          Sensor Slave Mode       |
    |------------------|----------------------------------|----------------------------------|
    |  operation_mode  |            Master Mode           |             Slave Mode           |
    |    sync_mode     |           Internal Sync          |  Internal Sync or External Sync  |
    
5. Start stream on sensor module configured as Sensor Master Mode
6. Start stream on sensor module configured as Sensor Slave Mode

#
> [!IMPORTANT]
> - Both streams must use identical `--mode` or `--viewfinder-mode` setting
> - Starting the stream first on sensor module configured as the Sensor Slave Mode will crash libcamera and rpicam-apps
#

**Example:**
1. It has been identified that one sensor module is using v4l-subdev2 and the other one is using v4l-subdev5
2. Set operation_mode to Master Mode and sync_mode to Internal Sync on v4l-subdev2
    ```
    v4l2-ctl -d /dev/v4l-subdev2 -c operation_mode=0
    v4l2-ctl -d /dev/v4l-subdev2 -c sync_mode=1
    ```
3. Set operation_mode to Slave Mode and sync_mode to Internal Sync or External Sync on v4l-subdev5
    ```
    v4l2-ctl -d /dev/v4l-subdev5 -c operation_mode=1
    v4l2-ctl -d /dev/v4l-subdev5 -c sync_mode=2
    ```
4. Start stream on sensor module configured as Sensor Master Mode (v4l-subdev2)
    ```
    rpicam-hello -t 0 --camera 0 --viewfinder-mode 3856:2180:12:U --viewfinder-width 3856 --viewfinder-height 2180
    ```
5. Start stream on sensor module configured as Sensor Slave Mode (v4l-subdev5)
    ```
    rpicam-hello -t 0 --camera 1 --viewfinder-mode 3856:2180:12:U --viewfinder-width 3856 --viewfinder-height 2180
    ```
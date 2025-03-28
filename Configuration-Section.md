
The `config.json` file contains all required settings. Without this file, the application will not start.

```json
{
  "VERSION": "1.0.0",
  "VIDEO_INPUT": "video",
  "VIDEO_INPUTS_PARAMS": {
    "image": "./images/4.jpg",
    "folder": "./inputs/images",
    "video": "./images/demo.mp4",
    "usbcam": "v4l2src device=/dev/video0 ! video/x-raw, framerate=30/1, width=640, height=360 ! videoconvert ! appsink",
    "CCTV": "rtsp://admin:Admin@12345@192.168.30.171/cam/realmonitor?channel=1&subtype=0",
    "remote_hls_gstreamer": "souphttpsrc location=http://YOUR_HLSSTREAM_URL_HERE.m3u8 ! hlsdemux ! decodebin ! videoconvert ! videoscale ! appsink"
  },

  "RoI": {
    "x_offset": 220,
    "y_offset": 500,
    "width": 1920,
    "height": 1080
  },

  "MJPEG_PORT": 8090,
  "MJPEG_WIDTH": 1920,
  "MJPEG_HEIGHT": 1080,

  "VEHICLE_MODEL": "./models/vehicle-detection",
  "LICENSE_MODEL": "./models/lp-detection-layout-classification",
  "OCR_MODEL": "./models/lp-recognition",

  "HEURISTIC_ON": false,

  "PRINT_ON_CLI": true,
  "PRINT_ON_RENDER": true,

  "FoI_FOLDER": "none",
  "VEHICLES_FOLDER": "none",
  "PLATES_FOLDER": "none",
  "JSONS_FOLDER": "./outputs/jsons",
  "RENDERS_FOLDER": "none",

  "THRESHOLD_VEHICLE": 0.01,
  "THRESHOLD_PLATE": 0.01,
  "THRESHOLD_OCR": 0.5
}
```
---
### **INPUT OPTIONS**

You can choose your video input source in the `config.json` file under `VIDEO_INPUTS_PARAMS`. Available options include:
<br>The default input option is an RTSP video stream, but you can also include your own RTSP live stream.

### VIDEO_INPUTS_PARAMS Table

| **Parameter**      | **Description**                                                        |
| ---------          | -----------------------------------------------------------------------|
|  **image**         | File path for the input image. It must be a JPG or PNG file.           |
| **folder**         | Directory containing input images. The images must be JPG or PNG.      |
|**video**           | File path for the input video.                                         |
| **usbcam**         | GStreamer pipeline for connecting ELI-ALPR to a USB camera.            |
| **remote_hls_gstreamer** | GStreamer pipeline for connecting ELI-ALPR to an HLS stream.     |
| **CCTV**           | RTSP stream URL for the input RTSP live stream (e.g., CCTV).           |

---

### **RoI Section**

The Region of Interest (RoI) specifies the coordinates of the cropped portion of the input image that will be analyzed. All parameters are validated in advance.<br>At runtime, these values can be modified if needed to prevent crashes. The width and height of the RoI take precedence over the x and y offsets.

### **MJPEG_PORT**

The port number of the local host to which the video is streamed.

### **JSON_PORT**

The port number on the local host used for transmitting the detection JSON data.

### **MJPEG_WIDTH and MJPEG_HEIGHT**

The width and height of the images sent to the local host.

### **_MODEL**

The name and location of the Darknet deep learning models.<br>
You need three sets of models: one for `detecting vehicles`, one for `detecting license plates`, and one for `optical character recognition`(OCR).<br>
Each model set consists of three files: a topology (.cfg) file, weights (.weights) file, and labels (.names) file.

### **PRINT_ON_CLI Section**

If `PRINT_ON_CLI` is set to `true`, detected license plates will be printed in the terminal.<br> When set to `false`, license plates are still detected and transmitted as a JSON string to local port 8070, but they will not be displayed in the terminal.

### **PRINT_ON_RENDER**

If `PRINT_ON_RENDER` is set to `true`, detected vehicles, license plates, and OCR results are rendered in the output window.

### **_FOLDER Section**

These are the directories where debug images are stored. If the folder name is set to `none`, the corresponding data will not be saved. The options include:

- `FoI_FOLDER`: Stores every frame analyzed.<br>
- `VEHICLES_FOLDER`: Stores images of detected vehicles.<br>
- `PLATES_FOLDER`: Stores images of detected license plates.<br>
- `JSONS_FOLDER*`: Stores OCR result JSON files.<br>
- `RENDERS_FOLDER`: Stores frames with detection boxes around found items.<br>

👉  **Note:** Note that the amount of data stored can be huge!
Within a few minutes, the SD card can be completely written.

### **HEURISTIC_ON**

When the boolean HEURISTIC_ON is set to `true` or `false`, the characters found are sorted by position, and duplicates are removed. This ensures that the correct OCR is printed.

### **THRESHOLD Section**

The thresholds are applied to the corresponding Darknet models. These thresholds include:

`THRESHOLD_VEHICLE`: Threshold for vehicle detection.<br>
`THRESHOLD_PLATE`: Threshold for license plate detection.<br>
`THRESHOLD_OCR`: Threshold for OCR results.
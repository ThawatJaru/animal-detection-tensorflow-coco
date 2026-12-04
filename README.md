# Animal Detection on ESP32
A TensorFlow model trained on COCO animal images, running in real time on a low-power ESP32 camera.

# Description
Animal Detection on ESP32 brings machine learning to a small, low-cost microcontroller. A compact image classifier is trained with TensorFlow on the animal categories of the COCO (Common Objects in Context) dataset, then converted and quantized to TensorFlow Lite so it fits in the ESP32's limited memory. The model is embedded straight into the firmware as a C array, so no SD card or network connection is needed. On the device, the ESP32-CAM (AI Thinker board with an OV2640 sensor) captures 96×96 grayscale frames and feeds them to TensorFlow Lite for Microcontrollers, which runs inference in a 70 KB tensor arena. Each frame produces an "Animal" and a "Non_Animal" score; the firmware logs both over serial, prints "Animal Detected!" when the animal score passes a confidence threshold, and flashes the onboard LED. The firmware is written in C++ with the Arduino framework and includes pin maps for several common ESP32 camera boards.

# Features
- Model trained with TensorFlow on COCO animal categories
- Quantized TensorFlow Lite model embedded in the firmware
- Real-time on-device inference with TFLite Micro, no internet needed
- Serial score logging and LED alert when an animal is detected
- Camera pin presets for AI Thinker, ESP-EYE, M5Stack and other boards

# Prerequisties
- Python 3.x
- TensorFlow 2.x
- ESP SDK (ESP32 Development)
- TFLite Micro (Deploying Tensorflow models)
- Coco Dataset
- ESP32-CAM

# Datasets
This project uses the COCO (Common Objects in Context) dataset. Specifically, we focus on the animal categories available in the dataset. You can download the dataset from https://cocodataset.org/#home , which contains a wide range of labeled images for model training.

# Gunshot Detection System (TinyML)

A TinyML-based gunshot detection system running on the ESP32. This project uses a machine learning model trained on **Edge Impulse** to recognize the sound of gunshots in real-time.

## Features
*   **Real-time Inference**: Runs entirely on the ESP32 edge device.
*   **TinyML**: Optimized for low latency and low power consumption.
*   **Edge Impulse Integration**: Model trained and exported using Edge Impulse.

## Hardware Requirements
*   **ESP32 Development Board** (e.g., ESP32-WROOM-32)
*   **Microphone Module**: INMP441 (I2S) or similar.

## Software Requirements
*   **PlatformIO**: Used for building and uploading the code.
*   **Edge Impulse SDK**: Included in the `lib` folder (exported C++ library).

## How it Works
1.  **Data Collection**: Audio samples of gunshots and background noise were collected.
2.  **Training**: A neural network was trained on Edge Impulse to classify audio clips.
3.  **Deployment**: The trained model was converted to a C++ library and deployed to the ESP32.
4.  **Inference**: The ESP32 continuously listens to audio input and runs the model to detect gunshots.

## Setup & Build
1.  Clone this repository.
2.  Open the project in **VS Code** with the **PlatformIO** extension.
3.  Connect your ESP32 board.
4.  Build and Upload the firmware.
    ```bash
    pio run --target upload
    ```
5.  Open the Serial Monitor to see detection results.
    ```bash
    pio device monitor
    ```

## License
This project is licensed under the Apache 2.0 License - see the [LICENSE](LICENSE) file for details.
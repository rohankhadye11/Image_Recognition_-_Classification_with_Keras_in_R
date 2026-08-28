**Author:** Rohan Khadye  
**Roll No.:** 23102C0065  
**Division:** CMPN C  

## Project Title and Objective
**Project Title:** Deep Learning & Image Processing Environment Configuration and EDA in R  
**Objective:** To configure a robust Deep Learning environment in R using `keras3` and `tensorflow`, alongside the `EBImage` library, and to perform Exploratory Data Analysis (EDA) on a binary image dataset.

## Brief Description of the Problem
Configuring an R-based environment for deep learning requires careful orchestration of system-level dependencies (like `libfftw3-dev`), Python interoperability (via `reticulate`), and specialized image processing tools (`EBImage`). This project establishes a reliable pipeline to bind Python-based Keras/TensorFlow backends with R, validating the setup by executing tensor operations and conducting initial exploratory analysis on a custom dataset of 12 images.

## Dataset Information
The project utilizes a custom image dataset consisting of 12 color images uploaded directly to the Colab `/content` directory. 
*   **Categories:** The images are divided into two logical sets, identifiable by their prefixes: `p` (e.g., `p1.jpg` to `p6.jpg`) and `c` (e.g., `c1.jpg` to `c6.jpg`).
*   **Format:** Standard JPEG format with 3 color channels (RGB).

## R Packages/Libraries Used
*   **`keras3` & `tensorflow`**: For deep learning model construction and tensor operations.
*   **`reticulate`**: To manage the Python environment and seamlessly bind Python libraries (`numpy`, `keras`, `tensorflow`) to R.
*   **`EBImage`** (via `BiocManager`): For reading, displaying, and processing image data.
*   **System Dependencies:** `libfftw3-dev` (Fast Fourier Transform library required by EBImage).

## Major Operations Performed
1.  **Environment Initialization:** Installed system dependencies and core R packages (`keras3`, `BiocManager`, `EBImage`).
2.  **Python Backend Configuration:** Configured a managed Python environment (v3.10 to v3.12) using `reticulate` and loaded the `tensorflow` backend for Keras.
3.  **Environment Validation:** Executed a basic Keras tensor operation (`to_categorical`) to verify framework stability.
4.  **Data Ingestion:** Verified the presence of all 12 target images and loaded them into an R list structure.
5.  **Exploratory Data Analysis (EDA):** 
    *   Extracted structural dimensions and color mode (e.g., 281 x 180 x 3).
    *   Generated summary statistics for pixel intensity.
    *   Visualized pixel distributions using histograms.

## Instructions to Execute the Project
1.  Open the `.ipynb` notebook in Google Colab.
2.  Navigate to **Runtime > Change runtime type** and select **GPU (T4)**.
3.  Upload the 12 required images (`p1.jpg` to `p6.jpg` and `c1.jpg` to `c6.jpg`) into the default `/content` directory.
4.  Run the cells sequentially. The initial setup cells may take a few minutes to install system and Python dependencies.

## Important Results/Output
*   **Setup Verification:** Successfully bound R to Python 3.11.11, validating NumPy, TensorFlow, and Keras module availability.
*   **Data Validation:** All 12 images correctly identified and loaded as Double storage mode arrays with RGB channels.
*   **Image Analysis:** Confirmed pixel intensity ranges (0.0 to 1.0) and successfully rendered histogram distributions for the image data.

## Screenshots
![EDA Histogram Example](https://github.com/rohankhadye11/Image_Recognition_-_Classification_with_Keras_in_R/blob/main/EDA%20Histogram%20Image.png)

![EBImage Display Output](https://github.com/rohankhadye11/Image_Recognition_-_Classification_with_Keras_in_R/blob/main/EBImage%20Display%20Output.png)

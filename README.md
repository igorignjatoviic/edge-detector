# Hough Line Detection – Parallel Image Processing

A C++ project that implements straight-line detection in digital images using the **Hough Transform** and **Sobel edge detection**.

The project includes both sequential and parallel implementations, allowing performance comparison using the **oneTBB** library.

## Features

- RGB/RGBA image loading and grayscale conversion.
- Edge detection using the Sobel operator.
- Line detection using the Hough Transform.
- Visualization of detected lines in red.
- Sequential and parallel processing implementations.
- Execution time measurement and speedup calculation.

## Technologies

- C++17
- oneTBB (Threading Building Blocks)
- stb_image
- stb_image_write

## Project Structure

```text
Project/
├── Project.cpp
├── Photo.cpp
├── Photo.h
├── stb_image.h
├── stb_image_write.h
└── resources/
    ├── input/
    ├── output_serial/
    └── output_parallel/
```

## How to Run

1. Configure a C++17 compiler and install the oneTBB library.
2. Create the required input and output directories under `resources/`.
3. Place the input images in `resources/input/`.
4. Build and run the project.

Processed images will be saved separately in `output_serial/` and `output_parallel/`.

## Performance Evaluation

The program measures the execution time of both implementations and calculates the speedup:

\[
Speedup = \frac{T_{serial}}{T_{parallel}}
\]

This allows evaluation of the benefits of parallel processing for image analysis.

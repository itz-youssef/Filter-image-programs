# Image Processing Filters | C++ Pixel Operations

A collection of standalone C++ filters that manipulate RGB pixel arrays directly, demonstrating classical image processing without a neural network.

## What it implements

- Box blur using a 21×21 neighborhood.
- 90°, 180° and 270° rotation via coordinate remapping.
- Simple and decorative frames with selectable RGB colors.
- An infrared-inspired false-color transform based on pixel brightness.

## Source layout

- [`Image_Class.h`](Image_Class.h) — Image loading, saving and channel access via stb image headers.
- [`blurfilter.cpp`](blurfilter.cpp) — Neighborhood averaging.
- [`Rotatefilter.cpp`](Rotatefilter.cpp) — Rotation equations.
- [`Framefilter.cpp`](Framefilter.cpp) — Border and decorative frame drawing.
- [`infrared.cpp`](infrared.cpp) — False-color filter.

## Getting started

Place `stb_image.h` and `stb_image_write.h` from the [stb repository](https://github.com/nothings/stb) beside `Image_Class.h` (they are not included here). Compile each filter independently, for example:

Requires a C++17-compatible compiler. From the repository root:

```bash
g++ -std=c++17 "blurfilter.cpp" -o blur
./blur
```

Enter an input image path and an output filename with a supported extension.

## Scope and limitations

Educational pixel processing. The blur uses a fixed divisor at image edges; some rotations need further verification for non-square images. The infrared effect is a color transformation, not thermal sensing.

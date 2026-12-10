# Image Steganography with Python and Tkinter

A desktop prototype demonstrating image-based steganography: hiding text data inside an image and retrieving it later.

## Features
- Tkinter interface with Encode and Decode flows.
- Select an image through a file picker.
- Encode text into image pixel data.
- Decode hidden text from an encoded image.
- Display the selected image and decoded text.

## Technology
- Python 3
- Tkinter
- Pillow

## Project structure
- `Image Steganography/ImageS.py` — application implementation.
- `Image Steganography/encode.PNG`, `decode.PNG` — interface images.
- `Image Steganography/sample_image.jpg` — sample image.
- `Image Steganography/Screenshot.png` — application screenshot.

## Setup and run
1. Install Python 3.
2. Install Pillow: `python -m pip install Pillow`.
3. Run from the repository root:

   ```bash
   python "Image Steganography/ImageS.py"
   ```

Tkinter must be available in your Python installation. Some Linux distributions package it separately (for example, `python3-tk`).

## Limitations and security
This is an educational prototype, not an encryption tool. Hiding data in image pixels does not encrypt it and may be vulnerable to image transformations or steganalysis. Do not use it for sensitive information. The current implementation includes environment-specific file-picker paths and expects interface assets to be available relative to the working directory.

## License
No license is currently specified.

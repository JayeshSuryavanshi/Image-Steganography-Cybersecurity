# Image-Steganography-Cybersecurity

A small Python program that hides a secret text message inside an image using
**Least Significant Bit (LSB) pixel manipulation**, and extracts it back out. The
changes to the image are imperceptible to the human eye, so the resulting picture
looks the same as the original while secretly carrying the hidden data.

## Overview

Steganography is the practice of concealing information inside an ordinary-looking
carrier (here, an image) so that its very existence is hidden. Unlike encryption,
which makes data unreadable, steganography hides the fact that data is present at all.

This project provides a single interactive script that can:

- **Encode** a text message into a copy of an image, and
- **Decode** (recover) a previously hidden message from such an image.

## How the LSB steganography works here

Every pixel of an image is made up of three color channels: red, green, and blue
(RGB). Each channel value is an integer (0-255). This program hides data by
nudging individual channel values to be **even or odd**:

- An **even** channel value represents the bit `0`.
- An **odd** channel value represents the bit `1`.

Because incrementing or decrementing a channel by one only changes its color
imperceptibly, the message can be embedded without a visible difference.

### Encoding (`encode` / `modPix` / `encode_enc`)

1. `genData()` converts each character of the message to its 8-bit binary form
   using the character's ASCII value (e.g. `format(ord(c), '08b')`).
2. For every character (8 bits), `modPix()` reads **three pixels** (9 color
   channels) from the image.
3. The first 8 of those 9 channel values are adjusted so their parity (even/odd)
   matches the 8 bits of the character.
4. The **9th channel** acts as a stop flag:
   - made **even** (`0`) if more characters follow, or
   - made **odd** (`1`) if this is the last character of the message.
5. `encode_enc()` writes the modified pixels back into a copy of the image and
   saves it as a new file.

### Decoding (`decode`)

1. The encoded image is read three pixels (9 channels) at a time.
2. The parity of the first 8 channels is read back as 8 bits, which are converted
   to a character with `chr(int(binstr, 2))`.
3. The 9th channel is checked: if it is **odd**, the message is complete and
   decoding stops; otherwise reading continues.

> Note: Because each character consumes three full pixels, the carrier image must
> contain enough pixels for the message. Saving the output as a lossy format
> (e.g. JPEG) can destroy the hidden bits, so a lossless format such as **PNG** is
> recommended.

## Dependencies

- **Python 3**
- **[Pillow](https://pypi.org/project/Pillow/)** (the `PIL` image library) — used to
  read pixels, copy images, and save the output.

Install with:

```bash
pip install -r requirements.txt
```

## How to run

The script is interactive and prompts for input from the terminal.

```bash
python stegano.py
```

You will be shown a menu:

```
:: Welcome to Steganography ::
1. To Encode data into specific image
 2.To Decode data into specific image
```

### Encoding a message

Choose `1`, then provide:

- the **input image name** (with extension, e.g. `dark2.png`),
- the **message** to hide,
- the **output image name** (with extension, e.g. `encoded.png`).

The program saves a new image containing the hidden message.

### Decoding a message

Choose `2`, then provide the **encoded image name** (with extension). The hidden
message is printed back to the terminal.

## Usage example

```text
$ python stegano.py
:: Welcome to Steganography ::
1. To Encode data into specific image
 2.To Decode data into specific image
1
Enter image name(with extension): dark2.png
Enter data to be encoded : Hello World
Enter the name of new image(with extension): encoded.png

$ python stegano.py
:: Welcome to Steganography ::
1. To Encode data into specific image
 2.To Decode data into specific image
2
Enter image name(with extension) :encoded.png
Decoded word- Hello World
```

## Tech stack

- **Language:** Python 3
- **Library:** Pillow (PIL)
- **Technique:** LSB-style parity (even/odd) pixel manipulation on RGB channels

## Project structure

```
Image-Steganography-Cybersecurity/
├── stegano.py        # Main script: encode/decode logic and interactive menu
├── dark2.png         # Sample carrier image
├── requirements.txt  # Python dependencies
└── README.md         # This file
```

---
title: "Lesson 1: Input devices"
description: Learn how barcode readers, QR readers, cameras, keyboards, mice, scanners, and touch screens enter data into a computer.
type: lesson
order: 1
draft: false
---

## Learning goals

- Describe the purpose and operation of common input devices.
- Explain how barcode and QR code readers convert patterns into digital data.
- Describe how digital cameras and optical mice capture information.
- Compare 2D and 3D scanners.
- Compare capacitive, infrared, and resistive touch screens.

## 1. What is an input device?

An **input device** sends data or instructions from the outside world into a
computer system. Input may be deliberate, such as a key press or mouse
movement, or continuous, such as a camera capturing a video stream.

| Device | How it works | Typical uses |
| --- | --- | --- |
| Barcode reader | Detects the reflected light pattern from a 1D barcode and converts it to binary data | Supermarket checkout, stock control |
| QR code reader | Uses a camera and app to read a 2D pattern of square modules | Tickets, menus, website links |
| Digital camera | A lens focuses light onto a light-sensitive pixel array; an ADC converts charges into binary values | Photography, video calls, security |
| Keyboard | Key switches identify a key press and send a character code to the processor | Text entry, commands |
| Optical mouse | An optical sensor captures surface images; a processor calculates movement | Pointer control |
| 2D scanner | Captures reflected light from a document or photograph | Digitising documents and photos |
| 3D scanner | Measures distance and x, y, z coordinates across an object | CAD, 3D printing, medical imaging |

## 2. Optical and code-reading devices

### Barcode scanners

A barcode scanner shines a laser or LED beam across a pattern of parallel
dark and light bars. Dark bars absorb light, while light bars reflect more
light. A photoelectric sensor detects reflections and converts the pattern
into binary digits.

The system commonly searches a database for the item code. It can find the
price, update stock, and trigger an automatic reorder.

### QR code scanners

A **QR (Quick Response) code** uses a 2D grid of black and white squares.
Three large position squares help software orient the code, even if the
camera sees it at an angle. QR codes store much more data than traditional
barcodes and contain error correction.

They are used for boarding passes, concert tickets, menus, and website
links. Because a QR code can direct a user to a misleading website, a
legitimate code should be checked for a malicious sticker placed over it.

> [!TIP]
>
> A barcode mainly encodes data as horizontal width patterns. A QR code
> stores data horizontally and vertically, so it can hold much more data.

### Digital cameras

A lens focuses light onto a grid of **light-sensitive pixels**. Each pixel
converts light intensity into an electrical charge. An analogue-to-digital
converter (ADC) converts these charges into binary brightness and colour
values. The camera processes the image and saves it to flash memory.

## 3. Text, pointing, and scanning devices

### Keyboard

Pressing a key completes or changes an electrical signal beneath it. A
microcontroller identifies the key and sends a digital character code, such
as ASCII or Unicode, to the processor.

### Optical mouse

An LED illuminates the surface. The optical sensor takes rapid snapshots.
The processor compares successive snapshots and calculates direction and
distance, allowing the pointer to move smoothly.

### 2D and 3D scanners

A 2D flatbed scanner shines light onto a document and uses a sensor array to
capture reflected light. Optical Character Recognition (OCR) can convert
scanned text into editable text.

A 3D scanner shines lasers or structured light onto an object and measures
surface coordinates. It builds a digital model containing width, height,
and depth for CAD, 3D printing, or imaging.

## 4. Touch-screen technologies

| Technology | How it detects a touch | Advantages | Drawbacks |
| --- | --- | --- | --- |
| **Capacitive** | A finger or conductive stylus changes the electrostatic field at a point | Sharp, bright, durable; supports multi-touch | Ordinary thick gloves may not work; interference can affect it |
| **Infrared** | Touching the screen interrupts horizontal and vertical infrared beams | Works with fingers, gloves, or almost any stylus; screen can continue to work if the glass cracks | Sunlight, dust, water, and cost can reduce performance |
| **Resistive** | Pressure presses two conductive layers together and completes a circuit | Cheap; works with gloves, fingernails, or a pointed stylus; resistant to dust and water | Lower clarity and brightness; scratches easily; no true multi-touch |

## Practice

1. A supermarket wants to reduce a stock database automatically after a
   sale. Explain the role of a barcode reader in this process.
2. Explain two advantages of a QR code compared with a traditional barcode.
3. Describe how a digital camera converts light into an image file.
4. Give one difference between an optical mouse and a mechanical mouse.
5. A hospital wants a digital 3D model of a replacement part. Explain why a
   3D scanner is suitable.
6. Complete the comparison:

| Situation | Most suitable touch screen | One reason |
| --- | --- | --- |
| Public terminal used by workers in thick gloves | | |
| High-quality tablet requiring pinch and zoom | | |
| Low-cost industrial panel used with a stylus | | |

## Exit check 

1. What does an ADC do to a digital camera's pixel signals?
2. Why can OCR make a scanned page easier to edit?
3. What advantage do QR codes get from storing data in two dimensions?
4. Why may a capacitive screen fail to detect an ordinary thick glove?
5. How does an optical mouse calculate movement?

## Answers

<details>
<summary>Show answer guidance</summary>

1. The reader converts reflected barcode patterns into a digital item code.
   The system searches a database for the price and changes the stock record.
2. QR codes can store much more data and in two dimensions; they also support
   error correction. They can encode links and ticket information.
3. A lens focuses light onto pixels, the pixels create electrical charges,
   and an ADC converts them into binary values. The image is processed and
   stored in flash memory.
4. An optical mouse uses an LED and optical sensor with no moving mechanical
   ball, so it has fewer parts that collect dust.
5. A 3D scanner measures x, y, z coordinates over the object's surface and
   creates a model that can be used by CAD or 3D printing software.
6. Thick gloves: infrared or resistive. High-quality tablet: capacitive.
   Low-cost industrial panel: resistive.

</details>

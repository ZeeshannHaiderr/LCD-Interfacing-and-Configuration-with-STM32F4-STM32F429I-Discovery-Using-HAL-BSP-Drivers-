# TFT LCD Interfacing and Multi-Layer Management on STM32

This repository contains an embedded systems project focused on interfacing and configuring a **TFT LCD** using the **ILI9341 controller** on the **STM32F429I-Discovery** board. The project demonstrates high-performance graphical rendering by utilizing the **LTDC (LCD-TFT Display Controller)** and external **SDRAM** for framebuffer management.

## Core Concepts
To build a solid understanding of embedded graphical interfaces, this project is structured into two primary implementation phases:

1.  **Hardware Interfacing & Basic Rendering:** Initializing the ILI9341 LCD controller via the STM32 HAL and Board Support Package (BSP) libraries to render static text and geometric primitives.
2.  **Advanced Layer Management:** Implementing dual-layer configurations with **Alpha Blending** to create transparency effects, optimized through memory-mapped framebuffers in SDRAM.

## Hardware Specifications
* **Microcontroller:** STM32F429I-Discovery (ARM Cortex-M4).
* **Display:** TFT LCD with ILI9341 controller.
* **Memory:** External SDRAM (8MB) used for framebuffer storage to support high-resolution layers.
* **Interface:** LTDC and standard STM32 HAL/BSP drivers.

## Project Features

### 1. Graphical Primitives & Text
* **Text Output:** Rendering dynamic strings such as Course Titles and Student details.
* **Geometric Shapes:** Implementation of hardware-accelerated lines and rectangles.
* **Color Control:** Independent configuration of multiple foreground and background colors (e.g., Blue, White, Black, Green) for enhanced UI clarity.

### 2. Multi-Layer & Transparency
* **Dual-Layer Configuration:** Mapping two distinct framebuffers (Layer 0 and Layer 1) in the external SDRAM.
* **Alpha Blending:** Utilizing hardware transparency settings (e.g., `BSP_LCD_SetTransparency`) to allow the background layer to be visible through the foreground.
* **Memory Optimization:** Precise calculation of SDRAM address offsets (e.g., 240 * 320 * 2 bytes) to prevent framebuffer overlapping.

## System Architecture
The firmware is developed in **STM32CubeIDE** using the **HAL** and **BSP** libraries.

### ### Pin Mapping & Memory
| Layer | Role | Memory Address | Configuration |
| :--- | :--- | :--- | :--- |
| **Layer 0** | Base Background | `0xD0000000` (SDRAM)  | Solid background color  |
| **Layer 1** | Foreground UI | `0xD0030C00` (Offset)  | Text, shapes, and transparency  |


## Implementation Logic
1.  **System Init:** Configure the System Clock to 180MHz and initialize HAL drivers.
2.  **LCD Init:** Execute `BSP_LCD_Init()` and `BSP_LCD_DisplayOn()` to power the display.
3.  **Buffer Allocation:** Map Layer 0 and Layer 1 to specific regions in the external SDRAM address space.
4.  **Graphical Loop:**
    * Select the target layer using `BSP_LCD_SelectLayer()`.
    * Set text/background colors and fonts.
    * Render primitives and apply transparency values (e.g., alpha 150).

## Conclusion
This project establishes the fundamental skills required to design professional-grade graphical user interfaces for embedded systems[cite: 276]. [cite_start]By mastering LTDC layer management and alpha blending, the system is capable of handling complex visual data while maintaining real-time performance[cite: 275, 276].

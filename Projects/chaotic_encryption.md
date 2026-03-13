# 3D Lightweight Chaotic Encryption for Battery-Powered Devices

## Overview
A lightweight image encryption system designed for low-power and embedded devices where floating-point computation is expensive. The system uses a custom 3D integer-based chaotic map to generate pseudorandom sequences without floating-point arithmetic.

The encryption architecture uses block-based processing, allowing the algorithm to operate efficiently on constrained hardware such as microcontrollers and edge devices.

---

## Motivation
Most chaotic encryption algorithms rely on floating-point chaotic systems which are computationally expensive and unsuitable for embedded hardware. This project explores an alternative approach by designing a fully integer-based chaotic system combined with a block-based encryption architecture optimized for performance and energy efficiency.

---

## Core Chaotic Map

The encryption system uses a 3D integer chaotic map operating under 64-bit modular arithmetic.

MASK = (1 << 64) - 1

def chaotic_map_step(x, y, z, r1, r2, r3):
    x = int(x); y = int(y); z = int(z)
    r1 = int(r1); r2 = int(r2); r3 = int(r3)

    x = (x * r1 + y) & MASK
    y = (y * r2 + z) & MASK
    z = (z * r3 + x) & MASK

    # bit diffusion
    x ^= (x >> 17)
    y ^= (y >> 23)
    z ^= (z >> 29)

    return x, y, z

Key properties of the chaotic system:

- integer-only arithmetic
- 64-bit modular operations
- bit-level diffusion
- avoids floating-point instability
- suitable for embedded implementations

---

## Key Generation

The encryption key is expanded using a cryptographic hash.

h ← SHA-512(K || IV)

From the hash output, the following parameters are extracted:

x0, y0, z0  
r1, r2, r3  

A warm-up phase of 10,000 chaotic iterations is performed before generating encryption sequences to eliminate transient behavior.

---

## Encryption Architecture

The image is divided into 8×8 blocks which are encrypted sequentially.

High-level pipeline:

Input Image → Block Division → Chaotic Sequence Generation → Permutation → XOR Diffusion → Block Mixing → Cipher Image

Each block uses chaotic states generated from the integer chaotic map.

For every block:

1. Generate chaotic states (x, y, z)
2. Convert chaotic values into a block key
3. Apply permutation indices derived from chaotic outputs
4. Perform XOR diffusion
5. Mix the block with the previous ciphertext block for additional diffusion

This block dependency improves resistance against differential attacks.

---

## Dataset Used

Testing was performed using the C4L image dataset:

https://github.com/coderforlife/c4l-image-dataset

Evaluation involved batch testing on 50 randomly selected images from the dataset.

---

## Security Metrics

The algorithm was evaluated using standard image encryption metrics.

PSNR: 7.444563619586072  
SSIM: 0.007062880769032095  
Entropy: 7.997280977276351  

Correlation coefficients:

Horizontal: 0.0018825980836517041  
Vertical: 0.000690010454990653  
Diagonal: 0.0048578898967013345  

Statistical analysis:

Chi-Square: 246.671875  
Chi-Square p-value: 0.6342990694223267  

Differential attack resistance:

NPCR: 99.609375  
UACI: 33.36651970358456  

These values indicate strong diffusion and low correlation between adjacent pixels in the encrypted image.

---

## Performance

Average encryption time per image: approximately 0.3 seconds.

The algorithm is currently being evaluated for embedded hardware implementation in the next phase of development.

---

## Implementation

Language used: Python

The system implements:

- chaotic sequence generation
- block permutation
- XOR diffusion
- block chaining mechanism

---

## Current Status

The project is ongoing. Future work includes:

- hardware implementation on embedded devices
- performance benchmarking on microcontrollers
- further security evaluation
- optimization for battery-powered platforms
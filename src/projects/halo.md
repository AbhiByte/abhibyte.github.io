---
layout: post.njk
title: Halo
description: How we're generating hardware from a language model, testing it on an FPGA, and working toward tapeout.
date: 2026-12-21
tag: hardware
---

# Halo

We're building Halo to turn a language model's architecture into a chip that runs it. We've run inference on an FPGA, a chip we can reprogram as we iterate. Our first tapeout goal is to send a small, independently testable piece of that design to a foundry for fabrication.

## From a model to a circuit

Take one operation in Qwen3. To compute a projection, the model multiplies a vector by a matrix of weights. We get to decide how many multiplications happen in parallel. Doubling the number of multipliers only helps if we can feed them weights fast enough.

Halo reads the model dimensions and generates Verilog that describes the circuit, including how it moves weights from memory and accumulates the products. We run the same inputs through a software model that uses the same integer arithmetic and rounding rules. That gives us an exact answer to check against as we change the hardware.

## From the board to tapeout

On our FPGA board, an ARM processor picks the next token from the scores the accelerator computes. In one test, we checked 16 consecutive tokens and their scores against the software model. All 16 matched.

For the first chip, we're starting with the multiply-accumulate circuit at the heart of that projection. We'll map the Verilog to logic gates, place them on the chip, and route the wires between them. Then we need to check that signals arrive on time, the layout follows the foundry's rules, and the circuit still gives us the same answers. Once those checks pass, we can send the layout out for fabrication.

[Back to projects](/#projects)

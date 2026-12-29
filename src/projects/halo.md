---
layout: post.njk
title: Halo
description: How we're generating hardware from a language model, testing it on an FPGA, and working toward tapeout.
date: 2026-12-21
tag: hardware
---

# Halo

We're building Halo to generate custom silicon from a language model's architecture. We've already run inference on an FPGA and are working towards our first tapeout, starting with a small block we can validate independently in silicon.

## From model architecture to RTL

Take a projection layer in Qwen3. At inference time, we're multiplying an activation vector by a weight matrix. How much of that computation we parallelize comes down in part to memory bandwidth. There's little point in doubling the number of multipliers if we can't keep them fed.

Halo takes the model dimensions and generates Verilog for the datapath, weight movement and accumulation. We also maintain a bit-exact software reference with the same integer arithmetic and rounding behaviour, so we can verify changes to the RTL as we iterate on the architecture.

## From FPGA to tapeout

On the FPGA, the accelerator computes the logits and the ARM processor handles token selection. In one of our runs, we compared 16 consecutive tokens and their logits against the software reference. All 16 matched exactly.

For our first tapeout, we're isolating the multiply-accumulate (MAC) block used in the projection layer and taking it through synthesis, floorplanning, placement and routing.

From there, it's timing closure, physical verification and a final check against the software reference before we send the layout off for fabrication.

[Back to projects](/#projects)

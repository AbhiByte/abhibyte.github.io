---
title: "Formal Verification for Halo"
date: 2026-12-22
tag: hardware
---

## Overview

A good chunk of the math involved in running an LLM boils down to multiplying two numbers and adding the result to a running sum. There's a circuit that does exactly this called a multiply-accumulate unit (MAC).

I've been working on formal verification for [Halo](/projects/halo/), a project where we're generating hardware to run language models. One of the first things we're trying to verify is that our MAC works.

Seems fairly straightforward. But how do you tell if the MAC has finished multiplying something by 0?

## Multiplying by 0

Say the accumulator is at 42 and I feed the MAC 5 and 0. Two clock cycles later, the accumulator is still at 42. I'd get the exact same result if I hadn't fed it anything.

So we have an extra bit called `valid_out` that goes high for a clock cycle whenever there's a new result, even if it's the same as the previous one.

## Formal Verification

Typically, you'd simulate the circuit with a bunch of inputs and check the outputs against what you'd expect. With formal verification, you can use a solver to figure out if there's *any* sequence of inputs that would violate a property you've specified, given some assumptions about how the circuit is used.

To see what our proof would catch, I modified the Verilog to suppress `valid_out` whenever the product was 15,876 (126 × 126).

The modified MAC passed all 613 checks in our simulation. It also passed our formal proof for the accumulator. We were checking that the running sum was correct and that it couldn't overflow. Both of those things were still true.

## So what?

I ran a separate check to see if the MAC could accept a pair of inputs and fail to raise `valid_out` two clock cycles later. The solver gave me a sequence of inputs that did exactly that.

The part I thought was pretty cool was that I never gave the solver the two numbers to multiply. I picked 126 × 126 for my test. It came up with −126 × −126.

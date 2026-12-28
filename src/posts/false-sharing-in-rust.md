---
title: "False Sharing in Rust"
date: 2026-12-27
tag: hardware
---

# False Sharing in Rust

## Overview

Say you wanted to invert the colours of a 32 × 32 grayscale image. Each pixel takes up a byte, so all you have to do is subtract its value from 255. Black becomes white, white becomes black, etc.

For whatever reason you've decided this warrants two threads.

You could give one thread all the even rows and the other all the odd rows. Or you could just split the image in half.

Either way, each thread updates 512 pixels and neither touches a pixel the other one uses. So why was the first version ~17x slower on my Mac?

## False sharing

I came across [CoffeeBeforeArch's C++ article on false sharing](https://coffeebeforearch.github.io/2019/12/28/false-sharing-tutorial.html) and wanted to try this in Rust. I was curious if I could get the same behaviour with two threads that each had exclusive access to their data.

Here's how I split up the rows. `band` is the number of consecutive rows you give one thread before switching to the other.

```rust
let mut a = Vec::new();
let mut b = Vec::new();

for (y, row) in image.iter_mut().enumerate() {
    if (y / band) % 2 == 0 {
        a.push(row);
    } else {
        b.push(row);
    }
}

thread::scope(|s| {
    s.spawn(move || invert(a));
    s.spawn(move || invert(b));
});
```

Rust gives us a separate mutable reference to each row. The CPU has no idea what a row is.

CPU cores cache chunks of memory called cache lines. On my Mac, `sysctl hw.cachelinesize` returns 128 bytes. Our image starts on a 128-byte boundary, so the first four rows fit in one line.

```text
                 Row 0   Row 1   Row 2   Row 3
Alternate rows     A       B       A       B
Split in half      A       A       A       A
```

When core A writes to a pixel, it can invalidate core B's cached copy of the line, including the pixels B was working on. Now B has to get write access again. Do this repeatedly on two cores and you can spend a good chunk of your time going back and forth over who gets to write.

This is called false sharing.

## How much slower?

TBH, it probably takes longer to spin up two threads than to invert a 1 KiB image. So I had the same two threads invert it 320,001 times. The extra one was so I could check that all the pixels went from 42 to 213.

| Rows per band | Time |
| --- | ---: |
| 1 (even and odd) | 37.93 ms |
| 2 | 2.29 ms |
| 4 | 2.31 ms |
| 16 (top and bottom) | 2.26 ms |

These are median wall times over 11 runs on an Apple M5 Pro using Rust 1.90 with optimizations enabled. All runs use two threads. I didn't pin them to specific cores.

The 2-row result surprised me. Two rows are only 64 bytes, so both threads are still writing within the same 128-byte line the OS reports. I don't know why that case was just as fast as splitting the image in half. The timings alone can't tell us how the chip handles those writes.

## One more row

I tried the 4-row version again, this time leaving 32 bytes of unused space at the beginning of the buffer.

```text
Before    | A A A A | B B B B | A A A A |
After     | - A A A | A B B B | B A A A |
```

Same image, same code, same rows assigned to each thread. Shifting the image over by one row took the runtime from 2.31 ms to 14.10 ms.

The simplest way to avoid this in Rust is to use `image.split_at_mut(16)` and give each thread half the image. Even if the image starts at an awkward address, there's only one place where the two halves could share a cache line.

<details>
<summary>Run the benchmark</summary>

Save this as `false-sharing.rs`. It only uses the Rust standard library.

```rust
// rustc --edition=2021 -O false-sharing.rs && ./false-sharing
use std::{hint::black_box, thread, time::Instant};

type Row = [u8; 32];
const HEIGHT: usize = 32;
const PASSES: usize = 320_001;

#[repr(align(128))]
struct Buffer([Row; HEIGHT + 1]);

fn invert(rows: Vec<&mut Row>) {
    let mut rows = rows;
    for _ in 0..PASSES {
        for row in black_box(&mut rows[..]) {
            for pixel in row.iter_mut() {
                *pixel = 255 - *pixel;
            }
        }
    }
}

fn run(band: usize, offset: usize) -> f64 {
    let mut buffer = Buffer([[42; 32]; HEIGHT + 1]);
    let image = &mut buffer.0[offset..offset + HEIGHT];
    assert_eq!(image.as_ptr() as usize % 128, offset * 32);

    let mut a = Vec::new();
    let mut b = Vec::new();
    for (y, row) in image.iter_mut().enumerate() {
        if (y / band) % 2 == 0 {
            a.push(row);
        } else {
            b.push(row);
        }
    }

    let start = Instant::now();
    thread::scope(|s| {
        s.spawn(move || invert(a));
        s.spawn(move || invert(b));
    });
    let ms = start.elapsed().as_secs_f64() * 1000.0;
    assert!(image.iter().flatten().all(|&p| p == 213));
    ms
}

fn main() {
    let cases = [(1, 0), (2, 0), (4, 0), (4, 1), (HEIGHT / 2, 0)];
    let mut samples = [[0.0; 11]; 5];
    for round in 0..12 {
        for i in 0..cases.len() {
            let j = (i + round) % cases.len();
            let (band, offset) = cases[j];
            let ms = run(band, offset);
            if round > 0 {
                samples[j][round - 1] = ms;
            }
        }
    }
    for ((band, offset), mut times) in cases.into_iter().zip(samples) {
        times.sort_by(f64::total_cmp);
        println!("band={band}, offset={} B, median={:.2} ms, samples={times:.2?}", offset * 32, times[5]);
    }
}
```

</details>

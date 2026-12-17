# Arithmetic coding

A lossless file compressor in C++ that uses arithmetic coding. It compresses any file byte by byte and decompresses it back to an identical copy. Made for the *Računalniška multimedija* course in my master's at FERI, University of Maribor.

No libraries apart from the C++ standard library: the coder, the bit-level reader and writer and the file format are all written by hand.

## Usage

```bash
./vaja1 c input.txt compressed.bin      # compress
./vaja1 d compressed.bin output.txt     # decompress
./vaja1 b results.csv file1 file2 ...   # benchmark, 100 runs per file
```

## How it works

**Model.** The compressor reads the file once and counts how often each of the 256 byte values appears. Every byte gets an interval whose width matches its frequency. This is a static order-0 model: it uses the same probabilities for the whole file and does not look at previous bytes.

**Coding.** The coder keeps a 32-bit interval `[low, high]`. For every byte the interval shrinks to that byte's part of it. When the interval falls completely into the lower or upper half, the coder writes the known bit and doubles the interval (E1 and E2). When it straddles the middle and sits inside the middle half, it is also doubled and the bit is remembered for later (E3), so the interval never gets too small to work with.

**File format.** The output starts with a header so the decoder can rebuild the same model:

| Field | Size |
|---|---|
| Number of bits used by the coder | 1 byte |
| Number of different byte values in the file | 2 bytes |
| The byte values themselves | 1 byte each |
| Frequency of each of those values | 4 bytes each |

The coded bits follow the header. The sum of the frequencies is the original file length, so the decoder knows when to stop.

## Results

Average of 100 runs per file. Every file decompresses to an exact copy of the original.

| File | Original | Compressed | Ratio | Compress | Decompress |
|---|---|---|---|---|---|
| `lorem.txt` | 39.6 KB | 20.5 KB | 1.93 | 2 ms | 14 ms |
| `alice30.txt` | 148.5 KB | 84.2 KB | 1.76 | 14 ms | 63 ms |
| `assassin.wav` | 288.8 KB | 149.9 KB | 1.93 | 25 ms | 203 ms |
| `lena.bmp` | 2.17 MB | 1.89 MB | 1.15 | 261 ms | 1061 ms |

![Compression ratio per file](results/chart_ratio.png)

Text and audio compress to about half their size. The image barely compresses, because its pixel values are spread over almost all 256 byte values, and an order-0 model can't use the fact that neighbouring pixels are similar.

Decompression is 4 to 8 times slower than compression. For every decoded byte the decoder searches the 256 intervals one by one to find the right symbol; a binary search over the cumulative frequencies would be the next improvement.

More charts are in [`results`](results/), and the full report (in Slovene) is [`docs/porocilo.pdf`](docs/porocilo.pdf).

## Building

Needs CMake and a C++20 compiler.

```bash
cmake -B build
cmake --build build
```

Or directly: `g++ -O2 -std=c++20 main.cpp ArithmeticCoder.cpp -o vaja1`

## Files

```
ArithmeticCoder.h/.cpp   compression and decompression
BitWriter.h, BitReader.h reading and writing single bits
main.cpp                 command line and benchmark
testne_datoteke/         test files
rezultati/               benchmark results and charts
```
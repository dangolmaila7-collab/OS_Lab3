# OS Lab 3: Data Types and OS Memory Management

Practical C programs exploring system data type sizes and process virtual memory segments on 64-bit Kali Linux.

## Contents
- `datatype_sizes.c` — **Lab 1:** Prints the byte sizes of `char`, `int`, `float`, `double`, `long`, `unsigned int`, and `long long` using `sizeof()`.
- `memory_segments.c` — **Lab 2:** Maps and prints virtual memory addresses for Data, BSS, Stack, and Heap variables, and calculates the address gap between Stack and Heap.

## How to Compile and Run

### Lab 1: Data Type Size Exploration
```bash
gcc datatype_sizes.c -o datatype_sizes
./datatype_sizes
```

### Lab 2: Memory Segment Address Mapping
```bash
gcc memory_segments.c -o memory_segments
./memory_segments
```

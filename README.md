
# MWBAH: Modified Weight-Balanced Adaptive Huffman Coding

A novel adaptive data compression algorithm addressing key limitations 
of the classical FGK approach — skewed frequency distribution handling 
and high rebalancing overhead.

## 📄 Research Paper
Published preprint: [doi.org/10.5281/zenodo.20583759](https://doi.org/10.5281/zenodo.20583759)

## 🔍 What is MWBAH?
MWBAH (Modified Weight-Balanced Adaptive Huffman) improves on the 
standard FGK algorithm through three mechanisms:

- **Frequency Bias Correction (FBC)** — initializes encoding with 
  scaled language model priors to handle skewed early distributions
- **Weight-Balanced Rebalancing Heuristic (WBRH)** — lazy rebalancing 
  with threshold τ to reduce unnecessary tree restructuring
- **Escape Symbol Optimization (ESO)** — dynamically adjusts NYT node 
  code length based on alphabet coverage ratio

## 📊 Results
| Input Type | Static Huffman | FGK | MWBAH |
|------------|---------------|-----|-------|
| English Text | 2.71 bpc | 2.65 bpc | 2.48 bpc |
| Skewed Symbols | 2.89 bpc | 2.74 bpc | 2.31 bpc |
| Repetitive Data | 1.20 bpc | 1.18 bpc | 0.97 bpc |

- **6.8% avg. compression ratio improvement** over standard FGK
- **34% reduction** in rebalancing operations

## 🛠️ Tech Stack
- Language: C++
- Concepts: Binary Trees, Huffman Coding, Data Compression

## 🚀 How to Run
```bash
g++ -o mwbah main.cpp
./mwbah input.txt output.bin
```

## 👥 Authors
- Aarushi Sharma — VIT Vellore
- Aayush Patil — VIT Vellore  
- Ashmita Dasgupta — VIT Vellore

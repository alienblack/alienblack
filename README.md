## Hi, I'm Rishank

```cpp
struct Rishank {
    std::string_view role    = "Software Engineer";
    std::string_view base    = "Melbourne, Australia";
    std::string_view degree  = "Master of Computer Science, Adelaide University";
    std::array<std::string_view, 3> focus = {
        "performance-sensitive C++",
        "algorithms and combinatorial optimisation",
        "systems and network security"
    };
};
```

---

### 🚀 Main project: Market Data Engine

A C++20 engine for replaying a full NASDAQ ITCH 5.0 trading day. It parses the binary feed in place, rebuilds the order book of every stock and streams each best bid and ask change to a market-making strategy thread through a lock-free single-producer, single-consumer queue. The per-message path is free of heap allocation (open-addressing hash map and memory pool), and every book is checked against a reference implementation.

*The repository is private for now and will be made public soon.*

### ⚡ Algorithms and optimisation

| Project | What it does |
| --- | --- |
| [**CherryPicker**](https://github.com/alienblack/CherryPicker) | Exact solver for the PACE 2026 challenge on Rooted Maximum Agreement Forest, an NP-hard problem from phylogenetics. Reduction rules and cluster decomposition shrink each instance, and a SAT model proves the answer is optimal. **Ranked 9th overall.** |
| [**MAFia**](https://github.com/alienblack/MAFia) | Heuristic solver for the same challenge. A destroy-and-repair search keeps every forest valid, then a 0-1 set-partitioning model recombines the best pieces, with LP-dual pricing to generate missing ones. **Ranked 9th overall.** |
| [**GasOptiScan**](https://github.com/alienblack/GasOptiScan) | Decompiles EVM bytecode into control-flow graphs and detects loops that can be fused to save gas. The code behind my IEEE ETNCC 2023 paper. |

### 📈 Quant and data

| Project | What it does |
| --- | --- |
| [**Intraday Momentum (SPY)**](https://github.com/alienblack/Intraday-Momentum-Strategy-SPY-ETF-Python-) | Event-driven backtester on 1-minute SPY data with time-of-day noise bands, VWAP trailing stops and volatility-targeted sizing. Reports Sharpe, max drawdown and alpha/beta. |
| [**team19-asset-data**](https://github.com/alienblack/team19-asset-data) | SA Power Networks capstone that I led. An imputation benchmark over about 1.5M values, a Gaussian mixture (EM) imputer and a split-conformal confidence layer with a 90% coverage guarantee. |
| [**LLM phishing fairness**](https://github.com/alienblack/llm-phishing-fairness-evaluation) | Audit of 15 open-weight LLMs for bias in phishing-susceptibility judgements. Statistical tests found a significant persona-order bias. |

### 🔐 Security

| Project | What it does |
| --- | --- |
| [**SOCP v1.3 chat**](https://github.com/alienblack/socp-v1.3-team-codinggeeks) | Team project: a decentralised, end-to-end encrypted chat system over WebSockets, with peer discovery, presence gossip and file transfer. Includes deliberately planted and documented vulnerabilities for a red-team exercise. |
| [**PcapParser**](https://github.com/alienblack/PcapParser) | Parses PCAP captures and extracts IP addresses, URLs and hashes into JSON, CSV or plain text. |
| [**Evil Twin lab**](https://github.com/alienblack/Evil-Twin-captive-portal-) | Wi-Fi security lab that recreates an evil-twin access point with a captive portal, to show how these attacks work and why they are hard to spot. |

---

### 🛠 Toolbox

`C++` · `Python` · `Linux` · `Bash` · `Git` · `CMake` · `Docker` · `SAT` · `ILP` · `NumPy` · `pandas` · `PyTorch` · `SQL`

### 📫 Contact

[rishankgoyal.dev](https://rishankgoyal.dev) · hi@rishankgoyal.dev · [LinkedIn](https://www.linkedin.com/in/rishank-goyal/)

# NVIDIA 6G Developer Journal

My learning journal and experiments in AI-native wireless networks, from the NVIDIA 6G Developer Program.

![NVIDIA 6G Developer Program](https://img.shields.io/badge/NVIDIA-6G%20Developer%20Program-76B900?style=for-the-badge&logo=nvidia&logoColor=white)
![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Status](https://img.shields.io/badge/Status-Learning%20in%20Public-blueviolet?style=for-the-badge)

![AI-RAN](https://img.shields.io/badge/Focus-AI--RAN%20%26%206G-0A66C2?style=flat-square)
![Sionna](https://img.shields.io/badge/Tool-Sionna-76B900?style=flat-square)
![Unofficial](https://img.shields.io/badge/Project-Unofficial-lightgrey?style=flat-square)
![Made in Zambia](https://img.shields.io/badge/Made%20in-Zambia-198754?style=flat-square)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow?style=flat-square)](LICENSE)
![Last commit](https://img.shields.io/github/last-commit/chishibekabwe7/nvidia-6g-developer-journal?style=flat-square&color=orange)
![Repo size](https://img.shields.io/github/repo-size/chishibekabwe7/nvidia-6g-developer-journal?style=flat-square&color=teal)

> **Disclaimer:** This is an unofficial personal learning project. It is not affiliated with, endorsed by, or sponsored by NVIDIA. NVIDIA, AI Aerial, Sionna and related names belong to their respective owners.

---

## About This Repository

 I recently joined the NVIDIA 6G Developer Program, which gives developers access to NVIDIA AI Aerial, the platform for building, simulating and deploying AI-native 5G and 6G networks.

The goal is to build real understanding step by step and to share it for other students who want to enter the field.

---

## Roadmap

- [ ] Set up the Python environment and repository structure
- [ ] Read the NVIDIA AI Aerial overview and documentation
- [ ] Join the Aerial Developer Forum and introduce myself
- [ ] Sionna basics: first link-level simulation
- [ ] Bit error rate (BER) experiment across modulation schemes
- [ ] Call an NVIDIA-hosted model from Python using the Public API Endpoints
- [ ] Explore Aerial Omniverse Digital Twin documentation
- [ ] Write a summary of what I learned and next steps

I will tick items off as I complete them.

---

## Repository Structure

```
nvidia-6g-developer-journal/
  README.md
  LICENSE
  requirements.txt
  .gitignore
  .env.example
  journal/
    (weekly entries, for example 2026-12-week-1.md)
  experiments/
    01-sionna-basics/
    02-ber-simulation/
    03-nvidia-api-demo/
  resources/
    (useful links, docs and tutorials I followed)
```

| Folder | Purpose |
|---|---|
| `journal/` | Short weekly entries: what I did, what I learned, what blocked me |
| `experiments/` | Runnable code and notebooks, one folder per experiment |
| `resources/` | Curated links and reading notes |

---

## Getting Started

### Prerequisites

- Python 3.10 or newer
- Git
- An NVIDIA account with access to the 6G Developer Program (only needed for the hosted API demo)

### Setup

```bash
# Clone the repository
git clone https://github.com/chishibekabwe7/nvidia-6g-developer-journal.git
cd nvidia-6g-developer-journal

# Create and activate a virtual environment
python -m venv .venv

# Windows
.venv\Scripts\activate
# macOS / Linux
source .venv/bin/activate

# Install dependencies
pip install -r requirements.txt
```

Each experiment folder has its own short README with specific run instructions. For Sionna, follow the current installation guide in its official documentation, since its requirements can change between versions.

### API Key Setup (for the hosted API demo)

The NVIDIA API key is private and must never be committed to this repository.

1. Generate a key in the NVIDIA NGC console under Identity & Access, then Service Keys.
2. Copy `.env.example` to `.env`.
3. Paste your key into `.env`.
4. Confirm that `.env` is listed in `.gitignore` before your first commit.

---


---

## Resources

- NVIDIA 6G Developer Program: https://developer.nvidia.com/6g-program
- NVIDIA AI Aerial (software, documentation and links to the official GitHub repositories): https://developer.nvidia.com/aerial
- Aerial Developer Forum (members only, log in with your NVIDIA account)

More resources are listed in the `resources/` folder as I find them.

---

## License

This project is released under the [MIT License](LICENSE). The license covers only the code and notes written for this repository. Third-party software, including Sionna and other NVIDIA libraries, remains under its own license.

---

## About Me

**Chishibe Kabwe **, BSc Information Systems student at Copperbelt University, Kitwe, Zambia, and freelance full-stack developer.

- GitHub: [chishibekabwe7](https://github.com/chishibekabwe7)
- LinkedIn: [Chishibe Kabwe](https://www.linkedin.com/in/chishibe-kabwe-7734502ab)
- Portfolio: [chishibes-portfolio.web.app](https://chishibes-portfolio.web.app)

[![GitHub](https://img.shields.io/badge/GitHub-chishibekabwe7-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/chishibekabwe7)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge)](https://www.linkedin.com/in/chishibe-kabwe-7734502ab)
[![Portfolio](https://img.shields.io/badge/Portfolio-Visit-76B900?style=for-the-badge)](https://chishibes-portfolio.web.app)

If you work in telecoms, AI or network engineering and have advice for a beginner, I would be glad to hear from you.

# Arcadia Finance Whitepapers

This repository contains the whitepaper for the Arcadia Finance Technology Stack.

## Overview

The Arcadia Financial Technology Stack is a novel on-chain architecture designed for efficient collateral management of margined positions. It consists of three protocols:

- **Arcadia Registry** - Core pricing and risk management logic
- **Arcadia Accounts** - Advanced user-controlled smart wallets for asset management
- **Generalized Creditor** - Interface for financial protocols with liabilities

## Building the Document

This whitepaper is written in LaTeX. To compile:

```bash
# Install LaTeX (e.g., texlive-full on Ubuntu/Debian)
sudo apt-get install texlive-full

# Compile the document
pdflatex main.tex
bibtex main
pdflatex main.tex
pdflatex main.tex
```

## Citation

```bibtex
@article{arcadia2024,
  title={The Arcadia Finance Technology Stack: A standardized on-chain architecture for collateral management},
  author={Smets, Thomas and Van Pee, Jasper and Ulu, Zeki Berk},
  year={2024},
  institution={Pragma Labs}
}
```

## License

See [LICENSE](LICENSE) for details.

## Links

- [Arcadia Finance](https://arcadia.finance)
- [Documentation](https://docs.arcadia.finance)

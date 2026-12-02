# Week 7 – Generative AI Programming Practical

## Experiment
Implement Scaled Dot-Product Attention and Multi-Head Attention from scratch using PyTorch.

## Files
- `main.py` – complete implementation and test code
- `requirements.txt` – Python dependency

## Requirements
- Python 3.9 or newer
- pip

## Run on Windows (VS Code / Command Prompt)

Open a terminal in this folder and run:

```bash
python -m venv .venv
.venv\\Scripts\\activate
python -m pip install --upgrade pip
pip install -r requirements.txt
python main.py
```

If PowerShell blocks activation, use Command Prompt, or run the script with:

```bash
.venv\\Scripts\\python.exe -m pip install -r requirements.txt
.venv\\Scripts\\python.exe main.py
```

## Expected output shapes
With the sample input sizes in `main.py`:
- Scaled attention output: `torch.Size([1, 3, 4])`
- Multi-head attention weights: `torch.Size([1, 2, 3, 3])`
- Multi-head attention output: `torch.Size([1, 3, 8])`

The tensor values will differ between runs because the inputs and model weights are randomly initialized.

## Notes
The implementation follows the practical handout's sequence: calculate QKᵀ, scale by √dₖ, optionally apply a causal mask, apply softmax, multiply by V, then split/join heads for multi-head attention.

# ⚗️ Retrosynthesis Pro

AI-Powered Retrosynthetic Analysis Tool.

## 🎯 Features

- **Multiple Backends**: IBM RXN API, Local ASKCOS, or Demo Mode
- **Visual Pathways**: Step-by-step synthesis routes
- **Search History**: Track all your analyses
- **Quick Examples**: Pre-loaded compound library

## 🔧 API Options

### Option 1: IBM RXN API (Best Accuracy ~85%)
1. Sign up at https://rxn.res.ibm.com
2. Get API key
3. Enter in sidebar

### Option 2: ASKCOS (Free, ~80% accuracy)
```bash
pip install askcos
conda install -c conda-forge rdkit
askcos-server
```

### Option 3: Demo Mode (Free, no API)

## 🚀 Deploy

```bash
git add .
git commit -m "Retrosynthesis Pro"
git push
```

Then deploy on Streamlit Cloud!

## ⚠️ Accuracy Note

No retrosynthesis tool is 100% accurate. Best available:
- IBM RXN: ~85%
- ASKCOS: ~80%
- Demo: N/A (shows example pathways)

## 📊 Comparison

| Tool | Accuracy | Cost |
|------|----------|------|
| IBM RXN | ~85% | $500/mo |
| ASKCOS | ~80% | Free |
| Our Demo | N/A | Free |

## 📜 License

Internal Use - Research Platform

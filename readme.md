# Dataset Setup

## 📁 Required Data

### 1. Music Data - Mozart MIDI Corpus

**Location:** `data/music/mozart/`

**What you need:**
- 15-25 Mozart MIDI files (.mid format)
- Download from:
  - [Classical Archives](https://www.classicalarchives.com/)
  - [Piano MIDI](http://www.piano-midi.de/)
  - [MIDI World](http://www.midiworld.com/)

**Search for:** "Mozart piano sonata", "Mozart symphony"

**File structure:**
data/music/mozart/
├── mozart_k545_1.mid
├── mozart_sonata_16.mid
├── mozart_symphony_40.mid
└── ...
---

### 2. Text Data - Penn Treebank

**Location:** Auto-downloaded by torchtext

**No manual download needed!** The notebook will automatically download it when you run:

from torchtext.datasets import PennTreebank
train_iter = PennTreebank(split='train')

---

## ✅ Verification

Check if data is ready:

import os

Check MIDI files
midi_files = os.listdir('data/music/mozart')
print(f"Found {len(midi_files)} MIDI files")

You should have **at least 15 MIDI files** for good training results.

---

## 🐛 Troubleshooting

**Issue:** Can't find MIDI files  
**Solution:** Make sure files end with `.mid` extension

**Issue:** Penn Treebank download fails  
**Solution:** Check internet connection, torchtext will auto-retry

---

Need help? Open an issue or check the main [README](../README.md).

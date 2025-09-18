# EmotiCode: Multi-Script Emotion Classification

## Competition Overview

- **Competition:** EmotiCode - Multi-Script Emotion Classification in Low-Resource Languages  
- **Participant ID:** 21F2000400  
- **Final Rank:** 28/48 (Top 58%)  
- **Final Score:** 0.23392 (Macro F1-Score)  
- **Model Used:** Google Gemma-3-1B-IT (Mandatory)  

## Problem Statement

This competition focused on emotion classification across three low-resource languages:

- **Santali** (Ol Chiki script)
- **Kashmiri** (Arabic script) 
- **Manipuri** (Meitei Mayek script)

**Target Emotions:** fear, happy, surprise, sad, anger, disgust

## Dataset Statistics

- **Training Set:** 7,176 samples
- **Validation Set:** 2,392 samples  
- **Test Set:** 2,392 samples

### Class Distribution (Training)
- Fear: 1,640 (22.9%)
- Happy: 1,225 (17.1%)
- Surprise: 1,132 (15.8%)
- Sad: 1,122 (15.6%)
- Anger: 1,097 (15.3%)
- Disgust: 960 (13.4%)

## Approach

### 1. Script Detection and Language-Specific Processing

```python
def detect_script(text):
    # Comprehensive character set detection for:
    # - Santali (Ol Chiki): ᱚᱛᱜ...
    # - Kashmiri (Arabic): آاب...  
    # - Manipuri (Meitei Mayek): ꯀꯁꯂ...
```

### 2. Few-Shot Learning with Enhanced Prompting

The core innovation was creating contextually aware prompts with script-specific examples:

```python
def create_enhanced_prompt(text, script=None):
    # Script-specific few-shot examples
    examples = {
        'santali': [
            ('ᱤᱧ ᱟᱹᱰᱤ ᱱᱩᱠᱤᱭᱟᱹᱧ ᱾', 'happy'),
            ('ᱵᱷᱚᱭ ᱞᱟᱹᱜᱤᱫ ᱛᱮ ᱤᱧ ᱪᱤᱱᱛᱟᱹᱭ ᱛᱟᱦᱮᱸᱱ', 'fear'),
            # ... more examples
        ],
        # Similar for kashmiri and manipuri
    }
```

### 3. Enhanced Fallback System

When the model failed to generate proper predictions, an intelligent fallback system was implemented:

- Script-specific keyword matching
- Linguistic feature analysis (text length, punctuation patterns)
- Cultural context consideration

### 4. Technical Implementation

- **Model:** Google Gemma-3-1B-IT with float16 precision
- **GPU Optimization:** CUDA memory management and batch processing
- **Generation Parameters:**
  - max_new_tokens: 3
  - temperature: 0.01
  - repetition_penalty: 1.1

## Results Analysis

### Validation Performance
- **Overall Accuracy:** 24.04%
- **Macro F1-Score:** ~0.24

### Per-Emotion Performance
- Fear: 44.51% (Best performing - most common class)
- Sad: 39.73% 
- Disgust: 17.45%
- Happy: 15.97%
- Surprise: 8.49%
- Anger: 8.20% (Worst performing)

### Key Observations

1. **Class Imbalance Impact:** Model heavily biased toward predicting "fear" and "sad"
2. **Script Challenges:** Mixed performance across different scripts
3. **Limited Context:** 1B parameter model struggled with nuanced emotion understanding

## Challenges Faced

1. **Model Size Limitations:** Gemma-1B-IT vs. larger models used by top performers
2. **Low-Resource Languages:** Limited training data and linguistic resources
3. **Cross-Script Generalization:** Different writing systems require different approaches
4. **Emotion Subjectivity:** Cultural variations in emotional expression

## Lessons Learned

1. Few-shot learning can be effective but requires careful prompt engineering
2. Script detection is crucial for multi-script emotion classification
3. Fallback systems are essential when working with smaller models
4. Class imbalance significantly impacts performance in emotion classification

## Future Improvements

1. **Fine-tuning:** Implement LoRA/QLoRA fine-tuning instead of just prompting
2. **Data Augmentation:** Generate synthetic examples for underrepresented classes
3. **Ensemble Methods:** Combine multiple Gemma model variants (allowed by rules)
4. **Cross-lingual Transfer:** Leverage similarities between related languages
5. **Better Prompt Engineering:** More sophisticated prompt templates

## Technical Stack

- **Framework:** PyTorch, HuggingFace Transformers
- **Hardware:** Tesla P100-PCIE-16GB (Kaggle)
- **Languages:** Python
- **Key Libraries:** pandas, torch, transformers

## Repository Structure

```
IIT-Madras-NLP-EmotiCode-Challenge/
├── NPPE1.ipynb                 # Main solution notebook
├── README.md                   # This file
├── requirements.txt            # Dependencies
├── data/                       # Data files (not included)
│   ├── competition_train.csv
│   ├── competition_val.csv
│   ├── competition_test.csv
│   └── sample_submission.csv
└── outputs/
    └── submission.csv          # Final submission
```

## Competition Context

### Top Performers (0.60+ F1-Score)
- Likely used fine-tuning approaches
- May have implemented sophisticated prompt engineering
- Possibly leveraged external linguistic resources

### Mid-tier Performance (0.20-0.40)
- Mix of prompting and basic fine-tuning
- Various fallback strategies
- Script-aware preprocessing

## Files

- **NPPE1.ipynb** - Main solution notebook with complete implementation
- **requirements.txt** - All dependencies required to run the solution
- **outputs/submission.csv** - Final competition submission file

## Key Contributions

1. **Script Detection System** - Novel approach to identify Santali, Kashmiri, and Manipuri scripts
2. **Cultural Context Integration** - Script-specific examples and keywords
3. **Robust Fallback Mechanism** - Multiple layers of prediction when model fails
4. **Memory-Optimized Implementation** - Efficient GPU usage for large-scale inference

---

*This solution demonstrates the challenges and opportunities in low-resource language emotion classification using constrained model architectures. While achieving mid-tier performance, it highlights the importance of fine-tuning approaches for future competitions.*

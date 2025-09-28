# Flux LoRA Training Experiments

[![Python 3.8+](https://img.shields.io/badge/python-3.8+-blue.svg)](https://www.python.org/downloads/)
[![ComfyUI](https://img.shields.io/badge/ComfyUI-Latest-green.svg)](https://github.com/comfyanonymous/ComfyUI)
[![Flux](https://img.shields.io/badge/Flux-1.0-orange.svg)](https://github.com/black-forest-labs/flux)

Custom LoRA fine-tuning experiments using Flux models with multi-resolution training on Vast.ai infrastructure.

## Overview

This project demonstrates end-to-end LoRA training workflows for character-specific and style-specific generation using FLUX.1-dev. Includes complete pipelines for dataset preparation, automated captioning, multi-resolution training, and validation sampling.

## Technical Stack

- **Base Model**: [FLUX.1-dev FP8](https://huggingface.co/lllyasviel/flux1_dev/blob/main/flux1-dev-fp8.safetensors) quantized
- **Text Encoder**: T5-XXL FP8 (`t5xxl_fp8_e4m3fn.safetensors`)
- **VAE**: [Flux VAE](https://huggingface.co/black-forest-labs/FLUX.1-dev/blob/main/ae.safetensors)
- **Training Framework**: [ComfyUI-FluxTrainer](https://github.com/kijai/ComfyUI-FluxTrainer)
- **Infrastructure**: Vast.ai ComfyUI + FLUX template
- **Captioning**: BLIP for automated dataset labeling

## Datasets

### 1. Tom Cruise Character Dataset
- **Source**: Curated celebrity photos across different time periods
- **Processing**: BLIP captioning + manual quality filtering
- **Focus**: Facial features, expressions, iconic looks
- **Resolutions**: 512x512, 768x768, 1024x1024

### 2. Synthetic Female Character Dataset
- **Source**: AI-generated base character with variations
- **Processing**: Automated BLIP captioning pipeline
- **Focus**: Clothing styles, hairstyles, poses, backgrounds
- **Trigger Word**: Custom character identifier
- **Resolutions**: Multi-resolution training (512-1024px)

## Training Pipeline

### 1. Dataset Preparation
```bash
# BLIP captioning workflow
Input Images → BLIP Model → Raw Captions → Quality Filter → Final Dataset
```

### 2. Multi-Resolution Training
- **512x512**: High frequency details, facial features
- **768x768**: Balanced resolution for general features  
- **1024x1024**: Full detail preservation, backgrounds

### 3. Training Configuration
- **LoRA Rank**: 16
- **Learning Rate**: 4e-4
- **Optimizer**: CAME
- **Scheduler**: Constant
- **Batch Size**: 1
- **Steps**: 3000 (750 per validation checkpoint)
- **Precision**: BF16 + FP8 base model

### 4. Validation Sampling
- **Frequency**: Every 750 steps
- **Prompts**: 4 diverse test scenarios
- **Resolution**: 1024x1024
- **Steps**: 20 (Euler sampling)
- **CFG**: 3.0

## Infrastructure Setup

**Vast.ai Configuration:**
- GPU: RTX 4090 / A6000 (24GB VRAM minimum)
- Template: ComfyUI + FLUX.1 pre-configured image
- Models: Auto-provisioned via HuggingFace integration
- Storage: 50GB+ for datasets and checkpoints

**ComfyUI Workflow:**
- Based on kijai's FluxTrainer nodes
- Custom validation pipeline with step labeling
- Automated loss curve visualization
- Multi-stage training with intermediate saves

## Key Features

### Automated Captioning
- BLIP-2 integration for consistent labeling
- Caption preprocessing and quality filtering
- Custom trigger word injection

### Multi-Resolution Training  
- Progressive resolution training for better detail capture
- Optimal VRAM usage with FP8 quantization
- Batch size optimization per resolution

### Comprehensive Validation
- Real-time sample generation during training
- Step-labeled comparison grids
- Loss curve visualization and saving
- Automatic checkpoint management

### Memory Optimization
- FP8 base model (50% memory reduction)
- Gradient checkpointing enabled
- Optimized attention mechanism (SDPA)

## Results

### Training Metrics
- **Convergence**: Stable loss reduction over 3000 steps
- **Memory Usage**: ~18GB VRAM (FP8 optimization)
- **Training Time**: ~2 hours on RTX 3090
- **Checkpoint Size**: ~150MB per LoRA

### Quality Assessment
- Character consistency across poses and styles
- Trigger word activation reliability
- Style transfer capability while maintaining identity
- Multi-resolution coherence

## Usage

### 1. Dataset Preparation
1. Organize source images in dataset folders
2. Run BLIP captioning workflow in ComfyUI
3. Manual quality check and trigger word injection
4. Configure multi-resolution splits

### 2. Training Setup
1. Load ComfyUI-FluxTrainer workflow
2. Configure model paths and dataset locations
3. Set training hyperparameters
4. Define validation prompts

### 3. Training Execution
1. Initialize training with model loading
2. Execute multi-stage training loops
3. Monitor validation samples and loss curves
4. Save final LoRA checkpoint

### 4. Inference Testing
1. Load trained LoRA in ComfyUI inference workflow
2. Test with various prompts and trigger words
3. Evaluate quality and consistency

## Acknowledgments

Built upon [ComfyUI-FluxTrainer](https://github.com/kijai/ComfyUI-FluxTrainer) by @kijai for LoRA training workflows and Vast.ai's pre-configured ComfyUI + FLUX infrastructure template.

## Technical Notes

- **FP8 Quantization**: Reduces memory usage while maintaining quality
- **Multi-Resolution**: Improves detail capture across different scales  
- **CAME Optimizer**: Better convergence for LoRA training
- **Validation Pipeline**: Real-time quality monitoring during training

*Training artifacts and datasets not included due to storage constraints and instance termination.*
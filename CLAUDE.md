# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is an educational project building Vision-Language Models (VLMs) from scratch, structured as Jupyter notebooks. The notebooks progress from Vision Transformers (ViT) through multimodal architectures that combine vision and language.

## Development Setup

**Primary workflow: VS Code + Remote Jupyter Kernel**

Notebooks are edited locally in VS Code and executed on the P5 via a remote kernel connection. Outputs are saved in the local `.ipynb` file on save — no sync needed for day-to-day work.

1. Start Jupyter on P5 (SSH in first with `ssh-p5-ap-south-1`):
   ```bash
   source /opt/pytorch/bin/activate
   cd ~/mahajak-workspace/VLMFromScratch
   jupyter notebook --no-browser --ip=0.0.0.0 --port=8889
   ```

2. Port forward from Mac (separate terminal):
   ```bash
   export $(ada credentials print --provider conduit --account 199086640399 --role magnus-training-users --format env | xargs) && \
   aws ec2-instance-connect send-ssh-public-key \
     --instance-id i-0d0a09580b9f3a0b7 \
     --instance-os-user ubuntu \
     --ssh-public-key file:///tmp/temp_ec2_key.pub \
     --region ap-south-1 && \
   ssh -i /tmp/temp_ec2_key -L 8889:localhost:8889 -N ubuntu@65.2.170.61
   ```

3. In VS Code: open notebook → Select Kernel → Existing Jupyter Server → `http://127.0.0.1:8889`

Note: Port 8888 is typically in use — use **8889**.

**SSH key regeneration (after Mac reboot):**
```bash
ssh-keygen -t ed25519 -f /tmp/temp_ec2_key -N "" -q
```

## Collaboration Workflow with Claude

- **Explain in chunks:** When walking through code, go one chunk at a time and wait for "next" before continuing
- **Summary docs:** Each notebook should have a `XX_summary.md` with key concepts, formulas, intuitive explanations, and interview-ready answers
- **Push to GitHub:** After finishing a notebook/summary, commit and push
- **Notebook reading:** Claude can read local `.ipynb` files directly after the user saves in VS Code (outputs are stored locally)

## Key Technical Context

- Target hardware: P5.48xlarge with 8x H100 80GB GPUs
- Remote workspace: `/home/ubuntu/mahajak-workspace/VLMFromScratch/` on the P5 instance
- The P5 instance is shared with other teams — only work inside the mahajak-workspace folder
- Builds on concepts from GPTFromScratch (transformers, attention, training pipeline)

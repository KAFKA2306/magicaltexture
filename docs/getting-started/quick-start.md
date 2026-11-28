# Quick Start Guide

Get up and running with Magical Texture in just a few minutes! This guide will walk you through creating your first colored eye texture.

> **公開先の状態（2026-11-28確認）:** [GitHub Pages](https://kafka2306.github.io/magicaltexture/)はガイド（HTTP 200）、[Hugging Face Space](https://k4fka-magicaltexture.hf.space/)は画像処理アプリ（HTTP 503）です。SpaceはPython 3.13上で`pydub`が`audioop`をimportできず停止しています。復旧までは[READMEのローカル実行手順](https://github.com/KAFKA2306/magicaltexture#local-run)を利用してください。

このページのブラウザー操作手順は、起動中のアプリを対象にしています。公開Spaceが停止している間は、ローカルでアプリを起動してから手順を進めてください。

## What You'll Need

Before we start, make sure you have:

1. **An eye texture image** (PNG or JPG format)
2. **A mask image** (black and white - white areas will be colored)

!!! info "Don't have a mask?"
    Paint a quick mask by filling the iris area with white and everything else with black in your favourite image editor (Photoshop, Krita, Clip Studio, etc.). We keep the process lightweight so any editor that supports layers will work.

## Step 1: Upload Your Images

1. Open the Magical Texture application
2. Go to the **"🎯 Single Generation"** tab
3. Upload your **eye texture** to the left image box
4. Upload your **mask** to the right image box

!!! tip
    Your mask should have white areas where you want color applied (usually the iris) and black areas that should stay unchanged (pupil, sclera, eyelashes).

## Step 2: Choose Your Style

### Select a Color Palette
Click the **"🎨 Color Palette"** dropdown and pick your favorite:
- Try **🌸 Soft Blossom** for a gentle pink look
- Or **🌊 Ocean Depths** for dramatic deep blue eyes

### Pick an Effect Style  
Choose from three artistic modes:
- **Basic** - Simple, clean color change
- **Gradient** - Natural-looking with smooth transitions ⭐ **Recommended for beginners**
- **Aurora** - Magical shimmer effect

## Step 3: Generate!

Click the big **"🚀 Generate My Eye Color!"** button and wait a moment. Your colored eye texture will appear in the results section below!

## Step 4: Save Your Work

Right-click on the generated image and select **"Save image as..."** to download your new eye texture.

!!! success "Congratulations!"
    You've created your first magical eye color! 🎉

## Next Steps

Ready to do more? Try these:

- **Experiment with different colors** - Each palette creates a unique mood
- **Try the Aurora effect** - Perfect for fantasy or magical characters  
- **Create multiple variations** - Use the Batch Generation tab to make many at once
- **Add glow effects** - Enable emission masks for 3D applications

## Need Help?

- **Something not working?** Check our [FAQ](../faq.md)
- **Want to learn more about the algorithms?** Dive into the [Design Overview](../design.md)
- **Ready for advanced features?** Use the Batch Generation tab above to export multiple looks at once

Happy creating! ✨

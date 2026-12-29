<h1 align="center">Lumen Deck</h1>

<p align="center">An agent Skill for cinematic image generation, storyboards, and video-prompt planning, with a bundled offline HTML workspace.</p>

<p align="center"><a href="https://github.com/MohMan9/lumen-deck"><img src="https://img.shields.io/github/stars/MohMan9/lumen-deck?style=social" alt="GitHub stars"></a> <a href="https://github.com/MohMan9/lumen-deck/commits"><img src="https://img.shields.io/github/last-commit/MohMan9/lumen-deck" alt="Last commit"></a> <a href="https://github.com/MohMan9/lumen-deck/issues"><img src="https://img.shields.io/github/issues/MohMan9/lumen-deck" alt="Open issues"></a> <a href="https://github.com/MohMan9/lumen-deck"><img src="https://img.shields.io/github/languages/top/MohMan9/lumen-deck" alt="Top language"></a></p>

<p align="center"><img src="assets/fantasy-brand/fantasy-logo.png" alt="FANTASY logo" width="120"></p>

## Table of contents

- [Introduction](#introduction)
- [What it does](#what-it-does)
- [Features](#features)
- [Quick start and installation](#quick-start-and-installation)
- [Usage](#usage)
- [Configuration](#configuration)
- [Project structure](#project-structure)
- [Development](#development)
- [Contributing](#contributing)
- [License](#license)
- [Provenance and credits](#provenance-and-credits)

## Introduction

Lumen Deck is a directing-focused Agent Skill for the pre-production stage of image and video generation. It turns a story sentence, a character, a location, or a reference image into cinematic stills, triptych or nine-shot storyboards, and complete Chinese video prompts. Composition, camera position, light, color, film texture, and shot-to-shot continuity are planned in one workflow.

The Skill does the creative planning, prompt writing, and generation orchestration. Actual image or video generation is performed by whatever image or video backend your environment provides. The Skill does not bundle models, API keys, or a video generation service.

This repository mirrors the CINEMA DNA Skill (see [Provenance and credits](#provenance-and-credits)). The upstream documents the Skill as version 3.2.3.

## What it does

- Plans a story as a sequence of cinematic shots, with a clear reason for each camera position.
- Produces one still (single frame), a three-shot triptych, or a nine-shot storyboard.
- Writes complete Chinese video prompts with camera movement, action, light, sound, and end state.
- Checks continuity of characters, costumes, props, and space across shots.
- Provides an HTML workspace for viewing storyboards and prompts, with copy and TXT download.

| Output mode | Best for | Delivered as |
| --- | --- | --- |
| Single frame | Choosing one visual direction or key moment | 1 independent widescreen image |
| Triptych | Three information changes within one event | 3 independent shots and 1 vertical triptych |
| Nine-shot | A continuous action, relationship, or short scene | 9 shots, 3 triptychs, and a 3x3 overview |

When no count is given, the triptych is the default. Nine-shot is used only when requested.

## Features

- **Director-style shot design:** viewpoint, framing, blocking, camera path, and cut logic.
- **Chinese prompt templates:** every video prompt segment follows a fixed nine-section Chinese layout (see [Configuration](#configuration)).
- **Continuity tools:** story-state and asset-space references, plus a prompt structure checker.
- **Film look planning:** light, color, grain, and material choices. No LUT files or standalone filter engine are included.
- **Seedance 2.5 focus:** prompts are primarily adapted to Seedance 2.5. Other backends are adjusted to their actual capabilities.
- **Offline HTML workspace:** `examples/分镜与提示词.html` and a generator script that works with the Python standard library.
- **Nine-shot compositing:** a Python + Pillow backend and a PowerShell entry point for assembling existing shots into storyboard sheets.
- **Jimeng edition:** a separate Jimeng-oriented Skill folder with its own README, under [jimeng/](jimeng/README.md).
- **Chinese and English guides:** [README_EN.md](README_EN.md) covers the English overview.

### Example triptychs

| Family table, distance and gaze | Rainy stadium, body and pressure |
| :---: | :---: |
| ![Family table triptych](examples/apartment-family-table-triptych.jpg) | ![Rainy football triptych](examples/american-football-optical-pressure-triptych.jpg) |

## Quick start and installation

The Skill is named `cinema-dna-21x9x3`. Install it with the skills CLI, naming the skill explicitly:

```bash
npx skills add dacnay816y62-hub/cinema-dna-21x9x3 --skill cinema-dna-21x9x3
```

The upstream recommends installing and updating from the original repository. You can also download the repository as a ZIP and install it according to your assistant's skill rules. Keep the identifier `cinema-dna-21x9x3` when invoking the Skill.

Once installed, you can invoke it in a prompt:

```text
使用 $cinema-dna-21x9x3。
把“清晨，一位旅人隔着车窗看见即将离开的家乡”设计成三个连续电影镜头。
先给完整中文提示词，写清导演构图、运镜、光线、胶片质感与镜头衔接。
```

Optional dependencies for nine-shot compositing:

```bash
pip install -r scripts/requirements-storyboard.txt
```

## Usage

### Example requests

Triptych from a scene:

```text
使用 $cinema-dna-21x9x3。
清晨的老公寓，一家人已经开始吃饭，一个人却迟迟没有入座。
生成三个连续镜头，暖色自然光，人物始终在做事。
三个镜头要有不同的观看位置，保留独立源图，再拼成纵向三联。
```

Prompts only, with no image generation:

```text
使用 $cinema-dna-21x9x3。
设计一组雨中赛车的三联镜头，强调速度、视线阻挡和赛场压力。
只给精简的中文镜头说明与完整中文提示词，不生成图片。
```

Fixing a single failed shot:

```text
第 5 镜的人物服装和第 1 镜不一致。
只修第 5 镜，保留它原有的剧情功能、动作、机位和光线。
其他镜头不重做，替换完成后重新拼版。
```

### Using the HTML workspace

Open `examples/分镜与提示词.html` in a browser after downloading and fully extracting the ZIP. The GitHub file view only shows source code. The workspace does not depend on a CDN and offers TXT download. It does not call a video model or submit paid jobs.

Maintainers can rebuild a

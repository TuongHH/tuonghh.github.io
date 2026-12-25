---
layout: post
title: "3D Artifact Reconstruction and Virtual Museum"
category: 3D Computer Vision
date_label: July 2024
permalink: /blog/artifacts/
image: /assets/images/blog/artifacts/thumbnail.jpg
excerpt: Turning phone photos of damaged artifacts into repaired 3D models you can visit in a virtual museum. Second prize at FPT Edu Hackathon 2024.
---

This project turns ordinary photos of damaged artifacts into repaired 3D models, then puts them in a virtual museum with an AI guide. Our team, akaDCI, won **second prize** in the national final of FPT Edu Hackathon 2024 in Quy Nhon.

The team: Ho Huu Tuong, Ly Duc Tin, Tran Van Bao Thang, Doan Quang Minh and Dao Ngoc Huy.

## Demo

<figure>
  <iframe src="https://www.youtube.com/embed/Rr8itC42qiw?si=mj-wotBc-9RFlp2c" title="3D artifact reconstruction project demo" loading="lazy" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>
  <figcaption>Walking through the virtual museum with the guide.</figcaption>
</figure>

## Why we built it

Artifacts are fragile. Moisture, heat and light wear them down, and handling or transport can crack or break them. A 3D copy keeps a record of each piece and lets people see it without touching it.

3D scanners can make these copies, but we wanted something cheaper and easier to use, so we started from phone photos and videos.

## How it works

![From photos to a virtual museum](/assets/images/blog/artifacts/pipeline.svg)
*Two ways in: photos of an artifact, or pieces of a broken one.*

### Choosing the right frames

A video has far more frames than we need, and many are blurry or nearly identical. We look for frames where the view changes, group the similar ones, and keep the brightest and sharpest from each group.

![Choosing keyframes from a video](/assets/images/blog/artifacts/keyframes.svg)
*Keyframe selection.*

### Repairing cracks

The system finds cracks and missing parts in the photos, then fills them in with inpainting before the 3D model is built.

![Cracks on a pottery pot being repaired](/assets/images/blog/artifacts/crack-repair.jpg)
*A 9th–11th century Kendy pot from Da Nang: original, during inpainting, and repaired.*

### Putting broken pieces together

When an artifact is in pieces, we work on the shape of the fragments instead:

1. **Split** each fragment's surface into facets.
2. **Describe** the shape of each facet.
3. **Match** fragments in pairs.
4. **Align** the matching pieces into one object.

![Fragments reassembled into a vase](/assets/images/blog/artifacts/reassembly.jpg)
*From fragments to the assembled shape and the final model.*

## The virtual museum

The finished models go into a 3D museum that runs in the browser. Visitors walk up to an artifact and ask the guide about it.

![Inside the 3D museum](/assets/images/blog/artifacts/museum.jpg){: loading="lazy"}
*Inside the 3D museum.*

<figure>
  <video controls playsinline muted loop preload="metadata" src="/assets/images/blog/artifacts/vr-view.mp4"></video>
  <figcaption>A bronze urn in the split-screen view for VR headsets.</figcaption>
</figure>

To improve the guide's answers, we worked on learning from feedback: visitors pick the better of two replies, and those choices are used to tune the model (RLHF). We also looked at using another LLM as the judge.

## Tech stack

| Part | Tools |
|---|---|
| AI | PyTorch, YOLO, Stable Diffusion, LangChain, Azure OpenAI |
| Training | Vertex AI, TensorBoard |
| Backend | FastAPI, Pydantic, Uvicorn, NGINX |
| Data | Elasticsearch, Redis, Qdrant, Azure Blob Storage |
| Frontend | React, Three.js |
| Deployment | Docker, Travis CI, Azure VMs and AKS |

## What's next

Difficult photos are still the main challenge: uneven lighting, reflections from glass cases, blur and camera calibration.

## At the hackathon

![Our team receiving second prize on stage](/assets/images/blog/artifacts/award.jpg){: loading="lazy"}
*Receiving second prize at the national final.*

![Our team at FPT Edu Hackathon 2024](/assets/images/blog/artifacts/team.jpg){: loading="lazy"}
*In Quy Nhon, July 2024.*

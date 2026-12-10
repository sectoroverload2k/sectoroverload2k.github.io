---
title: "Slootia"
description: "AI influencer designer for brands and agencies: one consistent face, a backstory, a routine and a list of what they can promote"
icon: "person-bounding-box"
demo: "https://slootia.com"
image: "/images/projects/slootia.jpg"
featured: true
weight: 15
cardTags: ["AI", "3D", "SaaS"]
tech:
  - "Cloudflare Workers"
  - "Hono"
  - "Three.js"
  - "glTF / MakeHuman"
  - "Cloudflare R2"
  - "OpenAPI"
---

## Overview

Slootia is an AI influencer designer for ad agencies, marketing teams and creators. You draft a character the way you would in a game character editor, then lock one face that every later photo and video is held to. Each character gets a spec sheet, a backstory, a current life and a calendar that decides what gets made and when. A Triton Agency brand.

## How It Works

- **Draft**: pick gender, build, face, hair, eyes and wardrobe from tiles and sliders while a low-poly wireframe updates live, at no cost per change. Available now as an early preview.
- **Render**: generate candidate photos guided by the wireframe's proportions, pose and framing. In development.
- **Lock**: choose one face and turn it into a multi-angle reference sheet for consistent output. In development.

## Under the Hood

- Draft figure built from the CC0 MakeHuman base mesh: a custom pipeline reads MakeHuman's formats and writes binary glTF directly, with no Blender
- Morph targets named for the designer's sliders, and every hair, outfit and shoe re-fitted to each morphed body
- Split into small services behind `api.slootia.com` (catalog, characters, projects, directory), sharing OpenAPI conventions and lint rules
- Generated media stored in R2 and served from a CDN
- A proof-of-concept shared 3D world where characters find their way around, keep their distance, notice each other and talk

## House Rules

Adults only, published content labeled as AI, and a real person's likeness used only with their verified consent.

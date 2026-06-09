---
layout: page
title: Owner Action Checklist
---

# Owner Action Checklist

Some discoverability actions are GitHub repository settings rather than files. They are documented here so the Owner can apply them after reviewing the branch.

## Repository Description

```bash
REPO=Chihvane/persistent--multi-agent--constitutional-runtime-kernel--mission-kernel

gh repo edit "$REPO" \
  --description "Constitutional Runtime - a governed runtime architecture for persistent multi-agent AI: mission ownership, authority, evidence gates, audit receipts, and lawful closure as explicit runtime objects. Public whitepaper + essay series."
```

## Topics

```bash
REPO=Chihvane/persistent--multi-agent--constitutional-runtime-kernel--mission-kernel

gh repo edit "$REPO" \
  --add-topic ai-agents \
  --add-topic multi-agent-systems \
  --add-topic ai-governance \
  --add-topic ai-safety \
  --add-topic llm \
  --add-topic agent-architecture \
  --add-topic agentic-ai \
  --add-topic whitepaper \
  --add-topic ai-alignment \
  --add-topic runtime-architecture
```

## Social Preview

TODO(owner): In GitHub repository settings, upload `assets/social-preview/og.png` as the custom social preview image.

## Releases

TODO(owner): After reviewing release assets, create tagged GitHub Releases for published chapters. Chapter 1 can attach both final PDFs. Chapter 2 should wait until the Owner decides whether a canonical PDF is needed for v7.3.

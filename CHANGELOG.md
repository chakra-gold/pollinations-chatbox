# Changelog

All notable changes to this project are documented here, following [Keep a Changelog](https://keepachangelog.com/en/1.1.0/). There are no tags or releases; `package.json` is at 0.1.0.

## [2025-01-06]

### Added

- Chat interface with header, chat area, input area, share popover, cookie consent and footer, built on Next.js 14, Tailwind CSS and shadcn/ui.
- `POST /api/messages`: text replies from Pollinations' text endpoint and image generation through Pollinations' image endpoint (1024×1024, random seed, selectable model); invalid `type` returns 400.
- Page metadata and social images.

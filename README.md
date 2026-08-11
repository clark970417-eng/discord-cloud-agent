# Discord Cloud Agent

A standalone Discord cloud agent for AI companion projects. It provides Discord chat integration, music playback controls, Spotify Connect helpers, scheduled check-ins, health monitoring, and cloud deployment files.

## Features

- Discord bot runtime built with TypeScript and `discord.js`
- Voice and music playback support through Discord voice channels
- Spotify Connect helper logic for remote music control
- User check-in and reminder utilities
- Cloud deployment examples for Docker, Render, Google Cloud, and Linux systemd
- Health-check endpoints and failover scripts for long-running deployments
- Unit tests for core runtime, music, favorites, check-ins, and identifier parsing

## Why this module exists

This repository separates the cloud communication layer from a larger desktop AI agent project. It is intended as a reusable reference for building Discord-connected AI assistants that can stay online outside the desktop app.

## Tech stack

- TypeScript
- Node.js
- Discord.js
- `@discordjs/voice`
- Docker / systemd deployment examples

## Getting started

```bash
npm install
npm run build
npm test
```

Create an environment file from `.env.example`, then run:

```bash
npm run dev
```

## Notes

This module does not include private tokens or production credentials. You need to provide your own Discord bot token, application settings, and optional music service credentials.

## License

MIT

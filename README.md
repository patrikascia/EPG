# TV Guide & Player

A small React + TypeScript prototype for browsing a TV guide and watching live TV. Built with Vite and Shaka Player.

## Getting started

You'll need Node.js and npm.

```bash
npm install
npm run dev
```

Open [http://localhost:5173](http://localhost:5173) in Chrome or Edge.

To check the project:

```bash
npm run lint
npm test
npm run build
```

## What works

- **TV guide:** Browse programmes, switch between yesterday, today and tomorrow, and filter by category.
- **Channel management:** Drag and drop channels to reorder them.
- **Programme actions:** Select programmes, watch live TV, set reminders and explore recommendations.
- **Live player:** Watch the live test stream on Test Channel, with playback controls, a time-shift scrubber and frame previews.
- **Player settings:** View available audio and subtitle options.
- **Demo features:** Recommendations, popularity rankings and reminders are simulated locally.

## What doesn't work yet

**Recording playback is blocked by DRM.** The sample recording is encrypted with Widevine and no licence server is configured, so the player explains that it can't be decrypted. To enable playback, configure a compatible recording stream and its Widevine licence server URL, and the app will request the licence through Shaka Player.

Reminders aren't connected to a real notification service, and the guide currently uses mock programme schedules. Only Test Channel has a stream: the public [DASH-IF live test stream](https://livesim2.dashif.org/). The sample recording is a public Widevine test clip from the Shaka Player demo assets.

## What I'd improve next

1. **Fix recording playback** by integrating the required DRM licence service and testing it with a proper recording.
2. **Polish the design** with more consistent styling and improved visual details.
3. **Improve the day selector** so it's more visible and easier to discover, since switching between days is a key part of the guide.
4. **Add a welcome wizard** for first-time users, briefly explaining the main features and helping them discover programme selection, reminders and recommendations.
5. **Add an in-player EPG** so users can browse the TV guide, see what's currently playing and navigate to other programmes without leaving the player.

## Tech stack

React · TypeScript · Vite · Shaka Player · MPEG-DASH

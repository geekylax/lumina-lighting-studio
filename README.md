# LUMINA // Studio: light a room before you buy a single fixture

An interactive lighting board for interior designers. Switch each fixture on or off, dim it, change its source (tungsten, neon, LED) and colour, try client presets, and drag a before/after split. All of it runs on one photo of the room.

**Live:** https://geekylax.github.io/lumina-lighting-studio/

## How it works

1. One photo of the room with **every light off** (`assets/base-off.png`).
2. One image edit per fixture with **only that light on**, made with Nano Banana Pro (Gemini 3 Pro Image), keeping the camera, walls and furniture locked (`pass-tungsten`, `pass-neon`, `pass-track`, `pass-lamp`).
3. In the browser, each pass minus the base gives that light's contribution. The page adds those contributions together, scaled by the dimmer and tinted by the colour you pick. It's the same idea as LightMix in V-Ray or Corona, done with generated images instead of a render farm.

Because the images are AI edits, they show what a scheme *could* look like for a client. They are not a photometric calculation.

## Use your own room

Open the "OpenRouter / AI Studio" tab, paste **your own** key (OpenRouter `sk-or-…` or Google AI Studio `AIza…`), upload a photo and generate the passes. The key is typed in at run time and sent only to OpenRouter or Google from your browser. It isn't saved and isn't in this repo.

Built with Google AI Studio (Gemini) and Nano Banana Pro · by [@geekylax_ai](https://www.instagram.com/geekylax_ai/) · 100 Days of GenAI

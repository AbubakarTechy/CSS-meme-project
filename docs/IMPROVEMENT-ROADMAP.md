# Next Iteration Plan — CSS Meme Project

This plan keeps the poster's original single-focus layout while making it easier to use on different screens and for assistive technology.

## Priorities
1. **Image accessibility:** Give the poster image concise, meaningful alternative text. If the image is purely decorative, use an empty alt attribute instead.
2. **Small-screen layout:** Use a fluid container with a sensible max-width and side padding; verify the poster does not overflow at 320px.
3. **Typography:** Keep the headline readable at narrow widths and avoid fixed heights that clip text.
4. **Image behavior:** Use max-width: 100% and height: auto so the poster scales without distortion.
5. **Visual consistency:** Check spacing, border thickness, and font loading in current Chrome, Firefox, and Safari.

## Manual verification
- Resize from mobile to desktop widths.
- Zoom to 200% and confirm no horizontal scrolling.
- Disable external font loading and confirm the fallback remains readable.
- Check the image's alt text with a screen reader.

## Done when
The poster remains centered, readable, and fully visible on small screens, and its image has an appropriate text alternative.
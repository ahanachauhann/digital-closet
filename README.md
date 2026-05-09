# Digital Closet

A lightweight, browser-based wardrobe organizer. Upload photos of your clothes, generate random outfit combinations, and save the ones you love — all without an account or internet connection.

## Features

**My Closet**
- Upload a photo of any clothing item from your device
- Assign it a category: Top, Bottom, Shoes, Outerwear, or Accessory
- Optionally give it a name (e.g. "Blue linen shirt")
- Filter your closet by category
- Delete items you no longer own

**Outfit Generator**
- Randomly picks a top, bottom, and shoes from your closet
- Optionally layers in outerwear and accessories
- Regenerate as many times as you want
- Save outfits you like with one click

**Saved Outfits**
- Browse all your saved outfit combinations
- Each outfit is stamped with the date it was saved
- Delete outfits you no longer want

## How to use

1. Open `index.html` in any modern browser — no server needed
2. Go to **My Closet** and add at least one top, one bottom, and one pair of shoes
3. Switch to **Outfit Generator** and hit **Generate random outfit**
4. Save outfits you like and browse them anytime in **Saved Outfits**

## Technical details

- Pure HTML, CSS, and vanilla JavaScript — no frameworks, no build step
- All data stored locally in your browser via `localStorage`
- Images are compressed on upload (max 400px, JPEG at 75%) to keep storage usage low
- Supports light and dark mode automatically via `prefers-color-scheme`
- Icons from [Tabler Icons](https://tabler.io/icons)

## Browser support

Works in any modern browser (Chrome, Firefox, Safari, Edge). No internet connection required after the initial page load (icons are loaded from a CDN on first visit).

## Privacy

Everything stays on your device. No data is sent to any server.

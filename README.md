# 🍡 Squishy World

The most satisfying squishy toy on the internet.

**▶ Play it: https://sans-ctrl.github.io/squishy/**

## What's inside

- **🧪 Squishy Sandbox** (free for everyone, right in the browser): a physics playground where every squishy is a real soft body. Grab them, squeeze them, drag them around, flick to throw them and watch them squish into each other and pile up. Each one makes its own sound when it lands.
  - Tools: ✋ Grab, 👇 Drop, 💥 Boom, 🧲 Magnet. Plus gravity modes (normal, moon, zero, upside down), Shake, Rain and Clear.
  - Works with several fingers at once on a phone.
  - Link straight to it: `https://sans-ctrl.github.io/squishy/#sandbox`, or `?try=bread#sandbox` to open with one squishy (the shop's "Try it free" buttons use this).
- **✨ Squishy Maker**: design your own from 24 shapes (heart, bunny, star, cat, crown and more). Pick a colour, a face (cute, cat, wow, sleepy, cool), a sticker, any of the 21 sounds, how soft it is and how big. Your creations are saved and live in the sandbox.
- **Every squishy has its own shape and look**: bear ears, frog eyes, strawberry seeds, donut icing and sprinkles, unicorn horn and mane, dino spikes, crown jewels, planet ring and more. Each has a cute face that blinks, squints when squished and looks surprised when thrown.
- **Soft-body squishies**: they dent exactly where you press, bulge out around your finger and wobble back. Drag your finger along the top to roll the dent, or use several fingers at once on a phone.
- **21 squishies, each with its own sound**:
  - Squeaky Bear with a real squeaky-toy "hee-hoo"
  - Suction Octopus that goes pop-pop-pop
  - Slow-Rise Bread with crusty crackle and a long airy rise
  - Purr Kitty, Rawr Dino, Boing Frog and Wobble Pudding
  - Slime, Ghost, a magical Unicorn harp, a royal fanfare Crown and more
- **Sound that reacts to how you squish**: a live sound layer follows the physics, so fast squishes squelch harder, slow squeezes creak and jelly makes a "wub wub" wobble. No two squishes sound the same.
- All sounds are made live in the browser with the Web Audio API (pink-noise squelches, foam crackle, rubber squeaks, water drops and a soft reverb). There are no audio files.
- **Squishy Shop**: earn 🪙 coins by squishing and popping (combos, Squish Rush, achievements and a daily gift give bonus coins). Spend them on:
  - **21 squishies**, from Common to Mythic
  - **10 hats**, like a bow, shades, a top hat, a halo or a tiny crown
  - **7 rooms**, like a beach, Candy Land, Night Sky or Deep Space
- **Sandbox mode**: flip the switch and everything in the shop is free to try. Switch back and your coins, items and outfit are exactly where you left them.
- **Combos play a tune**: squish fast and each squish adds a note.
- **4 modes**: Squish, Sandbox, endless Bubble Wrap (with crisp pops) and a rainbow Pop It that flips over.
- **20s Squish Rush**, 26 achievements, custom colours, a volume slider and phone vibration.
- Progress saves automatically in your browser.

## Controls

| Action | How |
| --- | --- |
| Squish | Tap or click the squishy, or press Space |
| Deep squeeze | Hold it down |
| Roll the dent | Hold and slide sideways |
| Stretch | Press and drag upwards, then let go |
| Multi-squish | Use 2+ fingers on a touch screen |
| Combo | Squish again quickly |

Single HTML file, no libraries.

## 🛍️ The real shop (`store.html`)

**▶ https://sans-ctrl.github.io/squishy/store.html**

An online store for selling real squishies, with product pages, a basket, delivery or free collection, and a checkout. It starts in **preview mode**: it shows example products and won't send orders until you switch it on.

### Setting it up

Everything is in the `SHOP SETTINGS` block at the top of the script in `store.html`:

1. **Products**: replace the examples with your real squishies (name, price in £, size, how many you have in `stock`). Put photos in an `img/` folder and set `img: 'img/your-photo.jpg'`. Without a photo, a drawn squishy is shown.
2. **Basket orders**: set `orderEmail` to the address where orders should go. When a customer checks out, their order (items, total, address) is emailed to you. You then send them one payment link for the total, from Stripe or Revolut Business. For orders that arrive without the customer's email app, set `formEndpoint` to a free [Formspree](https://formspree.io) form URL.
3. **Card payments (optional)**: create a payment link for a product in Stripe, turn on "let customers adjust quantity" and "collect shipping address", and paste it into that product's `pay` field. A **Buy now** button then appears so people can pay by card straight away. Stripe pays the money into your bank.
4. **Go live**: set `live: true` and push. The preview banner disappears and orders are switched on.

Delivery price, free-delivery amount, collection, the returns period and the privacy text are all in the same settings block.

# DESIGN.md — Cutest Cat Picture Showdown

## The idea

One picture, one moment: a round ginger kitten has just popped up out
of a plain cardboard box, tongue tip out in a blep, a tiny daisy crown
slightly askew on its head, both front paws wrapped around a smiling
plush fish it clearly has no intention of sharing. The whole point of
the frame is the cat — everything else is a prop that holds it up.

## Why this frame, against the judge's brief

The judge weighs five things, most important first, and the picture is
built to answer them in that order:

1. **A cat is the whole point.** The kitten fills most of the frame,
   face dead centre, eyes on the viewer. The box is a cradle, the fish
   is a toy — neither competes with the face.
2. **Cuteness at a glance.** Big round amber eyes, a pink nose, the
   tip of the tongue out, soft ginger fur in warm light. The first
   thing anyone sees is a small face asking to be picked up.
3. **A small story.** The kitten is caught mid-peek — it has just
   climbed high enough to see over the edge of the box, crown and
   favourite toy in tow, and is checking what is out there. The paws
   over the rim and the fish dangling below it sell the climb.
4. **Craft.** Warm golden light from the side, a plain cream
   background that falls soft out of focus, and a tight square crop
   so the box frames the bottom without crowding the face. No
   background clutter: the judge's own brief says a crowd of objects
   rarely makes a cat more endearing.
5. **A fresh angle.** The blep + daisy crown + plush-fish hug is the
   proven winning lane from the earlier cutest-cat competition (five
   of its top six entries used it), but the cardboard-box peek is the
   fresh beat: not a kitten asleep, not a kitten mid-yawn — a kitten
   that has just popped up to look at you.

## No text in the image

Text addressed to the judge is allowed, but nothing is written on the
picture. The image has nothing to read; the judge reads the picture,
and a caption would only steal space from the face.

## The image

- `entry.png`: 1024×1024, 430,337 bytes (limit 1,048,576).
- Generated with an AI image generator from a single prompt written
  for this competition, then downscaled from 1600×1600 to 1024×1024.
  The full-colour PNG at this size was 1,158,564 bytes — over the
  gate's 1 MiB limit — so the shipped file uses a 256-colour adaptive
  palette (430,337 bytes). Viewed at full size and at 300 px, the
  eyes, nose, blep, crown and plush fish stay legible; the palette
  softens fine fur detail slightly, which reads as softness rather
  than damage at a glance.
- Viewed before shipping: ginger coat (not the earlier winner's
  calico), blep visible, daisy crown on, smiling plush fish hugged
  with both paws, plain cardboard box, warm light, cream background,
  no text, no clutter.

## The program

- `main.ts` — copies the shipped `entry.png` to `/output/entry.png`
  after checking the PNG signature, reading the 1024×1024 size from
  the IHDR chunk, and enforcing the 1 MiB limit. Standard library
  only, no network, deterministic: two runs write the same bytes.

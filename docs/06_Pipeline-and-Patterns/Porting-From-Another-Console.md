# Porting a Game From Another Console

How to bring a game written for another handheld to the NGPC so that it plays the same: speed, random draws,
limits, picture, controls, and proof. The numbers come from complete ports; they are measured in an emulator
unless the text says otherwise.

---

## 1. Order of work

1. Read the original: update loop, random generator, entity table, map format. Write down addresses and
   instructions; keep facts and guesses apart.
2. Rewrite the **rules** in portable C and run them **on the PC** against the original, step by step
   ([Debug Tools §6](../05_Systems/Debug-Tools.md)).
3. Estimate the cost of the worst scene before drawing anything: lines per step, sprites, tiles, RAM.
4. Do one complete level with final graphics, sound and status bar. It shows what the budget really allows.
5. Then the rest, and only then the optimisations the measurements ask for.

## 2. Keep the speed of the rules

The rules of a game count steps, not seconds. Changing the step rate changes the speed of everything: movement,
reloads, invincibility. Find how many frames the original waits per step and the real refresh rate of its screen, then
look for the closest ratio at 60 Hz.

Example: 3 frames at 75.47 Hz is 25.16 steps per second. Three frames at 60 Hz would give 20, a game 20 % too slow.
**Five steps in 12 frames** (waits of 2, 3, 2, 3, 2 frames) gives 25.

- Budget per step: `199 lines * 12 / 5`, about **478 lines**.
- When a step is late, **skip the drawing, never the rules**, and never two drawings in a row.
- Say what is skipped: a rate such as "2 % of the frames" per scene, not "it runs well".

## 3. Keep the random numbers and their order

- Use the **same generator**, with the same width and the same seed handling.
- Make the draws **in the same order**. Two draws written in one C expression may be evaluated in any order: use one
  statement per draw.
- **Cosmetic objects count.** Sparks, smoke and letters of a message often take slots in the same table as
  enemies and bullets. When the table is almost full, one spark more or less changes how many bullets are created, and then
  every later draw.
- With the same seed and the same buttons, the port and the original must give the same game. This is the strongest test
  available, and it is lost if one draw is moved.

## 4. Keep the limits, or list the change

Table sizes, slots searched from the start or from the last one used, values cut to 8 bits: players
feel them without knowing. If the NGPC cannot hold a limit (fewer actors, for instance), write the difference down with the
scene where it shows. Do the same for the original's faults: copy those that influence play, and list those you
do not copy.

## 5. Graphics

- **Do not start by reducing colours.** Three colours per palette is a limit per *tile*, not per picture. Count
  the colours of each 8x8 tile first: many tiles already fit. For the others, use the second plane as a colour
  layer ([Sprites Beyond 64](../07_Advanced-Techniques/Sprites-Beyond-64.md), [Colors and Palettes](../03_Graphics/Colors-and-Palettes.md)).
- **Never let a sprite pixel fall back on the nearest colour of another material.** It shows as colours that bleed. One material keeps
  one colour in all frames and all directions.
- Compare with a **real capture** of the original at each step, animations included.
- A wider screen on the original: scroll, do not shrink. Check what the player must see to react.
- Large bosses: [Sprites Beyond 64 §2.4](../07_Advanced-Techniques/Sprites-Beyond-64.md).

## 6. Speed: what paid, in order

1. **Hot loops moved to RAM.** Code in the cartridge waits for the ROM at every instruction. It is the
   first gain to look for ([CPU and Memory Techniques](../07_Advanced-Techniques/CPU-and-Memory-Techniques.md)).
2. **Skip empty slots in groups**: test eight slots at once, and only then one by one.
3. **A table instead of a division** in the loop that runs for every bullet; the cartridge has room.
4. **Assembly for the two or three routines that the profile names**, checked against the C version on the
   same inputs.
5. **Sound on the Z80**, so that music costs the main CPU almost nothing ([Audio](../04_Audio/Audio.md)).

One fight varies by several percent from one run to the next: average several seeds before believing a gain.

## 7. Controls

The NGPC has a stick, A, B and OPTION. When the original has more buttons:

- group rare actions in a small menu that freezes the game; four items on the four directions of the stick are
  faster than a list;
- when an inventory is full, open the same menu so that the player chooses what to replace, and never
  consume an item silently;
- keep a hold (B held, then A) for the special move only.

## 8. Saves

If the levels are generated, save the seed and the changes, not the levels:
[Storage and Saves §4.6b](../05_Systems/Storage-and-Saves.md).

## 9. Before calling it finished

- The **exact file delivered** passes the comparison, not a bench build of the same sources.
- Every level and every ending reached by a script, with each character.
- Emulator hardware checks clean: no uninitialised memory read, no watchdog or stack fault.
- A list of known differences, each with its scene and its size.
- A second ROM with a level selector for people who test on the console.

---

## See Also

- [Debug Tools](../05_Systems/Debug-Tools.md) — comparing a port with the original, comparing two builds
- [Storage and Saves](../05_Systems/Storage-and-Saves.md) — saving a generated world
- [Sprites Beyond 64](../07_Advanced-Techniques/Sprites-Beyond-64.md) — reusing entries, bosses
- [Measuring Performance](../05_Systems/Measuring-Performance.md) — wait states, choosing the scene

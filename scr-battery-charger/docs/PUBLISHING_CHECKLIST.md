# Publishing Checklist

Go through this list before making the repository public.

## Ownership and permission

- [ ] You wrote this code, or you have **written permission** from whoever owns it (employer, client, college).
- [ ] Your employment contract's moonlighting and IP clauses have been checked.
- [ ] No code, schematics, drawings, firmware images or documents from your employer's current or past products are included.

## Remove or replace

- [ ] Company, product, customer and model names (in comments, strings, file names and display text)
- [ ] Real calibration tables, tuned PID gains, trip limits, sensor offsets and per-variant profiles that came from a product. Replace them with your own bench-measured or clearly sample values.
- [ ] Serial numbers, internal URLs, e-mail addresses, names of colleagues and test teams
- [ ] Any secrets (keys, passwords, tokens)
- [ ] Commented-out code that reveals internal decisions or bug history
- [ ] Binary files (`.hex`, `.bin`, `.elf`) and IDE workspace files

## Add

- [ ] A `LICENSE` file
- [ ] The exact MCU part number and toolchain in the README
- [ ] A block diagram and photos of **your own** hardware
- [ ] Measured results in the README
- [ ] A short "Limitations / not for production use" statement

## Check history

- [ ] If the code has ever been in a private repo, start a **fresh git history** (or `git filter-repo`) so earlier commits do not expose removed content.

## Final step

Ask a colleague or friend to read the repository and confirm nothing in it identifies a past or present employer's product.

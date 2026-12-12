# usbliter8 T8027 - Experiment (B12-serien)

Experimentell kod fran B12-serien (2026-12-12).

## Vad ar detta?

Dessa filer ar arbetsversioner fran portningen av usbliter8 till A12X/A12Z (T8027).
De innehaller bade fungerande och icke-fungerande experiment.

## B12-serien

B12-serien testade olika strategier for att kringga DMA-buffertens heap-header:

- B12b: self-pointers i mordar-blocket (DOD)
- B12c: trampolin-adresser (DOD)
- B12d: race fore T2-extended (DOD)
- B12e: race fran T2a-slutet (DOD)
- B12f: race fran T1-slutet (aldrig flashad)
- B12g: race 0x50+0x15 (DOD)
- B12h: post-abort 256 ACKs (LEVER!)
- B12i: post-abort 1024 ACKs (DOD)
- B12j: post-abort 2048 ACKs (DOD)
- B12k: post-abort 512 ACKs (oklart)

## Filer

- exploit.c - huvudkoden (B13g-versionen)
- main.c - klockkonfiguration (156 MHz fran start)
- logs/ - seriella loggar fran B12-testerna

## Status

B13g ar den senaste verifierade builden (SHA D6948B10...).
B12-serien var experimentell och ar arkiverad har for referens.

## Se aven

- [usbliter8-t8027](https://github.com/lurrrg0d/usbliter8-t8027) - huvudrepot (B13g)

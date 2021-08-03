# Memory Bank Controllers

The Gameboy has a limited spaced with his 16-bit address bus. \
To overcome this limitation many Games are using Memory Bank Controllers (MBC). \
A MBC allow to expand the available address space by bank switching.

---

- [Memory Bank Controllers](#memory-bank-controllers)
  - [No MBC](#no-mbc)
  - [Sources](#sources)

## No MBC

Cartridge with no `MBC` or `ROM only` (i.e.: with a rom size `<32Kib` or `<0x8000`)
are directly load into the `Rom Address Space`. \
Optionally up to 8KiB of RAM could be connected at

## Sources

- [MBCs](https://gbdev.io/pandocs/MBCs.html)
- [How to switch bank](https://b13rg.github.io/Gameboy-Bank-Switching/)

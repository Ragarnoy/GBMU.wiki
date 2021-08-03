# GameBoy Address Bus

The Gameboy use a 16-bit address bus, so the gameboy is limited to address in the range `0-0xffff` (or `0-65535`) that 64KiB of mapped data

## How the Adress Bus is architectured

The Adress bus is mapped like the following:

| Type         | Lower Bound | Upper Bound | Description                            |
| ------------ | :---------: | :---------: | -------------------------------------- |
| ROM          |  `0x0000`   |  `0x7FFF`   | ROM data area (readonly)               |
| Video RAM    |  `0x8000`   |  `0x9FFF`   |                                        |
| External RAM |  `0xA000`   |  `0xBFFF`   | Optional RAM provided by the Cartridge |
| RAM          |  `0xC000`   |  `0xDFFF`   | Internal RAM provided by the Gameboy   |
| OAM RAM      |  `0xFE00`   |  `0xFE9F`   | Sprite RAM                             |
| I/O          |  `0xFF00`   |  `0xFF7F`   |                                        |
| HRAM         |  `0xFF80`   |  `0xFFFF`   | High RAM (mean faster acess for GB)    |

## Sources

- [Memory Map](https://gbdev.io/pandocs/Memory_Map.html)

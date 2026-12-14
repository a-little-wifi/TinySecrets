# Tiny secrets

Here is my research with as many technical details about Lenovo's, Dell's, HP's and Acer's small PCs as I can find  
There's some interesting modding opportunities that haven't been explored yet as far as I can tell, and I don't have access to most of the hardware to try it myself

Below is an overview of the different system boards used inside each model, with the shipped vs theoretical maximum potential configuration
Slot counts marked “documented” are counts of connectors listed in vendor specifications. Slash-separated counts describe populated connectors and total PCB positions where known.

See the boardpics directory for high-resolution images of each model's system board, taken from Lenovo's parts webpage

See the riserpics directory for images of each type of PCIe riser I'm aware of

## Table of contents:
- #### [Lenovo](#lenovo-tiny-motherboard-comparison-table)
    - #### [Mods](#schematic-observations--possible-mods)  
    - #### [Risers](#riser-types)
    - #### [PCIe info](#pcie-layout)
- #### [Dell](#dell-optiplex-micromff-and-precision-compactcff)
- #### [HP](#hp-elitedesk-and-prodesk-mini)
- #### [Acer](#acer-veriton-n)
- #### [Schematics](#schematics-1)
- #### [Help out!](#in-case-you-wanna-help-out)

# Lenovo Tiny Motherboard comparison table
###### lol this was a pain to format
| Model          | Class                | Generation  | Riser slot type            | Board name | Design | Model | Board code | CPU type               | Chipset | Memory type  | M-key slots | B-key slots | Comment                           |
|----------------|----------------------|-------------|----------------------------|------------|--------|-------|------------|------------------------|---------|--------------|-------------|-------------|-----------------------------------|
| M72e Tiny | Entry | Tiny1 | None | | | | | Sandy Bridge / Ivy Bridge era | H61 | 2x DDR3 SO-DIMM | 0 / 0 | 0 / 0 | 2.5-inch SATA storage and Mini PCIe for WLAN. [User guide](docs/Lenovo/ThinkCentre%20M72e%20Tiny%20User%20Guide.pdf#page=27) · [Lenovo datasheet](docs/Lenovo/ThinkCentre%20M72e%20M92%20M92p%20Tiny%20Datasheet.pdf) · [Board photo](boardpics/Lenovo/M72e%20Tiny/sierra-indigo-03t7348-top.jpg) · [Sierra Indigo](https://sierra-indigo.com/en-int/products/lenovo-ih61i-motherboard-thinkcentre-m72e-tiny-fru-03t7348) |
| M92 / M92p Tiny | Business | Tiny1 | None | | | | | Sandy Bridge / Ivy Bridge era | Q77 | 2x DDR3 SO-DIMM | 0 / 0 | 0 / 0 | 2.5-inch SATA storage and Mini PCIe for WLAN. [M92p user guide](docs/Lenovo/ThinkCentre%20M92p%20Tiny%20User%20Guide.pdf#page=27) · [Lenovo datasheet](docs/Lenovo/ThinkCentre%20M72e%20M92%20M92p%20Tiny%20Datasheet.pdf) · [Board photo](boardpics/Lenovo/M92%20M92p%20Tiny/sierra-indigo-iq77t-top.jpg) · [Sierra Indigo](https://sierra-indigo.com/en-int/products/ibm-lenovo-iq77t-motherboard-system-board-thinkcentre-m92-m92p) |
| M73 Tiny | Entry | Tiny2 | None | | | | | 4th gen | H81 | 2x DDR3 SO-DIMM | 0 / 0 | 0 / 0 | 2.5-inch SATA storage and Mini PCIe for WLAN. [User guide](docs/Lenovo/ThinkCentre%20M73%20Tiny%20User%20Guide.pdf#page=24) · [Lenovo PSREF](https://psref.lenovo.com/Product/45) · [Board photo](boardpics/Lenovo/M73%20Tiny/sierra-indigo-03t7171-top.jpg) · [Sierra Indigo](https://sierra-indigo.com/en-int/products/lenovo-03t7171-is8xt-ver-1-1-socket-1150-system-board-thinkcentre-m73-tiny) |
| M93 / M93p Tiny | Business | Tiny2 | None | | | | | 4th gen | Q87 | 2x DDR3 SO-DIMM | 0 / 0 | 0 / 0 | 2.5-inch SATA storage and Mini PCIe for WLAN. [User guide](docs/Lenovo/ThinkCentre%20M93%20M93p%20Tiny%20User%20Guide.pdf#page=24) · [Lenovo PSREF](https://psref.lenovo.com/WDProduct/ThinkCentre/ThinkCentre_M93_M93p_Tiny) · [Board photo](boardpics/Lenovo/M93%20M93p%20Tiny/genius-parts-03t7184-top.jpg) · [Genius Parts](https://geniusparts.co.uk/products/lenovo-thinkcentre-m93-m93p-motherboard-mainboard-03t7184) |
| M700 Tiny      | Entry, no vPro       | Tiny3       | None                       | IS1XX1H    | LiteON | JC110 |            | 6th gen                | B150    | 2x DDR4 2133 | 1 / 1       | 0 / 0       | Board name also IQ170IH1?         |
| M710q          | Entry, no vPro       | Tiny4       | Tiny4 x8 unpopulated       | IQ2X0IH    | LiteON | JC113 |            | 6th/7th gen            | B250    | 2x DDR4 2400 non-ECC | 1 / 2  | 0 / 0       | [M710 Tiny PSREF](https://psref.lenovo.com/Product/ThinkCentre/ThinkCentre_M710_Tiny) · [Intel specs](https://www.intel.com/content/www/us/en/products/sku/98086/intel-b250-chipset/specifications.html) |
| M720q          | Entry, no vPro       | Tiny5       | Tiny5 x8+4 Gen 3           | IQ3X0IL    | LCFC   | EQ370 | NM-B551    | 8th/9th gen            | B360    | 2x DDR4 2666 non-ECC | 1 / 2  | 0 / 0       | legendary [Intel chipset specs](https://www.intel.com/content/www/us/en/products/compare.html?productIds=201842%2C201841%2C133332%2C201835%2C201834) |
| M70q gen 1     | Entry, no vPro       | Tiny6       | Tiny6 x8+4 unpopulated     | IQ4X0IL1   | LCFC   | GH470 | NM-C621    | 10th gen               | H470    | 2x DDR4 2933 non-ECC | 1 / 2  | 0 / 1       | [Intel chipset specs](https://www.intel.com/content/www/us/en/products/sku/201835/intel-h470-chipset/specifications.html) |
| M70q gen 1 alt | Entry, no vPro       | Tiny6       | Tiny6 x8+4 unpopulated     | IQ4X0IL1   | LCFC   | GH470 | NM-E101    | 10th gen               | H470    | 2x DDR4 2933 non-ECC | 1 / 2  | 0 / 0       | no WWAN fp, undocumented board id [Intel chipset specs](https://www.intel.com/content/www/us/en/products/sku/201835/intel-h470-chipset/specifications.html) |
| M70q gen 2     | Entry, no vPro       | Tiny7       | Tiny6 x8+4 unpopulated     | IB5X0IL2   | LCFC   | HB560 | NM-D331    | 10th/11th gen          | B560    | 2x DDR4 2666–3200 | 1 / 2       | 0 / 1       | Memory speed depends on the CPU. [Lenovo PSREF](https://psref.lenovo.com/syspool/Sys/PDF/ThinkCentre/ThinkCentre_M70q_Gen_2/ThinkCentre_M70q_Gen_2_Spec.html) |
| M70q gen 3     | Entry, optional vPro | Tiny8       | weird x4 unpopulated       | IQ6X0IL2   | LCFC   | HB660 | NM-D861    | 12th gen               | Q670    | 2x DDR4 3200 | 1 / 2       | 0 / 1       | vPro Essentials and Enterprise configurations. [Lenovo PSREF](https://psref.lenovo.com/syspool/Sys/PDF/ThinkCentre/ThinkCentre_M70q_Gen_3/ThinkCentre_M70q_Gen_3_Spec.html) |
| M70q gen 4     | Entry, vPro          | Tiny9?      | weird x4 unpopulated       | IQ6X0IL2   | LCFC   | KQ672 | NM-E871    | 13th gen               | Q670    | 2x DDR4 3200 | 1 / 2       | 0 / 1       | Also has vPro option              |
| M70q gen 5     | Entry, vPro          | Tiny10?     | None                       | IQ6X0IL4   | LCFC   | LQ672 | NM-F911    | 13th/14th gen          | Q670    | 2x DDR5 5600 | 2 / 2       | 0 / 0       | Totally different board layout    |
| M70q gen 6 Q870| AI-PC                | Tiny11      | None                       | IQ870IL0   | LCFC   | MQ868 | NM-G361    | Ultra 200              | Q870    | 2x DDR5 5600 | 2 / 2       | 0 / 0       | New BTB connector                 |
| M70q gen 6 B860| AI-PC                | Tiny11      | None                       | IB860IL0   | LCFC   | NTY0K | NM-H191    | Ultra 200              | B860    | 2x DDR5 5600 | 2 / 2       | 0 / 0       | Rear USB2 & Realtek LAN           |
|                |                      |             |                            |            |        |       |            |                        |         |              |             |             |                                   |
| M900 Tiny      | Entry, vPro          | Tiny3       | None                       | IS1XX1H    | LiteON | JC110 |            | 6th gen                | Q170    | 2x DDR4 2133 | 1 / 1       | 0 / 0       | Board name also IQ170IH1? [Lenovo PSREF](https://psref.lenovo.com/syspool/Sys/PDF/ThinkCentre/ThinkCentre_M900_Tiny/ThinkCentre_M900_Tiny_Spec.PDF) |
| M910q          | Entry, vPro          | Tiny4       | Tiny4 x8 unpopulated       | IQ2X0IH    | LiteON | JC113 |            | 6th/7th gen            | Q270    | 2x DDR4 2400 non-ECC | 1 / 2  | 0 / 0       | [Intel chipset specs](https://www.intel.com/content/www/us/en/products/sku/98088/intel-q270-chipset/specifications.html) |
| M920q          | Entry, vPro          | Tiny5       | Tiny5 x8+4 Gen 3           | IQ3X0IL    | LCFC   | EQ370 | NM-B551    | 8th/9th gen            | Q370    | 2x DDR4 2666 non-ECC | 1 / 2  | 0 / 0       | [Intel chipset specs](https://www.intel.com/content/www/us/en/products/sku/133282/intel-q370-chipset/specifications.html) |
| M80q gen 1     | Entry, vPro          | Tiny6       | Tiny6 x8+4 unpopulated     | IQ4X0IL1   | LCFC   | GH470 | NM-C621    | 10th gen               | Q470    | 2x DDR4 2933 non-ECC | 1 / 2  | 0 / 1       | Sometimes called M930q [Intel chipset specs](https://www.intel.com/content/www/us/en/products/sku/201836/intel-q470-chipset/specifications.html) |
| M80q gen 1 alt | Entry, vPro          | Tiny6       | Tiny6 x8+4 unpopulated     | IQ4X0IL1   | LCFC   | GH470 | NM-E101    | 10th gen               | Q470    | 2x DDR4 2933 non-ECC | 1 / 2  | 0 / 0       | Same as M70q alt, diff board id [Intel chipset specs](https://www.intel.com/content/www/us/en/products/sku/201836/intel-q470-chipset/specifications.html) |
| M80q gen 2     | ~~doesn’t exist lmaooo~~ | Tiny6?  | Tiny6 x8+4 unpopulated     | IQ4X0IL1   | LCFC   | GH470 | NM-C621/NM-E101 | 10th gen          | Q470    |              |             |             | Rare rebrand of M80q gen 1?       |
| M80q gen 3     | Entry, vPro          | Tiny8       | Tiny8 x8+4 unpopulated     | IQ6X0IL1   | LCFC   | HQ670 | NM-D581    | 12th gen               | Q670    | 2x DDR5 4800 | 2 / 2       | 0 / 1       | [Lenovo PSREF](https://psref.lenovo.com/syspool/Sys/PDF/ThinkCentre/ThinkCentre_M80q_Gen_3/ThinkCentre_M80q_Gen_3_Spec.pdf) |
| M80q gen 4     | Entry, vPro          | Tiny9?      | Tiny8 x8+4 unpopulated     | IQ6X0IL1   | LCFC   | KQ674 | NM-E881    | 13th gen               | Q670    | 2x DDR5 4800–5600 | 2 / 2       | 0 / 1       | Ships with DDR5-5600. Speed depends on the CPU. [Lenovo PSREF](https://psref.lenovo.com/syspool/Sys/PDF/ThinkCentre/ThinkCentre_M80q_Gen_4/ThinkCentre_M80q_Gen_4_Spec.PDF) |
|                |                      |             |                            |            |        |       |            |                        |         |              |             |             |                                   |
| M900x Tiny     | Performance, vPro    | Tiny3       | None                       | IS1XX1H    | LiteON | JC110 |            | 6th gen                | Q170    | 2x DDR4 2133 | 1 / 1       | 0 / 0       | Board name also IQ170IH1?         |
| M910x          | Performance, vPro    | Tiny4       | Tiny4 x8 Gen 3             | IQ2X0IH    | LiteON | JC113 |            | 6th/7th gen            | Q270    | 2x DDR4 2400 non-ECC | 2 / 2  | 0 / 0       | [Intel chipset specs](https://www.intel.com/content/www/us/en/products/sku/98088/intel-q270-chipset/specifications.html) |
| M920x          | Performance, vPro    | Tiny5       | Tiny5 x8+4 Gen 3           | IQ3X0IL    | LCFC   | EQ370 | NM-B551    | 8th/9th gen            | Q370    | 2x DDR4 2666 non-ECC | 2 / 2  | 0 / 0       | [Intel chipset specs](https://www.intel.com/content/www/us/en/products/sku/133282/intel-q370-chipset/specifications.html) |
| M90q gen 1     | Performance, vPro    | Tiny6       | Tiny6 x8+4 Gen 3           | IQ4X0IL2   | LCFC   | GQ470 | NM-C901    | 10th gen               | Q470    | 2x DDR4 2933 non-ECC | 2 / 2  | 0 / 1       | [Intel chipset specs](https://www.intel.com/content/www/us/en/products/sku/201836/intel-q470-chipset/specifications.html) |
| M90q gen 2     | Performance, vPro    | Tiny7       | Tiny6 x8+4 Gen 3           | IQ5X0IL1   | LCFC   | HQ570 | NM-D321    | 10th/11th gen          | Q570    | 2x DDR4 3200 | 2 / 3       | 0 / 1       | Unpopulated 3rd M-key slot        |
| M90q gen 3     | Performance, vPro    | Tiny8       | Tiny8 x8+4 Gen 4+?         | IQ6X0IL1   | LCFC   | HQ670 | NM-D581    | 12th gen               | Q670    | 2x DDR5 4800 | 2 / 2       | 0 / 1       | Sometimes called M950q            |
| M90q gen 4     | Performance, vPro    | Tiny9?      | Tiny8 x8+4 Gen 4+?         | IQ6X0IL1   | LCFC   | KQ674 | NM-E881    | 13th gen               | Q670    | 2x DDR5 5600 | 2 / 2       | 0 / 1       |                                   |
| M90q gen 5     | Performance, vPro    | Tiny10      | Tiny8 x8+4 Gen 4+?         | IQ6X0IL1   | LCFC   | LQ674 | NM-G071    | 13th/14th gen          | Q670    | 2x DDR5 5600 | 2 / 2       | 0 / 1       | Are these staying the same now?   |
| M90q gen 6     | AI-PC                | Tiny11      | Tiny8 x8+4 Gen 4+4         | IQ870IL1   | LCFC   | LQ870?| NM-G181?   | Ultra 200              | Q870    | 2x DDR5 5600 | 3 / 3       | 0 / 0       | One PCIe 4.0 x8 low-profile slot via riser. Three PCIe 4.0 x4 SSD slots. [Lenovo PSREF](https://psref.lenovo.com/syspool/Sys/PDF/ThinkCentre/ThinkCentre_M90q_Gen_6/ThinkCentre_M90q_Gen_6_Spec.PDF) |
|                |                      |             |                            |            |        |       |            |                        |         |              |             |             |                                   |
| P320 Tiny      | Workstation, vPro    | Tiny4       | Tiny4 x8 Gen 3             | IQ2X0IH    | LiteON | JC113 |            | 6th/7th gen            | Q270    | 2x DDR4 2400 non-ECC | 2 / 2  | 0 / 0       | [Intel chipset specs](https://www.intel.com/content/www/us/en/products/sku/98088/intel-q270-chipset/specifications.html) |
| P330 Tiny      | Workstation, vPro    | Tiny5       | Tiny5 x8+4 Gen 3           | IQ3X0IL    | LCFC   | EQ370 | NM-B551    | 8th/9th gen            | Q370    | 2x DDR4 2666 non-ECC | 2 / 2  | 0 / 0       | [Intel chipset specs](https://www.intel.com/content/www/us/en/products/sku/133282/intel-q370-chipset/specifications.html) |
| P340 Tiny      | Workstation, vPro    | Tiny6       | Tiny6 x8+4 Gen 3           | IQ4X0IL2   | LCFC   | GQ470 | NM-C901    | 10th gen               | Q470    | 2x DDR4 2933 non-ECC | 2 / 2  | 0 / 1       | [Intel chipset specs](https://www.intel.com/content/www/us/en/products/sku/201836/intel-q470-chipset/specifications.html) |
| P350 Tiny      | Workstation, vPro    | Tiny7       | Tiny6 x8+4 Gen 3           | IQ5X0IL1   | LCFC   | HQ570 | NM-D321    | 10th/11th gen          | Q570    | 2x DDR4 3200 non-ECC | 2 / 3       | 0 / 1       | Unpopulated 3rd M-key slot [Lenovo PSREF](https://psref.lenovo.com/syspool/Sys/PDF/ThinkStation/ThinkStation_P350_Tiny/ThinkStation_P350_Tiny_Spec.html) |
| P360 Tiny      | Workstation, vPro    | Tiny8       | Tiny8 x8+4 Gen 4+?         | IQ6X0IL1   | LCFC   | HQ670 | NM-D581    | 12th gen               | Q670    | 2x DDR5 4800 | 2 / 2       | 0 / 1       | [Lenovo PSREF](https://psref.lenovo.com/product/ThinkStation/ThinkStation_P360_Tiny) |
| P3 Tiny        | Workstation, vPro    | Tiny9?      | Tiny8 x8+4 Gen 4+?         | IQ6X0IL1   | LCFC   | KQ674 | NM-E881    | 13th/14th gen          | Q670    | 2x DDR5 4800–5600 non-ECC | 2 / 2       | 0 / 1       | [Lenovo PSREF](https://psref.lenovo.com/Product/ThinkStation_P3_Tiny?tab=model) |
| P3 Tiny Gen 2  | AI-Ready Workstation | Tiny11?     | Tiny8 x8+4 Gen 4+4         | IQ870IL1   | LCFC   | LQ870?| NM-G181    | Ultra 200              | Q870    | 2x DDR5 5600–6400 non-ECC | 3 / 3       | 0 / 0       | New BTB, 3x M-key, WWAN gone [Lenovo PSREF](https://psref.lenovo.com/Product/ThinkStation/ThinkStation_P3_Tiny_Gen_2) |
|                |                      |             |                            |            |        |       |            |                        |         |              |             |             |                                   |
| P360 Ultra     | Workstation, vPro    | Tiny8?      | Ultra x16 riser + x8(x4) slot Gen 4+3 | IW680IV | ? |    | Saiph      | 12th gen               | W680    | 4x DDR5 4800 ECC or non-ECC | 2 / 2   | 0 / 0       | 2 SO-DIMMs per side, 3600–4000 MT/s. Direct x8 slot wired x4. · [Photos](boardpics/Lenovo/P360%20Ultra) · [Chiphell](https://www.chiphell.com/forum.php?mod=viewthread&tid=2439857) · [Lenovo PSREF](https://psref.lenovo.com/syspool/Sys/PDF/ThinkStation/ThinkStation_P360_Ultra/ThinkStation_P360_Ultra_Spec.html) |
| P3 Ultra       | Workstation, vPro    | Tiny9?      | Ultra x16 riser + x8(x4) slot Gen 4+3 | IW680IV | ? |    | Saiph-R    | 12th/13th/14th gen     | W680    | 4x DDR5 4800 ECC or non-ECC | 2 / 2   | 0 / 0       | 3600–4000 MT/s by configuration. · [Lenovo PSREF](https://psref.lenovo.com/syspool/Sys/PDF/ThinkStation/ThinkStation_P3_Ultra/ThinkStation_P3_Ultra_Spec.PDF) |
| P3 Ultra SFF Gen 2 | AI-Ready Workstation |         | Ultra x16/x8x8 riser + x8(x4) slot Gen 4+4 |    | ? |    | Petunia    | Ultra 200              | W880    | 2x DDR5 5600 SO-DIMM / 6400 CSO-DIMM, ECC or non-ECC | 3 / 3   | 0 / 0       | Three onboard M.2 SSD slots. A PCIe adapter can add a fourth. [Lenovo PSREF](https://psref.lenovo.com/syspool/Sys/PDF/ThinkStation/ThinkStation_P3_Ultra_SFF_Gen_2/ThinkStation_P3_Ultra_SFF_Gen_2_Spec.html) |
|                |                      |             |                            |            |        |       |            |                        |         |              |             |             |                                   |
| PGX            | AI workstation       |             | None                       |            |        |       |            | NVIDIA GB10            | SoC     | 128 GB unified LPDDR5X (256-bit) | 1 / 1       | 0 / 0       | Yet Another DGX Spark [Lenovo PSREF](https://psref.lenovo.com/Detail/ThinkStation_PGX?M=30KL0015ZY) |
| X Ultra        | AI compact desktop   |             |                            |            |        |       |            | Ryzen AI Max PRO 400   | SoC     | 64/128 GB soldered LPDDR5X-8533 | 2 documented |             | Optional Flex I/O. [Lenovo PSREF](https://psref.lenovo.com/Product/ThinkCentre/ThinkCentre_X_Ultra) |
|                |                      |             |                            |            |        |       |            |                        |         |              |             |             |                                   |
| Neo Ultra      | Tiny studio workstation | Tiny10/TinyMax? | Tiny8 x8+4 Gen 4+?  | IQ6X0IL1   | LCFC   | LQ674 | NM-G071    | 14th gen               | Q670    | 2x DDR5 5200 | 2 / 2       | 0 / 1       | Same board as M90q Gen 5 [Lenovo PSREF](https://psref.lenovo.com/Product/ThinkCentre/ThinkCentre_neo_Ultra) |
| Neo Ultra Gen 2| Tiny studio workstation | Tiny11/TinyMax??| Tiny8 x8+4 Gen 4+4  | IQ870IL1   | LCFC   | LQ870 | NM-G181    | Ultra 200              | Q870    | 2x DDR5 5600 | 3 / 3       | 0 / 0       | Same board as M90q Gen 6 but 1xBTB|
|                |                      |             |                            |            |        |       |            |                        |         |              |             |             |                                   |
| M715q          | Entry, AMD           | Tiny3?      | None                       | AM4IH      | LiteON |       |            | PRO A6/A10/A12 8k/9k-E | B300    | 2x DDR4 2400 | 1 / 1       | 0 / 0       |                                   |
| M715q 2nd gen  | Entry, AMD           | Tiny3?      | None                       | AM4IH      | LiteON |       |            | ^ + Ryzen (PRO) 2k-GE  | B300    | 2x DDR4 2666 | 1 / 1       | 0 / 0       |                                   |
| M75q gen 1     | Entry, AMD           | Tiny5       | None                       | AM4KIH     | LiteON |       |            | Ryzen PRO 2000/3000    | PRO 500 | 2x DDR4 2666 ECC? | 1 / 1  | 0 / 0       | Sometimes called M735q            |
| M75q gen 2     | Entry, AMD           | Tiny6       | Tiny6 x4-only unpopulated  | AM4IV V1.0 | USI    |       |            | Ryzen PRO 3k/4k        | PRO 500 | 2x DDR4 3200 | 1 / 2       | 0 / 1       | Can flash v2 bios for 5000 support|
| M75q gen 2 v2? | Entry, AMD           | Tiny6       | Tiny6 x4-only unpopulated  | AM4IV V1.2/V1.3| USI|       |            | Ryzen PRO (3k/4k/)?5k  | PRO 500 | 2x DDR4 3200 | 1 / 2       | 0 / 1       |                                   |
| M75q gen 5     | Entry, AMD           | Tiny8?      | None                       | AM5IL      | LCFC   | LKN30 | NM-F661    | Ryzen (PRO) 8000       | PRO 600 | 2x DDR5 5200 | 2 / 2       | 0 / 0       | An AMD one made by LCFC           |
| M75q gen 6     | Entry, AMD           | Tiny11?     |                            |            |        |       |            | Ryzen AI (PRO) 400-GE  | PRO 600 | 2x DDR5 5600 | 2 documented | 0 / ?       | Two Flex I/O positions. Flex I/O 2 can provide Thunderbolt 4 or USB4 on selected configurations. [Lenovo PSREF](https://psref.lenovo.com/product/ThinkCentre_M75q_Gen_6) |
|                |                      |             |                            |            |        |       |            |                        |         |              |             |             |                                   |
| Neo 50q gen 4  | lil office pc        | Tiny8?      | None                       | IRPLIL     | LCFC   | KH450 | NM-E951    | 13th gen Raptor Lake-H | SoC     | 2x DDR4 3200 | 1 / 2       | 0 / 0       | [Lenovo PSREF](https://psref.lenovo.com/Product/ThinkCentre/ThinkCentre_neo_50q_Gen_4) |
| Neo 50q Gen 4 Thin Client | Thin client          |             |                            |            |        |       |            | Celeron 7305 / Core i3-1215U | SoC     | 1–2x DDR4 3200 | 1 documented |             | Celeron has one SO-DIMM slot. Core i3 has two. [Lenovo PSREF](https://psref.lenovo.com/syspool/Sys/PDF/ThinkCentre/ThinkCentre_neo_50q_Gen_4_Thin_Client/ThinkCentre_neo_50q_Gen_4_Thin_Client_Spec.pdf) |
| Neo 50q gen 5  | lil office pc        | ?           | None                       | IRPL_RIL   | LCFC   | MTY04/MTY05 | NM-G881 | Core 200 H          | SoC     | 2x DDR5 5600 | 2 / 2       | 0 / 0       | New BTB connector, 2nd on bottom? |
| Neo 50q Gen 6  | lil office pc        | ?           | None                       | ILNLIL     | LCFC   | NTY1Y | NM-H951    | Core Ultra 200 V       | SoC     | MoP          | 1 / 1       | 0 / 0       | Lunar Lake 🥺                     |
| Neo 50q Gen 7  | lil office pc        | ?           | None                       | IWCLIL     | LCFC   | NTY0P | NM-J171    | Core 300 (WCL)         | SoC     | 1x DDR5 5600 | 2 / 2       | 0 / 0       | Two SSD sockets, each wired up to PCIe 4.0 x2. [Lenovo PSREF](https://psref.lenovo.com/syspool/Sys/PDF/ThinkCentre/ThinkCentre_neo_50q_Gen_7/ThinkCentre_neo_50q_Gen_7_Spec.html?ver=42c825c8-1a71-4675-b443-83d0ff176070) |
| Neo 50q QC     | lil office pc        | ?           | other weird x4 unpopulated | QX1PIL1    | LCFC   | LB380/MTYA0 | NM-G401 | Snapdragon X (Plus) | SoC     | 4x LPDDR5X   | 2 / 2       | 0 / 0       | Unpop x4 riser slot diff from M70q|
| Neo 55q Gen 6  | lil office pc        |             | None                       | FP8IL      | LCFC   | NTY58/NTY59 | NM-H371 | Ryzen (AI) 5 200/300| SoC     | 2x DDR5 5600 | 2 / 2       | 0 / 0       | PCB has footprints for USB-C USB4?|
|                |                      |             |                            |            |        |       |            |                        |         |              |             |             |                                   |
| V100q          | little guy           | ?           | None                       |IADLNXB_V1.0| ?      |       |            | Intel N-series         | SoC     | 1x DDR5 5600 | 1 / 1       | 0 / 0       | has footprints for AIO model?     |
| V105q          | little guy           |             |                            |            |        |       |            | Ryzen 10 Series        | SoC     | 8/16 GB soldered LPDDR5-5500 | 1 documented |             | [Lenovo PSREF](https://psref.lenovo.com/Product/Lenovo/Lenovo_V105q?tab=model) |
|                |                      |             |                            |            |        |       |            |                        |         |              |             |             |                                   |
| M90n-1 Nano    | cuteee               | ?           | None                       | IWHLNL     | LCFC   | FU420/FU421/FU422 | NM-C401 | 8.5th gen U   | SoC     | 0x DDR4 2400 | 2 / 2       | 0 / 1       | Says M930n and NANO1 on the board |
| M90n-1 Nano iot| cuteee               | ?           | None                       | IWHLNL     | LCFC   | FU420/FU421/FU422 | NM-C401 | 8.5th gen U   | SoC     | 0x DDR4 2400 | 2 / 2       | 0 / 1       | M90n but 2xCOM 2xLAN -1USB fanless|
| M75n           | cuteee               | ?           | None                       |            | LCFC   | GFP50/GFP51 | NM-C751 | Ryzen PRO 3000 U    | SoC     | 0x DDR4 2400 | 2 / 2       | 0 / 1       |                                   |
|                |                      |             |                            |            |        |       |            |                        |         |              |             |             |                                   |
| IdeaCentre 620S-03IKL     | lil office pc | Tiny4?  | Tiny2?? likely Tiny4 x8    | IB250IH    | LiteON |       |            | 7th gen                | B250    |              | 1 / 1       | 0 / 0       | Cursed B250 M910x without front io|
| IdeaCentre Mini 5 01IMH05 | lil office pc | Tiny6?  | Tiny6 x8+4 unpopulated     | IQ4X0IL1   | LCFC   | GH470 | NM-C621    | 10th gen               | H470    | 2x DDR4 2933 non-ECC | 1 / 2  | 0 / 1       | Sometimes called T550q [Intel chipset specs](https://www.intel.com/content/www/us/en/products/sku/201835/intel-h470-chipset/specifications.html) |
| IdeaCentre Mini 5 01IAQ7  | lil office pc | Tiny8?  | weird x4 unpopulated       | IQ6X0IL2   | LCFC   | HB660 | NM-D861    | 12th gen               | Q670    |              | 1 / 2       | 0 / 1       | Missing one of the BTB ports      |
| IdeaCentre Mini 01IRH8    | lil office pc | Tiny8?  | None                       | IRPLIL     | LCFC   | KH450 | NM-E951    | 13th gen Raptor Lake-H | SoC     | 2x DDR4 3200 | 2 / 2       | 0 / 0       | Built in Thunderbolt 4            |
| IdeaCentre Mini 01Q8X10   | lil office pc | ?       | other weird x4 unpopulated | QX1PIL1    | LCFC   | LB380/MTYA0 | NM-G401 | Snapdragon X        | SoC     | 4x LPDDR5X   | 2 / 2       | 0 / 0       | Neo 50q QC with builtin psu & USB4|
| IdeaCentre Mini 01IRH10R  | lil office pc | ?       | None                       | IRPL_RIL   | LCFC   | MTY04/MTY05 | NM-G881 | Core 200 H          | SoC     | 2x DDR5 5600 | 2 / 2       | 0 / 0       | Neo50q gen5 with builtin psu & TB4|
| Yoga Mini 01IPH11 | rotund specimen   |             | None                       | IPTLIL1    | LCFC   | NTY0V | NM-H621    | Core Ultra 300(H)      | SoC     | 128b LPDDR5x | 1 / 1       | 0 / 0       | IT IS ROUND WHY IS IT A CIRCLE    |
|                |                      |             |                            |            |        |       |            |                        |         |              |             |             |                                   |
| ThinkEdge SE10 | Server               |             | None                       | IEHLNL     | LCFC   | KEHL0 | NM-F421    | Atom X Series          | SoC     | 2x DDR4 3200 | 1 / 1       | 2 / 2       |                                   |
| ThinkEdge SE30 | Server               |             | None                       | ITGLNL     | LCFC   | GTU00 | NM-D241    | 11th gen Tiger Lake-U  | SoC     |              | 2 / 2       | 1 / 1       | board says NANO2 on it            |
| ThinkEdge SE50 | Server               | Tiny5       |Tiny5 x4-only tall rxtx swap| IWLUIA     | AVC    |       |            | 8.5th gen U            | SoC     |              | 2 / 2       | 2 / 2       | 2 B-key slots but only 1 SIM slot |
| ThinkEdge SE70 | Server               |             | None                       |            |        |       |            | Nvidia Jetson Xavier NX| SoM     | 4x LPDDR4x   | 1 / 1       | 1 / 1       | I really (I really) like Nvidiiia♫|
| EPC300         | Server               | Tiny5       |Tiny5 x4-only tall rxtx swap| IWLUIA     | AVC    |       |            | 8.5th gen U            | SoC     | 2x DDR4 ?    | 2 / 2       | 2 / 2       | Same as SE50 pretty much          |
| ThinkEdge SE10n Gen 2 | Server        |             | None                       |            | LCFC   | NSE20 | SM-B491    | Intel N-series         | SoC     | 1x DDR5 5600 | 1 / 1       | 0/1 / 1     | WWAN optional, also, SM-?????     |
| ThinkEdge SE30n Gen 2 | Server        |             | None                       | NUC-RPU?   | ?      | ?     | ?          | Core 100 U             | SoC     | 1x DDR5 5200 | 1 / 1       | 1 / 1       | Who made this?                    |
| ThinkEdge SE50a| Industrial Panel PC  |             | Optional I/O expansion slot |            |        |       |            | Core 5/7 Series 1      | SoC     | 1x DDR5 4800–5600 | 1 documented | 1 documented | B-key slot is for an M.2 SATA SSD. [Lenovo PSREF](https://psref.lenovo.com/syspool/Sys/PDF/ThinkEdge/ThinkEdge_SE50a_21_Gen1/ThinkEdge_SE50a_21_Gen1_Spec.html?ver=0c0204de-c01d-434f-8352-f7bdee1f86d1) |
| ThinkEdge SE60n Gen 2 | Server        |             | 'IET' expansion port       | ?          | ?      | ?     | ?          | Core Ultra 200 H       | SoC     | 2x DDR5 5600 | 1 / 1       | 1 / 1       | Who made this??                   |
|                |                      |             |                            |            |        |       |            |                        |         |              |             |             |                                   |
| M625q          | Idk it sucks lol     | Tiny4?      | None                       | FT4IH      | LiteON |       |            | AMD xx-9xxx            | SoC     |              | 1 / 1       | 0 / 0       |                                   |
| M630e          | Thin client          | Tiny5       |Tiny5 x4-only unpopulated rxtx swap| IWLUIA | AVC |       |            | 8.5th gen U            | SoC     |              | 1 / 2       | 0 / 2       | 1 / 2 SODIMM slots populated      |
| M60e           | A Little low power pc| Tiny6       | None                       | IICLUIV    | LiteON |       |            | 10th gen Ice Lake      | SoC     |              | 1 / 1       | 0 / 0       |                                   |
| M60q Chromebox | Chromebox lol        | Tiny8       | None                       | ILGOO      | Compal |       | LA-M541P   | 12th gen U             | SoC     |              | 1 / 1       | 0 / 0       | Wow they had Compal make one      |
|                |                      |             |                            |            |        |       |            |                        |         |              |             |             |                                   |
| ThinkSmart Core| Video conference unit|             | None                       | ITGLNL     | LCFC   | HU420 | NM-D411    | 11th gen Tiger Lake-U  | SoC     | 0x DDR4 3200 | 1 / 2       | 0 / 1       | Board looks the same as SE30      |
| ThinkSmart Core Gen 2| Video conference unit|       | None                       | LMLH2      | LCFC   |       | NM-G051    | Ultra 100              | SoC     | 2x DDR5 5600 | 1 / 1       | 0 / 1 ?     | HDMI input optional               |
| ThinkSmart Tiny Kit| Video conference unit|         | weird x4 unpopulated       | IQ6X0IL2   | LCFC   | KQ672 | NM-E871    | 13th gen               | Q670    | 2x DDR4 3200 | 1 / 2       | 0 / 1       | M70q gen 4 without DP and -1 USB3 |
| ThinkSmart Hub 500| Video conference unit|          | Tiny4 x8 unpopulated       | IQ270IH    | LiteON | ?     |            | 7th gen                | Q270    | 2x DDR4 2400 | 1 / 2       | 0 / 0       | Tiny4 with modified front, 2x HDMI|
| ThinkSmart Hub | Video conference unit|             | None                       | IWHLNL     | LCFC   | FU423 | NM-C701    | 8.5th gen U            | SoC     | 0x DDR4 2400 | 1 / 2       | 0 / 1       | Modified M90n-1?                  |
| ThinkSmart Hub Gen 3 | Video conference unit |      |                            |            |        |       |            | Core Ultra 100 H       | SoC     | 2x DDR5 5600 |             |             |                                   |
| ThinkSmart One | Sound bar???         |             | None                       | ITGLNL     | LCFC   | HU420 | NM-D411    | 11th gen Tiger Lake-U  | SoC     | 0x DDR4 3200 | 1 / 2       | 0 / 1       | Core Gen 1 without DP and -2 USB3 |
|                |                      |             |                            |            |        |       |            |                        |         |              |             |             |                                   |
| ThinkCentre POS| POS                  | Tiny8?      | weird x4 unpopulated       | IQ6X0IL2   | LCFC   | HB660 | NM-D861    | 12th gen               | Q670    | 2x DDR4 3200 | 1 / 2       | 0 / 1       | Pretty much an M70q gen 3         |
|                |                      |             |                            |            |        |       |            |                        |         |              |             |             |                                   |
| ECG-P50        | ?                    | ?           | None                       | ECB-NT10   | ?      |       |            | 11th gen Tiger Lake-U  | SoC     | 2x DDR4 2400?| 1 / ?       | 0 / ?       | Mysterious China-only device      |
| IoT520         |                      |             | None                       |            | Adlink |       | ABX-210    | Atom E39x0 Apollo Lake | SoC     | 1x DDR3 1600 | 1 mSATA     | 2 miniPCIe  | Rebranded Adlink MXE-210          |
|                |                      |             |                            |            |        |       |            |                        |         |              |             |             |                                   |
| M2000q |  |  |  |  |  |  |  | Atom D2550 |  |  |  |  | 2 GB RAM and SATA on pictured unit. · [Unit](https://www.goofish.com/item?id=810741088446) · [Manual](https://iknow.lenovo.com.cn/detail/094088) |
| M3500q |  |  | None | I53M |  |  |  | Celeron J1800 (Bay Trail-D) | SoC | 1x DDR3L SO-DIMM |  |  | Shares FRKT BIOS with M53 Tiny. SATA, 65 W. · [Photo](boardpics/Lenovo/M3500q/goofish-i53m-in-chassis.webp) · [Goofish](https://www.goofish.com/item?id=680118758488) · [BIOS matrix](https://support.lenovo.com/us/en/product_security/len_4901) · [M53 PSREF](https://psref.lenovo.com/syspool/Sys/PDF/ThinkCentre/ThinkCentre_M53_Tiny/ThinkCentre_M53_Tiny_Spec.PDF) |
| M3600c | Thin client | 2 L | 16-pin I/O daughterboard | | | | | Braswell Celeron N3000 (2 cores) or Pentium N3700 (4 cores) | SoC | 1x DDR3L-1600 SO-DIMM | | | Fanless. SATA + M.2. Daughterboard adds 4 serial, parallel and 2 PS/2. · [Photos](boardpics/Lenovo/M3600c) · [EOROF](https://mp.weixin.qq.com/s/TwkhekqLRulJBIXVeoRDxA) · [N3000 I/O](https://www.goofish.com/item?id=839066016695) · [N3000 SSD](https://www.goofish.com/item?id=1107545813958) · [N3700](https://www.goofish.com/item?id=749065262154) |
| M3600q |  | Tiny3 | None | IBSWIH1 |  |  |  | Braswell Celeron N-series | SoC | 1x DDR3L SO-DIMM | 1 / 1 | 1 / 1 | Fanless B004 pictured. Likely related to M600 Tiny. SATA + M.2. · [Photos](boardpics/Lenovo/M3600q) · [Unit](https://www.goofish.com/item?id=1047308878127) · [Spare board](https://www.goofish.com/item?id=761719574712) · [M600 PSREF](https://psref.lenovo.com/syspool/Sys/PDF/ThinkCentre/ThinkCentre_M600_Tiny/ThinkCentre_M600_Tiny_Spec.pdf) |
| M4350q |  | Tiny1 | None |  |  |  |  | 2nd / 3rd gen Intel Core | H61 | 2x DDR3 SO-DIMM | 0 / 0 | 0 / 0 | M72e Tiny family. SO-DIMM may foul socket lever. · [Photos](boardpics/Lenovo/M4350q) · [EOROF](https://mp.weixin.qq.com/s/TwkhekqLRulJBIXVeoRDxA) · [Unit](https://www.goofish.com/item?id=1088925200745) · [ENERGY STAR](https://downloads.energystar.gov/bi/qplist/computers_prod_list.pdf#page=39) |
| M4500q |  | Tiny2 | None |  |  |  |  | 4th gen Intel Core | H81 (M73 Tiny platform) | 2x DDR3 SO-DIMM | 0 / 0 | 0 / 0 | Shares M73 Tiny FHKT BIOS. SATA, 65 W. · [Photos](boardpics/Lenovo/M4500q) · [Goofish](https://www.goofish.com/item?id=695119369910) · [Label](https://www.goofish.com/item?id=1100995194351) · [BIOS matrix](https://pcsupport.lenovo.com/il/he/product_security/ps500247-microarchitectural-data-sampling-mds-side-channel-vulnerabilities) · [M73 BIOS](https://support.lenovo.com/us/en/downloads/DS038325) |
| M6600q |  | Tiny3 | None |  |  |  |  | 6th gen Intel Core T-series | B150 (Lenovo) | 2x DDR4 SO-DIMM | 1 / 1 | 1 / 1 | Shares M700q FWKT BIOS. Lenovo lists B150. · [Photo](boardpics/Lenovo/M6600q/goofish-board-in-chassis.webp) · [Goofish](https://www.goofish.com/item?id=1104946448150) · [Q150 listing](https://www.goofish.com/item?id=745343687720) · [BIOS matrix](https://support.lenovo.com/us/en/product_security/len-27714) · [Lenovo list](https://iknow.lenovo.com.cn/detail/147099) |
| M8600q |  | Tiny3 |  |  |  |  |  | 6th gen Intel Core T-series | Q170 (Lenovo) | 2x DDR4 SO-DIMM (shared board) |  |  | Likely M900 Tiny counterpart. Shared IS1XX1H spare. · [Shared board](boardpics/Lenovo/M8600q/goofish-shared-is1xx1h-top.webp) · [Goofish](https://www.goofish.com/item?id=708031821007) · [Lenovo list](https://iknow.lenovo.com.cn/detail/147099) · [M900 Tiny PSREF](https://psref.lenovo.com/syspool/Sys/PDF/ThinkCentre/ThinkCentre_M900_Tiny/ThinkCentre_M900_Tiny_Spec.PDF) |
| M8600x |  | Tiny3 |  | IS1XX1H |  | JC110 |  | 6th gen Intel Core | Q170 (seller) | 2x DDR4 SO-DIMM |  |  | Possible M900x counterpart. Pictured board marked JC110 65W. · [Photos](boardpics/Lenovo/M8600x) · [Goofish](https://www.goofish.com/item?id=731261512287) · [JC110 label](https://www.goofish.com/item?id=951392914657) · [Lenovo guide](https://think.lenovo.com.cn/htmls/manual/detail_20160725111705981.html) |
| M730q          |                      |             |                            |            |        |       |            |                        |         |              |             |             | ^                                 |
| M740q          |                      |             |                            |            |        |       |            |                        |         |              |             |             |                                   |
|                |                      |             |                            |            |        |       |            |                        |         |              |             |             |                                   |

Several China-market ThinkCentres share platforms with globally named Tiny models. The documented pairings use ENERGY STAR product families or Lenovo firmware records. Matching board layouts and chipsets can suggest additional pairings, but a PCB design can span several models and chipset variants. The four-digit model numbers do not follow a consistent conversion to global model numbers.

-- todo: add machine type column
# BTB modules

todo

# Random extra notes

* Starting with the Tiny5 generation, the riser slot contains 2 PCIe links, a x8 link from the CPU and a x4 link from the PCH. The PCH link supports hot-plug (don't try it) and is for Thunderbolt support, the CPU link is for GPUs
* On the M90q gen 1 (NM-C901) schematic, the riser slot contains a bunch of extra IO for a supposed BMC card and riser with multiple slots (multiple refclks), possibly meant for unreleased server models?
* The M90q gen 1 schematic also has some extra IO on one of the M-key M.2 slots on the bottom, for some kind of dock-like device. Schematic mentions some special version for internal use at Amazon? Not sure if this is present on other models, no schematic available.
* M70q gen 1 and 2 boards are different from the M90q ones, but look nearly identical except for the CPU VRM config
* I'm not sure what the marketed difference between the M70q gen 3 and 4 and the M80q gen 3 and 4 is since they both support vPro
* Starting with the Tiny6 generation, most boards have unpopulated B-key M.2 WWAN and SIM card slots, might be meant for IoT/Edge/Server versions like the ThinkEdge SE50, but I can't find any other model beyond that one.
* The M90q gen 2 and P350 have an unpopulated footprint for a 3rd M-key M.2 NVMe slot, would be cool to try soldering that on and seeing if it works.

## Schematic observations / possible mods

Tiny5 2nd NVMe mod by badger707: https://github.com/badger707/m920q-dual-NVME  
Tiny5 PCIe bifurcation mod by badger707: https://github.com/badger707/m920q-pcie-bifurcation  

### Board ID straps
Many of these boards have a set of resistor straps that are used to set the specific SKU of the system, they often share the same board and firmware. At its simplest there is of course the different tiers from the main series, but there's also some interesting options:  
* NEC variants are for the NEC rebranded versions of these systems, setting it reduces the amount of BIOS settings and changes the boot logo to the NEC logo
* Server and Amazon versions in the Tiny6 generation? Neither of these exist publicly as far as I know, I'd love to know more about them.
* Different versions of the M70q and M80q gen 1? (LI and LC)

> <img src='docpics/Tiny5_IDs.png' width=40%/>
> <img src='docpics/Tiny5_straps.png' width=31%/>
> <img src='docpics/Tiny5_straps_board.png' width=14%/>

> ID straps from Tiny5 gen NM-B551

> <img src='docpics/Tiny6_IDs.png' width=42%/>
> <img src='docpics/Tiny6_straps.png' width=25%/>
> <img src='docpics/Tiny6_straps_board.png' width=31%/>

> ID straps from Tiny6 gen NM-C901

### Power rail capacity
#### Tiny5 NM-B551:
- 12V: 5.5A(66W), 10A(120W) OCP  
- 5V: 16A(80W)  
- 3.3V: 14A(46.2W)  
- CPU Core max rating is 104A for 35W and 133A for 65W  

12V rail OCP threshold can be increased by replacing PR1111 (12kΩ stock) with a larger size resistor (15kΩ-20kΩ) range, helps prevent shutdowns from GPU power spikes.
> <img src='docpics/Tiny5_OCP_resistor.png' width=20%/>
> <img src='docpics/Tiny5_OCP_resistor_schem.png' width=22%/>

> PR1111 (Rocset) location on board and in circuit diagram

<details>
<summary>Thanks u/limping_bear for figuring this out!</summary>

https://www.reddit.com/r/sffpc/comments/1mciui6/1l_1080p_sleeper_thinkstation_p330_rtx_a2000/

https://www.reddit.com/r/sffpc/comments/1ibpyud/lenovo_p330_tiny_i78700t_and_rtx_a2000_very/n5hem99/
</details>

#### Tiny6 NM-C901 & NM-C621:
- 12V: 10A(120W), 15A(180W) OCP (models with riser slot)
- 12V: 2A(24W), 5.1A(61.2W) OCP (models without riser slot)  
- 5V: 16A(80W)  
- 3.3V: 14A(46.2W)  
- CPU Core max rating is 104A for 35W and 133A for 65W  

12V is shared between PCIe slot and fans

### PSU ID / Current limiting circuit
#### Tiny5 NM-B551: 

System current limit is configured by ADP_ID signals (controlled by EC based on PSU detection) connecting different combinations of PR233, PR234 (30K for 65W, 14.3K for 35W) and PR235 to the current limiter setting pin. Exceeding the limit triggers prochot and throttles the CPU.  
> <img src='docpics/Tiny5_psu_straps.png' width=30%/>


Full system current limit:
- 3.86A with 65W charger (35W models)
- 4.03A with 65W charger (65W models)
- 5.18A with 90W charger (35W models)
- 5.04A with 90W charger (65W models)
- 6.97A with 135W charger (35W & 65W  models)

System doesnt detect higher powered supplies and current limit can't be set to allow any additional power above it, may even default to 65W limit on larger supplies (needs more research) 


### Unpopulated / unused options
#### Tiny5 NM-B551 VRM:
M920X and P330 have an additional VRM phase (PU404) allowing for more current draw for 65W CPU (list of parts below).  
There are also unpopulated capacitors PC458 and PC482 (in all versions) refitting which could smooth CPU power spikes.  

<details>
<summary> List of parts to add/change on m720q/m920q for 65W config: </summary>

Add:  
PU404 NCP302040MNTW G_PQFN33-19_5X5  

PL408 0.22UH_SPS-06DZIR22MEM2_32A_20%  

PC317 0.1U_0402_25V7-K  
PC424 0.1U_0402_25V7-K  
PC426 10U_1206_25V7-K  
PC427 10U_1206_25V7-K  
PC428 10U_1206_25V7-K  
PC430 .22U_0603_16V7-K  
PC431 2.2U_0603_6.3V6K  
PC434 2.2U_0603_6.3V6K  
PC436 2200P_0603_50V7-K  

PR323 2.37K_0402_1%  
PR331 100K_0402_1%  
PR335 10_0402_1%  
PR408 4.7_0805_5%  
PR410 2.2_0603_1%  
PR412 2.2_1206_5%  
PR413 0_0402_5%  
PR414 0_0402_5%  

Replace:  
PR234 30K_0402_1%  
PR330 42.2K_0402_1%  
PR351 21K_0402_1%  
PR365 133K_0402_1%  
PR367 45.3K_0402_1%  

Remove:  
PR322  

BOM:  
Fet & inductor:
- 1x NCP302040MNTW
- 1x 0.22UH SPS-06DZIR22MEM2 32A 20%

Capacitors:
- 2x 0.1U 0402 25V7-K
- 3x 10U 1206 25V7-K
- 1x .22U 0603 16V7-K
- 2x 2.2U 0603 6.3V6K
- 1x 2200P 0603 50V7-K

Resistors:
- 1x 2.37KΩ 0402 1%
- 1x 100KΩ 0402 1%
- 1x 10Ω 0402 1%
- 1x 4.7Ω 0805 5%
- 1x 2.2Ω 0603 1%
- 1x 2.2Ω 1206 5%
- 2x 0Ω 0402 5% (or just jump the pads with wire)
- 1x 30KΩ 0402 1%  
- 1x 42.2KΩ 0402 1%  
- 1x 21KΩ 0402 1%  
- 1x 133KΩ 0402 1%  
- 1x 45.3KΩ 0402 1%  


</details>
<!---
* VRM phases
* M.2 slots
* Sata ports
* Riser slots
* DC headers
* Fan headers
* more?
--->

## Riser types
### Official
| FRU         | Name                                 | Riser slot type     | Slots                            | Shipped with (does not indicate compatibility, refer to slot type)  | Comment                       |
|-------------|--------------------------------------|---------------------|----------------------------------|---------------------------------------------------------------------|-------------------------------|
| 01AJ902     | Tiny 4 Riser Card                    | Tiny4               | PCIe x16(x8, CPU)                | M910x & P320 Tiny                                                   |                               |
|             |                                      |                     |                                  |                                                                     |                               |
| 01AJ928     | Tiny5 Pcie4 Riser card               | Tiny5               | PCIe x4?                         | M720q                                                               | doesn't exist? no pics        |
| 01AJ929     | BA7H68 Rev 1.1                       | Tiny5               | PCIe x4 (PCH)                    | M720q, M920q, M920x & P330 Tiny                                     |                               |
| 01AJ940     | BA7H70 Rev 1.2                       | Tiny5               | PCIe x16(x8, CPU)                | M920x & P330 Tiny                                                   |                               |
|             |                                      |                     |                                  |                                                                     |                               |
| 5C50W00876  | BA7J56 Rev 1.0                       | Tiny6               | PCIe x4 (PCH)                    | M90q Gen 1 & 2, P340 & P350 Tiny                                    |                               |
| 5C50W00877  | BA7J58 Rev 1.0                       | Tiny6               | PCIe x16(x8, CPU)                | P340 & P350 Tiny                                                    |                               |
|             |                                      |                     |                                  |                                                                     |                               |
| 5C50W00909  | BA7K76 Rev 1.1                       | Tiny8               | PCIe x4 (PCH)                    | M90q Gen 3, 4, 5 & 6, P360, P3 & P3 Gen 2 Tiny                      | direct PRSNT -> CLKREQ        |
| 5C50W00910  | BA7K78 Rev 1.1                       | Tiny8               | PCIe x16(x8, CPU)                | P360 Tiny                                                           | direct PRSNT -> CLKREQ        |
| 5C50W00933  | BA7K78 Rev 1.2                       | Tiny8               | PCIe x16(x8, CPU)                | M90q Gen 3, P360, P3 & P3 Gen 2 Tiny                                | direct PRSNT -> CLKREQ        |
| 5C50W32107  | BA7K78 Rev 1.2                       | Tiny8               | PCIe x16(x8, CPU)                | M90q Gen 6, P3 & P3 Gen 2 Tiny                                      | uses weird CLKREQ circuit     |
| 5C50W32124  | Taisol Riser card AIC_PCIEx4         | Tiny8               | PCIe x4?                         | P3 & P3 Gen 2 Tiny                                                  | doesn't exist irl? no pics... |
| 5C50W32125  | Taisol Riser card AIC_PCIEx8 Rev 1.0 | Tiny8               | PCIe x16(x8, CPU)                | M90q Gen 5 & 6, P3 & P3 Gen 2 Tiny                                  | uses weird CLKREQ circuit     |
|             |                                      |                     |                                  |                                                                     |                               |
| 5C50W32069  | BA7N76 Rev 1.2                       | Tiny8               | PCIe x16(x8, CPU) + M.2(x4, PCH) | Neo Ultra                                                           |                               |
| 5C50W32118  | BA7O76 Rev 1.2                       | Tiny8               | PCIe x16(x8, CPU) + M.2(x4, PCH) | Neo Ultra Gen 2                                                     |                               |
|             |                                      |                     |                                  |                                                                     |                               |
| 5C51D95675  | ORION_RISER_CARD                     | P3(60) Ultra        | PCIe x16 (CPU)                   | P360 Ultra & P3 Ultra                                               |                               |
| 5C51K23021  |                                      | P3(60) Ultra        | PCIe x16 (CPU)                   | P360 Ultra, P3 Ultra & P3 Ultra Gen 2                               |                               |
| 5C51M21374  | MS-CG02 VER:1.1 Petunia Riser card   | P3(60) Ultra        | 2x PCIe x16(x8, CPU)             | P3 Ultra Gen 2                                                      |                               |
|             |                                      |                     |                                  |                                                                     |                               |


### 3rd party
| Name              | Creator           | Compatibility                   | Riser slot type  | Slots                                                                                      | Other features                                  | Comment                                                                                                                    |
|-------------------|-------------------|---------------------------------|------------------|--------------------------------------------------------------------------------------------|-------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------|
| Tinyriser v1      | WifiCable (me :3) | M720q, M920q, M920x, P330       | Tiny5 x8+4       | PCIe x16 (CPU, x8), <br>M-key M.2 (PCH, x4)                                                |                                                 |                                                                                                                            |
| Tinyriser v2      | WifiCable         | M720q, M920q, M920x, P330       | Tiny5 x8+4       | PCIe x16 (CPU, x8), <br>M-key M.2 (PCH, x4)                                                | Fan header, SSD activity LED                    |                                                                                                                            |
| Tinyriser v2.1    | WifiCable         | M720q, M920q, M920x, P330       | Tiny5 x8+4       | PCIe x16 (CPU, x8), <br>M-key M.2 (PCH, x4)                                                | Fan header, SSD activity LED                    |                                                                                                                            |
| Tinyriser6 v1     | WifiCable         | M90q gen 1 & 2, P340, P350      | Tiny6 x8+4       | PCIe x16 (CPU, x8), <br>M-key M.2 (PCH, x4)                                                | Fan header, SSD activity LED, USB port, misc IO |                                                                                                                            |
| Tiny5 M.2 Riser   | j4cbo             | M920q, M920x, P330              | Tiny5 x8+4       | PCIe x4 (open ended, CPU, x4), <br>M-key M.2 (CPU, x4), <br>M-key M.2 (PCH, x4)            | Fan header                                      | Requires motherboard mod for bifurcation                                                                                   |
| PowerRiser        | NandFarm          | M720q, M920q, M920x, P330       | Tiny5 x8+4       | PCIe x8 (open ended, CPU, x8), <br>M-key M.2 (PCH, x4)                                     | Fan header                                      |                                                                                                                            |
| M90-PowerRiser    | NandFarm          | M90q gen 1 & 2, P340, P350      | Tiny6 x8+4       | PCIe x8 (open ended, CPU, x8), <br>M-key M.2 (PCH, x4)                                     | Fan header                                      |                                                                                                                            |
| P350 Tiny7 NAS riser | 虎际科技 (Goofish branding) | P350 Tiny | Tiny6 x8+4 | PCIe x8 (CPU), <br>M.2 via adapter (PCH) | 3.3 V fan header footprint | The seven-drive layout uses the riser's M.2 connection plus two rear motherboard M.2 slots, the third motherboard M.2 slot, and separate WLAN-to-M.2, WWAN-to-M.2 and SATA-to-M.2 adapters. It requires a board with both the third M.2 and WWAN connectors populated. [Riser photos](riserpics/3rd%20party/P350%20Tiny7%20NAS%20riser) · [Goofish listing](https://www.goofish.com/item?id=970397957883) |
| Tiny6-X4+M2+M2+TF | qq8322302         | M90q gen 1, P340                | Tiny6 x8+4       | PCIe x4 (open ended, CPU, x4), <br>M-key M.2 (CPU, x4), <br>M-key M.2 (PCH, x4)            | Fan header, MicroSD slot                        | Requires motherboard mod for bifurcation                                                                                   |
| Tiny4-X4M2SATA    | qq8322302         | M910q, M910x, P320              | Tiny4 x8         | PCIe x4 (open ended, CPU, x4), <br>M-key M.2 (CPU, x4), <br>M-key M.2 (SATA)               | Fan header                                      | Requires motherboard mod for bifurcation, uses SATA FFC for SATA M.2 slot                                                  |
| Tiny4-HPX4M2SATA  | qq8322302         | M910q, M910x, P320              | Tiny4 x8         | HP FlexLOM PCIe x4 (open ended, CPU, x4), <br>M-key M.2 (CPU, x4), <br>M-key M.2 (SATA)    | Fan header                                      | Requires motherboard mod for bifurcation, uses SATA FFC fpr SATA M.2 slot, PCIe slot only compatible with HP FlexLOM cards |
| Tiny5-X4M2M2      | qq8322302         | M920q, M920x, P330              | Tiny5 x8+4       | PCIe x4 (open ended, CPU, x4), <br>M-key M.2 (CPU, x4), <br>M-key M.2 (PCH, x4)            | Fan header                                      | Requires motherboard mod for bifurcation                                                                                   |
| Tiny5-HPX4M2M2    | qq8322302         | M920q, M920x, P330              | Tiny5 x8+4       | HP FlexLOM PCIe x4 (open ended, CPU, x4), <br>M-key M.2 (CPU, x4), <br>M-key M.2 (PCH, x4) | Fan header                                      | Requires motherboard mod for bifurcation, PCIe slot only compatible with HP FlexLOM cards                                  |
| Tiny5-X8M2SATA    | qq8322302         | M720q(?), M920q, M920x, P330    | Tiny5 x8+4       | PCIe x8 (open ended, CPU, x8), <br>M-key M.2 (PCH, x4), <br>M-key M.2 (SATA)               | Fan header                                      | Uses SATA FFC for SATA M.2 slot, creator says M720q is not compatible but I think it should work in there, no bifurcation  |
| Tiny8 x8 144W v1  | 飞雪007             |                                 |                  |                                                                                            |                                                 |                                                                                                                            |
| Tiny8 x8 144W v2  | 飞雪007             |                                 |                  |                                                                                            |                                                 |                                                                                                                            |
| Tiny8 x8+4 500W?  | 飞雪007             |                                 |                  |                                                                                            |                                                 |                                                                                                                            |
|                   |                   |                                 |                  |                                                                                            |                                                 |                                                                                                                            |
|                   |                   |                                 |                  |                                                                                            |                                                 |                                                                                                                            |
|                   |                   |                                 |                  |                                                                                            |                                                 |                                                                                                                            |
|                   |                   |                                 |                  |                                                                                            |                                                 |                                                                                                                            |

Links:  
Tinyriser:         https://github.com/a-little-wifi/Tinyriser  
Tinyriser6:        https://github.com/a-little-wifi/Tinyriser6  
Tiny5 M.2 Riser:   https://github.com/j4cbo/tiny5-m2-riser  
PowerRiser:        https://github.com/nandfarm/PowerRiser  
M90-PowerRiser:    https://github.com/nandfarm/M90-PowerRiser  
Tiny6-X4+M2+M2+TF: https://github.com/qq8322302/Tiny6-P340-pcie-bifurcation-expansion-card  
Tiny4/Tiny5 qq8322302: https://github.com/qq8322302/Lenovo-Tiny-Serial-PCIE-Expansion-Card  

Tiny8 x8+4 300W: https://www.goofish.com/item?id=1031097583387  
Tiny8 x8 144W v1: https://www.goofish.com/item?id=782784751132  
Tiny8 x8 144W v2: https://www.goofish.com/item?id=1021220713307  
Tiny8 x8+4 500W: https://www.goofish.com/item?id=1031100415913  
P3 Ultra Gen 2 x8 + M.2: https://www.goofish.com/item?id=1021219197213  
Tiny8 x8+4 150W: https://www.goofish.com/item?id=980539380390  
Tiny5 x8+4xM2: https://www.goofish.com/item?id=995835849127  
Tiny6 x4+M2+M2+TF: https://www.goofish.com/item?id=905599529763  

Pictures:  
https://github.com/a-little-wifi/TinySecrets/tree/main/riserpics  

### Tiny8 x16 riser issues:

There seem to be problems with certain PCIe cards not working in the official Tiny8 x16 riser, mostly x4 and x1 width cards.  
It does not seem to be an issue with the PRSNT pins on the PCIe slot, it's been confirmed that there is continuity between the pins for x1, x4 and x8 to the one for x16.  
I can't really figure out why some cards wouldn't be working in this riser, maybe something weird about the CPU lanes only supporting certain kinds of cards on this generation?  
Any information about known working/not working cards would be helpful to see if there's any pattern/consistency to it.  

<details>
<summary> List of tested cards: </summary>

Working:
- Intel X520-DA2 PCIe x8 (E10G42BTDA)
- Radeon Pro WX 2100 (PCIe x8)

Not Working:
- StarTech I225-V PCIe x4 (PR42GI-NETWORK-CARD)
- Dynamode USB 3.0 PCIe x1
- Radeon Pro WX 2100 (PCIe x4, 8th lane taped)
- XFX RX 6400 (PCIe x4)

</details>

## PCIe layout
todo  
### Tiny5:
#### M720q, M920q, M920x and P330 (NM-B551):
* DMI 3.0 x4 from CPU to PCH (B360 or Q370)
* Riser PCIe 3.0 x8 from CPU (lanes 0-7)
* Riser PCIe 3.0 x4 from PCH (lanes 9-12)
* SSD1 PCIe 3.0 x4 from PCH (lanes 21-24)
* SSD2 PCIe 3.0 x4 from PCH (lanes 17-20) (SATA support on lane 17) (PCIe not supported on B360/M720q, only SATA)
* 2.5" SATA 6Gb/s from PCH (lane 13)
* LAN PCIe 3.0 x1 from PCH (lane 5)
* Wifi PCIe 3.0 x1 from PCH (lane 6)
* BTB USB 3.0 from PCH (lane 1) (not supported on B360/M720q)

### Tiny6:
#### M70q gen 1 and M80q gen 1 (NM-C621):
* DMI 3.0 x4 from CPU to PCH (H470 or Q470)
* ?

#### P340 and M90q gen 1 (NM-C901):
* DMI 3.0 x4 from CPU to PCH (Q470)
* Riser PCIe 3.0 x8 from CPU (lanes 8-15)
* Riser PCIe 3.0 x4 from PCH (lanes 9-12)
* SSD1 PCIe 3.0 x4 from PCH (lanes 21-24)
* SSD2 PCIe 3.0 x4 from PCH (lanes 17-20) (SATA support on lane 17)
* 2.5" SATA 6Gb/s from PCH (lane 13)
* LAN PCIe 3.0 x1 from PCH (lane 5)
* Wifi PCIe 3.0 x1 from PCH (lane 6)
* BTB USB 3.0 from PCH (lane 1)
* USB-C USB 3.0 from PCH (lane 2)
* WWAN PCIe 3.0 x1 from PCH (lane 15)

### Tiny7:
#### P350 and M90q gen 2 (NM-D321):
* DMI 3.0 x8 from CPU to PCH (Q570)
* Riser PCIe 3.0 x8 from CPU (lanes 0-7)
* SSD1 PCIe 4.0 x4 from CPU (lanes ?-?)
* SSD2 PCIe 4.0 x4 from CPU (lanes ?-?)
* SSD3 PCIe 4.0? x4 from CPU (lanes 16-19) (unpopulated slot)
* Riser PCIe 3.0 x4 from PCH (lanes ?-?)
* 2.5" SATA 6Gb/s from PCH (lane ?)
* unpopulated SATA2 from PCH (lane ?)
* LAN PCIe 3.0 x1 from PCH (lane ?)
* Wifi PCIe 3.0 x1 from PCH (lane ?)
* WWAN PCIe 3.0 x1 from PCH (lane ?)

P350/M90q gen 2 has the NVMe slots connected to the CPU instead of the PCH, for PCIe 4.0 support (Q570 itself doesn't support PCIe 4.0, 11th gen CPUs do).  
Tiny7 is pretty awesome for SSD bandwidth, especially if you solder the 3rd slot.

### Tiny8:
#### NM-D581 Rev 0.5 prototype board:
* DMI 4.0 x8 from CPU to PCH (Q670 ES)
* Riser PCIe ?.0 x8 from CPU (lanes 8-15)

### Tiny9:
#### P3 Tiny and M90q gen 4 (NM-E881):
* DMI 4.0 x8 from CPU to PCH (Q670)
* Riser PCIe 4.0 x8 from CPU (lanes ?-?)
* SSD1 PCIe 4.0 x4 from PCH (lanes 21-24/25-28?)
* SSD2 PCIe 4.0 x4 from PCH (lanes 21-24/25-28?)
* Riser PCIe ?.0 x4 from PCH (lanes ?-?)
* 2.5" SATA 6Gb/s from PCH (lane ?)
* unpopulated SATA2 from PCH (lane ?)
* LAN PCIe ?.0 x1 fro PCH (lane ?)
* Wifi PCIe 3.0 x1 from PCH (lane 8)
* WWAN PCIe ?.0 x1 from PCH (lane ?)

> !! **Help requested:** If you have a machine not (completely) listed here running Windows, a screenshot of Device Manager in 'Devices by connection' mode or HWINFO showing all the PCIe devices and associated root ports would be very helpful for documenting this across all generations. (better to have as many slots populated as possible for this)


## NEC rebrands
todo

## Known prototype boards

| Generation  | Riser slot type            | Board name | Color | Design | Model | Board code | Revision | Chipset | Memory type  | M-key slots | B-key slots | Comment                                                        |
|-------------|----------------------------|------------|-------|--------|-------|------------|----------|---------|--------------|-------------|-------------|----------------------------------------------------------------|
| Tiny3       |                            |            |       |        |       |            | 0.2 / 0.3 |         |              |             |             | M715q Gen 2 test boards with replaceable BIOS chips, as reported by [羽中RF](https://post.smzdm.com/p/ao9gqnzr/). |
| Tiny4       |                            | IQ2X0IH    | Blue  |        |       |            | 0.3      |         |              |             |             | [In-chassis photo](boardpics/Lenovo/Prototypes/IQ2X0IH%20Rev%200.3) |
| Tiny6       | Tiny6 x8+4 unpopulated     | IQ4X0IL    | Blue  | LCFC   | GH470 | NM-C621    | 0.2      | H470?   | 2x DDR4      | 1-2 / 2     | 0 / 1       | Uses a different kind of ethernet jack                         |
| Tiny6       | Tiny6 x8+4 unpopulated     | IQ4X0IL1   | Green | LCFC   | GH470 | NM-C621    | 0.3      | B460?   | 2x DDR4      | 1 / 2       | 0 / 1       |                                                                |
| Tiny6       | Tiny6 x4-only unpopulated  | AM4IV      | Blue  | USI    |       |            | 0.2      |         | 2x DDR4      | 1 / 2       | 0 / 1       | [Board photos](boardpics/Lenovo/Prototypes/AM4IV%20Ver%200.2)  |
| Tiny6       |                            | AM4IV      | Green | USI    |       |            | 0.4      |         |              |             | 0 / 1       | [Photographed with Ryzen 5 5600G and Athlon Gold PRO 4150GE](boardpics/Lenovo/Prototypes/AM4IV%20Ver%200.4) |
| Tiny7       | Tiny6 x8+4 unpopulated     | IB5X0IL2   | Blue  | LCFC   | HB560 | NM-D331    | 0.2      |         | 2x DDR4      | 1 / 2       | 0 / 1       |                                                                |
| Tiny7       | Tiny6 x8+4                 | IQ5X0IL1   | Blue  | LCFC   | HQ570 | NM-D321    | 0.3      | Q570?   | 2x DDR4      | 3 / 3       | 1 / 1       |                                                                |
| Tiny7       | Tiny6 x8+4                 | IQ5X0IL1   | Green | LCFC   | HQ570 | NM-D321    | 0.4      | Q570?   | 2x DDR4      | 2-3 / 3     | 0 / 1       | has some 0Ω jumpers where rev 1.0 has them embedded in the pcb |
| Tiny7       | Tiny6 x8+4                 | IQ5X0IL1   | Green | LCFC   | HQ570 | NM-D321    | 0.5      | Q570?   | 2x DDR4      | 3 / 3       | 1 / 1       |                                                                |
| Tiny8       | Tiny8 x8+4                 | IQ6X0IL1   | Blue  | LCFC   | HQ670 | NM-D581    | 0.5      | Q670?   | 2x DDR5      | 3 / 3       | 1 / 1       | has CFG2 pulled up correctly, unlike production model          |
| Tiny8       | Tiny8 x8+4                 | IQ6X0IL1   | Green | LCFC   | HQ670 | NM-D581    | 0.6      | Q670?   | 2x DDR5      | 3 / 3       | 0?/ 1       | Two rear SSD sockets and a front M2_SSD3 connector             |
| Tiny8       | Tiny8 x8+4                 | IQ6X0IL1   | Green | LCFC   | HQ670 | NM-D581    | 0.7      | Q670?   | 2x DDR5      | 2 / 2       | 0?/ 1       |                                                                |
| Tiny8       | Tiny8 x8+4                 | IQ6X0IL1   | Red   |        |       |            |          |         | 2x DDR5      |             |             | [Board photos](boardpics/Lenovo/Prototypes/IQ6X0IL1%20Red)     |
| Tiny8       | Riser footprint unpopulated | IQ6X0IL1   | Red   |        | HQ670 | NM-D581    | 0.2      |         |              |             |             | PCB dated 2020-12-03. [Board photo](boardpics/Lenovo/Prototypes/NM-D581%20Rev%200.2/top.webp) |
| Tiny8       | weird x4 unpopulated       | IQ6X0IL2   | Blue  | LCFC   | HB660 | NM-D861    | 0.2      |         | 2x DDR4      | 1 / 2       | 0 / 1       | [Board photos](boardpics/Lenovo/Prototypes/NM-D861%20Rev%200.2) |
| Tiny8       | weird x4 unpopulated       | IQ6X0IL2   | Red   | LCFC   | HB660 | NM-D861    | 0.3      |         | 2x DDR4      | 2 / 2       | 0 / 1       | Sticker says 'Tiny 8 SDV2'                                     |
| Tiny8?      | None                       | AM5IL      | Blue  | LCFC   | LKN30 | NM-F661    | 0.2      |         | 2x DDR5      | 2 / 2       | 0 / 0       |                                                                |
| Tiny9 (P3 Tiny test unit) | Populated, marked PCIe x8 | IQ6X0IL1 | Green | LCFC | HQ670 | NM-D581 | 1.0 | QXT6 (ES) | | | 1 populated (WWAN) | Socketed BIOS, NCP302150 stages, P360 Tiny socket capacitor layout. · [Photos](boardpics/Lenovo/Prototypes/NM-D581%20Rev%201.0%20%28P3%20Tiny%20test%20board%29) · [羽中RF](https://post.smzdm.com/p/aevle79q/) |
| Tiny10      | None                       | IQ6X0IL4   | Blue  | LCFC   | LQ672 | NM-F911    | 0.2      |         | 2x DDR5      | 2 / 2       | 0 / 0       |                                                                |
| P360 Ultra  | Ultra x16 riser + x8(x4) slot | IW680IV    | Blue  |        |       | Saiph      | 0.2      |         | 2x DDR5      | 2 / 2       |             | Two unpopulated topside SO-DIMM footprints. [In-chassis photos](boardpics/Lenovo/Prototypes/Saiph%20V0.2%20%282DPC%29) |
| P360 Ultra  | Ultra x16 riser + x8(x4) slot | IW680IV    | Green |        |       | Saiph      | 0.3      |         | 4x DDR5      | 2 / 2       |             | [In-chassis photos](boardpics/Lenovo/Prototypes/Saiph%20V0.3)  |

## Heatsink part numbers/compatibility
todo

## Parts links with hi-res images
<details>
<summary> Click here to view links </summary>

https://pcsupport.lenovo.com/nl/en/products/desktops-and-all-in-ones/thinkcentre-m-series-desktops/thinkcentre-m700-tiny/10hy/parts/display/compatible  
https://pcsupport.lenovo.com/nl/en/products/desktops-and-all-in-ones/thinkcentre-m-series-desktops/thinkcentre-m710q/10mr/parts/display/compatible  
https://pcsupport.lenovo.com/us/en/products/desktops-and-all-in-ones/thinkcentre-m-series-desktops/m720q/10t7/parts/display/compatible  
https://pcsupport.lenovo.com/nl/en/products/desktops-and-all-in-ones/thinkcentre-m-series-desktops/m70q/11dt/parts/display/compatible  
https://pcsupport.lenovo.com/nl/en/products/desktops-and-all-in-ones/thinkcentre-m-series-desktops/thinkcentre-m70q-gen-2/11n3/parts/display/compatible  
https://pcsupport.lenovo.com/nl/en/products/desktops-and-all-in-ones/thinkcentre-m-series-desktops/thinkcentre-m70q-gen-3/11t3/parts/display/compatible  
https://pcsupport.lenovo.com/nl/en/products/desktops-and-all-in-ones/thinkcentre-m-series-desktops/thinkcentre-m70q-gen-4/12e6/parts/display/compatible  
https://pcsupport.lenovo.com/bl/en/products/desktops-and-all-in-ones/thinkcentre-m-series-desktops/thinkcentre-m70q-gen-5/12td/parts/display/compatible  
https://pcsupport.lenovo.com/nl/en/products/desktops-and-all-in-ones/thinkcentre-m-series-desktops/thinkcentre-m70q-gen-6/13a4/parts/display/compatible  


https://pcsupport.lenovo.com/nl/en/products/desktops-and-all-in-ones/thinkcentre-m-series-desktops/thinkcentre-m900/10fc/parts/display/compatible  
https://pcsupport.lenovo.com/nl/en/products/desktops-and-all-in-ones/thinkcentre-m-series-desktops/thinkcentre-m910q/10mv/parts/display/compatible  
https://pcsupport.lenovo.com/nl/en/products/desktops-and-all-in-ones/thinkcentre-m-series-desktops/thinkcentre-m920q/10rr/parts/display/compatible  
https://pcsupport.lenovo.com/nl/en/products/desktops-and-all-in-ones/thinkcentre-m-series-desktops/thinkcentre-m80q/11dn/parts/display/compatible  
https://pcsupport.lenovo.com/nl/en/products/desktops-and-all-in-ones/thinkcentre-m-series-desktops/thinkcentre-m80q-gen-3/11u1/parts/display/compatible  
https://pcsupport.lenovo.com/nl/en/products/desktops-and-all-in-ones/thinkcentre-m-series-desktops/thinkcentre-m80q-gen-4/12ea/parts/display/compatible  


https://pcsupport.lenovo.com/nl/en/products/desktops-and-all-in-ones/thinkcentre-m-series-desktops/thinkcentre-m900x/10lx/parts/display/compatible  
https://pcsupport.lenovo.com/nl/en/products/desktops-and-all-in-ones/thinkcentre-m-series-desktops/thinkcentre-m910x/10my/parts/display/compatible  
https://pcsupport.lenovo.com/nl/en/products/desktops-and-all-in-ones/thinkcentre-m-series-desktops/thinkcentre-m920x/10s0/parts/display/compatible  
https://pcsupport.lenovo.com/nl/en/products/desktops-and-all-in-ones/thinkcentre-m-series-desktops/thinkcentre-m90q/11dh/parts/display/compatible  
https://pcsupport.lenovo.com/nl/en/products/desktops-and-all-in-ones/thinkcentre-m-series-desktops/thinkcentre-m90q-gen-2/11mq/parts/display/compatible  
https://pcsupport.lenovo.com/nl/en/products/desktops-and-all-in-ones/thinkcentre-m-series-desktops/thinkcentre-m90q-gen-3/11u6/parts/display/compatible  
https://pcsupport.lenovo.com/nl/en/products/desktops-and-all-in-ones/thinkcentre-m-series-desktops/thinkcentre-m90q-gen-4/12eh/parts/display/compatible  
https://pcsupport.lenovo.com/bl/en/products/desktops-and-all-in-ones/thinkcentre-m-series-desktops/thinkcentre-m90q-gen-5/12th/parts/display/compatible  
https://pcsupport.lenovo.com/nl/en/products/desktops-and-all-in-ones/thinkcentre-m-series-desktops/thinkcentre-m90q-gen-6/13ac/parts/display/compatible  


https://pcsupport.lenovo.com/nl/en/products/workstations/thinkstation-p-series-workstations/thinkstation-p320-tiny/30c2/parts/display/compatible  
https://pcsupport.lenovo.com/nl/en/products/workstations/thinkstation-p-series-workstations/thinkstation-p330-tiny/30cf/parts/display/compatible  
https://pcsupport.lenovo.com/nl/en/products/workstations/thinkstation-p-series-workstations/thinkstation-p340-tiny/30df/parts/display/compatible  
https://pcsupport.lenovo.com/nl/en/products/workstations/thinkstation-p-series-workstations/thinkstation-p350-tiny/30eg/parts/display/compatible  
https://pcsupport.lenovo.com/nl/en/products/workstations/thinkstation-p-series-workstations/thinkstation-p360-tiny/30f8/parts/display/compatible  
https://pcsupport.lenovo.com/nl/en/products/workstations/thinkstation-p-series-workstations/thinkstation-p3-tiny/30h2/parts/display/compatible  
https://pcsupport.lenovo.com/nl/en/products/workstations/thinkstation-p-series-workstations/tihnkstation-p3-tiny-gen-2/30k3/parts/display/compatible  


https://pcsupport.lenovo.com/nl/en/products/workstations/thinkstation-p-series-workstations/thinkstation-p360-ultra/30g2/parts/display/compatible  
https://pcsupport.lenovo.com/nl/en/products/workstations/thinkstation-p-series-workstations/thinkstation-p3-ultra/30ha/parts/display/compatible  
https://pcsupport.lenovo.com/nl/en/products/workstations/thinkstation-p-series-workstations/thinkstation-p3-ultra-sff-gen-2/30j3/parts/display/compatible  

https://pcsupport.lenovo.com/nl/en/products/workstations/thinkstation-p-series-workstations/thinkstation-pgx/30kl/parts/display/compatible  

https://pcsupport.lenovo.com/us/en/products/desktops-and-all-in-ones/thinkcentre-neo-series-desktops/thinkcentre-neo-ultra/12w1/parts/display/compatible  
https://pcsupport.lenovo.com/nl/en/products/desktops-and-all-in-ones/thinkcentre-neo-series-desktops/thinkcentre-neo-ultra-gen-2/13bg/parts/display/compatible  

https://pcsupport.lenovo.com/nl/en/products/desktops-and-all-in-ones/thinkcentre-m-series-desktops/m715q/10m2/parts/display/compatible  
https://pcsupport.lenovo.com/nl/en/products/desktops-and-all-in-ones/thinkcentre-m-series-desktops/m715q-2nd-gen/10vg/parts/display/compatible  
https://pcsupport.lenovo.com/us/en/products/desktops-and-all-in-ones/thinkcentre-m-series-desktops/m75q-1/11a4/parts/display/compatible  
https://pcsupport.lenovo.com/us/en/products/desktops-and-all-in-ones/thinkcentre-m-series-desktops/thinkcentre-m75q-gen-2/11jj/parts/display/compatible  
https://pcsupport.lenovo.com/us/en/products/desktops-and-all-in-ones/thinkcentre-m-series-desktops/thinkcentre-m75q-gen-5/12rq/parts/display/compatible  
https://pcsupport.lenovo.com/us/en/products/desktops-and-all-in-ones/thinkcentre-m-series-desktops/thinkcentre-m75q-gen-6/13jt/parts/display/compatible  

https://pcsupport.lenovo.com/nl/en/products/desktops-and-all-in-ones/thinkcentre-neo-series-desktops/thinkcentre-neo-50q-gen-4/12lh/parts/display/compatible  
https://pcsupport.lenovo.com/nl/en/products/desktops-and-all-in-ones/thinkcentre-neo-series-desktops/thinkcentre-neo-50q-gen-5/13b9/parts/display/compatible  
https://pcsupport.lenovo.com/nl/nl/products/desktops-and-all-in-ones/thinkcentre-neo-series-desktops/thinkcentre-neo-50q-gen-6/13hr/parts/display/compatible  
https://pcsupport.lenovo.com/nl/nl/products/desktops-and-all-in-ones/thinkcentre-neo-series-desktops/thinkcentre-neo-50q-gen-7/13ss/parts/display/compatible  
https://pcsupport.lenovo.com/nl/en/products/desktops-and-all-in-ones/thinkcentre-neo-series-desktops/thinkcentre-neo-50q-qc/13c8/parts/display/compatible  
https://pcsupport.lenovo.com/nl/en/products/desktops-and-all-in-ones/thinkcentre-neo-series-desktops/thinkcentre-neo-55q-gen-6/13gn/parts/display/compatible  

~~https://pcsupport.lenovo.com/nl/en/products/desktops-and-all-in-ones/v-series-desktops-and-aio/lenovo-v100q/13ge/parts/display/compatible~~  
https://pcsupport.lenovo.com/nl/nl/products/desktops-and-all-in-ones/v-series-desktops-and-aio/lenovo-v100q/13gf/parts/display/compatible  
https://pcsupport.lenovo.com/nl/nl/products/desktops-and-all-in-ones/v-series-desktops-and-aio/lenovo-v105q/13q2/parts/display/compatible  


https://pcsupport.lenovo.com/nl/en/products/desktops-and-all-in-ones/thinkcentre-m-series-desktops/thinkcentre-m90n-1/11ad/parts/display/compatible  
https://pcsupport.lenovo.com/nl/en/products/desktops-and-all-in-ones/thinkcentre-m-series-desktops/thinkcentre-m75n/11bs/parts/display/compatible  

https://pcsupport.lenovo.com/nl/en/products/desktops-and-all-in-ones/600-series/620s-03ikl/90hc/parts/display/compatible  
https://pcsupport.lenovo.com/nl/en/products/desktops-and-all-in-ones/5-series/mini-5-01imh05/90q6/parts/display/compatible  
https://pcsupport.lenovo.com/nl/en/products/desktops-and-all-in-ones/5-series/ideacentre-mini-5-01iaq7/90ub/parts/display/compatible  
https://pcsupport.lenovo.com/nl/en/products/desktops-and-all-in-ones/5-series/lenovo-ideacentre-mini-01irh8/90w2/parts/display/compatible  
https://pcsupport.lenovo.com/nl/en/products/desktops-and-all-in-ones/5-series/ideacentre-mini-01q8x10/91b6/parts/display/compatible  
https://pcsupport.lenovo.com/nl/en/products/desktops-and-all-in-ones/5-series/ideacentre-mini-01irh10r/91b2/parts/display/compatible  
https://pcsupport.lenovo.com/nl/en/products/desktops-and-all-in-ones/yoga-mini-series/yoga-mini-01iph11/91e6/parts/display/compatible  

https://smartsupport.lenovo.com/nl/en/products/smart/smart-edge/thinkedge-se10/12nh/parts/display/compatible  
https://smartsupport.lenovo.com/nl/en/products/smart/smart-edge/thinkedge-se30/11na/parts/display/compatible  
https://smartsupport.lenovo.com/us/en/products/smart/smart-edge/thinkedge-se50/11rj/parts/display/compatible  
https://smartsupport.lenovo.com/nl/en/products/smart/smart-edge/thinkedge-se70/12a6/parts/display/compatible  
https://smartsupport.lenovo.com/nl/en/products/smart/commercial-iot/epc300/11b3/parts/display/compatible  
https://smartsupport.lenovo.com/nl/en/products/smart/smart-edge/thinkedge-se10n-gen2/13lj/parts/display/compatible  
https://smartsupport.lenovo.com/nl/en/products/smart/smart-edge/thinkedge-se30n-gen2/13lv/parts/display/compatible  
https://smartsupport.lenovo.com/nl/en/products/smart/smart-edge/thinkedge-se50a-12-gen1/13mr/parts/display/compatible  
https://smartsupport.lenovo.com/nl/en/products/smart/smart-edge/thinkedge-se60n-gen2/13mc/parts/display/compatible  

https://pcsupport.lenovo.com/us/en/products/desktops-and-all-in-ones/thinkcentre-m-series-desktops/thinkcentre-m625q/10tj/parts/display/compatible  
https://pcsupport.lenovo.com/us/en/products/desktops-and-all-in-ones/thinkcentre-m-series-desktops/thinkcentre-m630e/10ym/parts/display/compatible  
https://pcsupport.lenovo.com/nl/en/products/desktops-and-all-in-ones/thinkcentre-m-series-desktops/thinkcentre-m60e-tiny/11lu/parts/display/compatible  
https://pcsupport.lenovo.com/nl/en/products/desktops-and-all-in-ones/chromebox/thinkcentre-m60q-chromebox/12c6/parts/display/compatible  

https://smartsupport.lenovo.com/nl/en/products/smart/smart-collaboration/thinksmart-core-ip-controller-full-room-kit-microsoft-teams-rooms/12qn/parts/display/compatible  
https://smartsupport.lenovo.com/nl/en/products/smart/smart-collaboration/thinksmart-core-gen-2-and-ip-controller-room-kits/12we/parts/display/compatible  
https://smartsupport.lenovo.com/nl/en/products/smart/smart-collaboration/thinksmart-tiny-kit/12xh/parts/display/compatible  
https://smartsupport.lenovo.com/nl/en/products/smart/smart-collaboration/thinksmart-hub-500/10v5/parts/display/compatible  
https://smartsupport.lenovo.com/nl/en/products/smart/smart-collaboration/thinksmart-hub-zoom/11h2/parts/display/compatible  
https://smartsupport.lenovo.com/nl/en/products/smart/smart-collaboration/thinksmart-hub-3/13sm/parts/display/compatible  
https://smartsupport.lenovo.com/nl/en/products/smart/smart-collaboration/thinksmart-one-ip-controller-microsoft-teams-rooms/12bw/parts/display/compatible  

https://smartsupport.lenovo.com/nl/en/products/smart/smart-retail/thinkcentre-pos/12su/parts/display/compatible  

https://smartsupport.lenovo.com/us/en/products/smart/commercial-iot/iot-520/10yj/parts/display/compatible  


</details>

# Dell Optiplex Micro/MFF and Precision Compact/CFF

Dell’s numbered board layouts are linked with their original manual pages for the connector legends. Service board views show the motherboard during removal.

| Series    | Model              | Riser slot type      | Board name                 | Design   | Model  | Board code | CPU type      | Chipset | Memory type  | M-key slots | Comment                                                        |
|-----------|--------------------|----------------------|----------------------------|----------|--------|------------|---------------|---------|--------------|-------------|----------------------------------------------------------------|
| Optiplex  | 3020M              | None                 | Dogfish_Entry              | Wistron  | PIH81R | 13124-1    | 4th gen       | H81     | 2x DDR3L     |0 / 1 (B-key)| [Board layout](boardpics/Dell/3020M/3020m-system-board-layout.jpg) · [Dell manual, p. 31](https://dl.dell.com/topicspdf/optiplex-3020m-desktop_owners-manual_en-us.pdf#page=31) |
| Optiplex  | 3040 Micro         | None                 | ?                          | ?        |        |            | 6th gen       | H110    | 2x DDR3L     | 0 / 1       | Maybe made by Foxconn? · [Board layout](boardpics/Dell/3040%20Micro/3040-micro-system-board-layout.jpg) · [Dell manual, p. 17](https://dl.dell.com/content/manual34753913-optiplex-3040m-owner-s-manual.pdf?language=en-us#page=17) |
| Optiplex  | 3050 Micro         | None                 | D8-MFF-BF                  | Pegatron |        |            | 6th/7th gen   | B250    | 2x DDR4 2400 | 1 / 1       | [Board layout](boardpics/Dell/3050%20Micro/3050-micro-system-board-layout.jpg) · [Dell manual, p. 26](https://dl.dell.com/content/manual23889865-optiplex-3050-micro-owner-s-manual.pdf?language=en-us#page=26) |
| Optiplex  | 3060 Micro         | None                 | IPCFL-CG                   | Pegatron |        |            | 8th gen       | H370    | 2x DDR4 2666 | 1 / 1       | [Board layout](boardpics/Dell/3060%20Micro/3060-micro-system-board-layout.jpg) · [Dell manual, p. 13](https://dl.dell.com/topicspdf/optiplex-3060-desktop_service-manual3_en-us.pdf#page=13) |
| Optiplex  | 3070 Micro         | None                 | D9.5_MFF IPCFL-CG          | Pegatron |        |            | 8th/9th gen   | H370    | 2x DDR4 2666 | 1 / 1       | Same as 3060 Micro · [Service board view](boardpics/Dell/3070%20Micro/3070-micro-service-board-view.jpg) · [Dell manual, p. 74](https://dl.dell.com/topicspdf/optiplex-3070-desktop_service-manual3_en-us.pdf#page=74) |
| Optiplex  | 3080 Micro         | None                 | IPCML-CT                   | Pegatron |        |            | 10th gen      | B460    | 2x DDR4 2666 | 1 / 1       | [Board layout](boardpics/Dell/3080%20Micro/3080-micro-system-board-layout.jpg) · [Dell manual, p. 12](https://dl.dell.com/content/manual40950501-optiplex-3080-micro-setup-and-specifications.pdf?language=en-us#page=12) |
| Optiplex  | 3090 Micro         | None                 | IPCML-RN/ZB                | Pegatron |        |            | 10th gen      | Q470    | 2x DDR4 2666 | 1 / 2       | why Q470? Dell’s service illustration shows a board marked IPCML-CT. · [Service board view](boardpics/Dell/3090%20Micro/3090-micro-service-board-view.jpg) · [Dell manual, p. 48](https://dl.dell.com/topicspdf/optiplex-3090-desktop_owners-manual7_en-us.pdf#page=48) |
| Optiplex  | 3000 Micro         | None                 | D1? ADL 6L                 | Wistron  | 0FJ05? | ??_040-1A  | 12th gen      | B660    | 2x DDR4 3200 | 1 / 2       | Back to Wistron lol (also it's yellow) · [Board layout](boardpics/Dell/3000%20Micro/3000-micro-system-board-layout.jpg) · [Dell manual, p. 51](https://dl.dell.com/content/manual45303388-optiplex-3000-micro-service-manual.pdf?language=en-us#page=51) |
|           |                    |                      |                            |          |        |            |               |         |              |             |                                                                |
| Optiplex  | 5050 Micro         | None                 | D8-MFF-AF                  | Pegatron |        |            | 6th/7th gen   | Q270    | 2x DDR4 2400 | 1 / 1       | 3050 Micro but Q270 and more USB3 · [Board layout](boardpics/Dell/5050%20Micro/5050-micro-system-board-layout.jpg) · [Dell manual, p. 21](https://dl.dell.com/topicspdf/optiplex-5050-desktop_owners-manual2_en-us.pdf#page=21) |
| Optiplex  | 5060 Micro         | None                 | IPCFL-BS/EK                | Pegatron |        |            | 8th gen       | Q370    | 2x DDR4 2666 | 1 / 1       | 3060 Micro but Q370, USB-C, more USB3 and 2x DP · [Board layout](boardpics/Dell/5060%20Micro/5060-micro-system-board-layout.jpg) · [Dell manual, p. 15](https://dl.dell.com/topicspdf/optiplex-5060-desktop_Service-Manual3_en-us.pdf#page=15) |
| Optiplex  | 5070 Micro         | None                 | IPCFL-BS/EK                | Pegatron |        |            | 8th/9th gen   | Q370    | 2x DDR4 2666 | 1 / 1       | Same as 5060 Micro · [Service board view](boardpics/Dell/5070%20Micro/5070-micro-service-board-view.jpg) · [Dell manual, p. 43](https://dl.dell.com/topicspdf/optiplex-5070-desktop_Service-Manual3_en-us.pdf#page=43) |
| Optiplex  | 5080 Micro         | None                 | IPCML-RN/ZB                | Pegatron |        |            | 10th gen      | Q470    | 2x DDR4 2666 | 1 / 2       | Same as 3090 Micro but with extra front USB-C · [Service board view](boardpics/Dell/5080%20Micro/5080-micro-service-board-view.jpg) · [Dell manual, p. 48](https://dl.dell.com/content/manual18840021-optiplex-5080-micro-service-manual.pdf?language=en-us#page=48) |
| Optiplex  | 5090 Micro         | None                 | IPRKL-BO/CB                | Pegatron |        |            | 10th/11th gen | Q570    | 2x DDR4 3200 | 1 / 2       | [Board layout](boardpics/Dell/5090%20Micro/5090-micro-system-board-layout.jpg) · [Dell manual, p. 11](https://dl.dell.com/content/manual35806322-optiplex-5090-micro-form-factor-setup-and-specifications.pdf?language=en-us#page=11) |
| Optiplex  | 5000 Micro         | None                 | D12 ADL 6L                 | Wistron  | 0FJ04? | 202040-1A  | 12th gen      | Q670    | 2x DDR4 3200 | 1 / 2       | 3000 Micro but Q670, front/rear(option) USB-C, 2xDP, more USB3 · [Board layout](boardpics/Dell/5000%20Micro/5000-micro-system-board-layout.jpg) · [Dell manual, p. 52](https://dl.dell.com/content/manual47039438-optiplex-5000-micro-service-manual.pdf?language=en-us#page=52) |
|           |                    |                      |                            |          |        |            |               |         |              |             |                                                                |
| Optiplex  | 7040 Micro         | None                 | ?                          | ?        |        |            | 6th gen       | Q170    | 2x DDR4 2133 | 1 / 1       | Same as 3040 Micro but Q170, DDR4, more USB3, M-key populated · [Board layout](boardpics/Dell/7040%20Micro/7040-micro-system-board-layout.jpg) · [Dell manual, p. 16](https://dl.dell.com/topicspdf/optiplex-7040-desktop_owners-manual2_en-us.pdf#page=16) |
| Optiplex  | 7050 Micro         | None                 | D8-MFF-SF                  | Pegatron |        |            | 6th/7th gen   | Q270    | 2x DDR4 2400 | 1 / 1       | Same as 3050 Micro but Q270, USB-C and more USB3 · [Board layout](boardpics/Dell/7050%20Micro/7050-micro-system-board-layout.jpg) · [Dell manual, p. 27](https://dl.dell.com/content/manual62628081-optiplex-7050-micro-owner-s-manual.pdf?language=en-us#page=27) |
| Optiplex  | 7050 Micro 65W     | None                 | D8-MFF-SF65                | Pegatron |        |            | 6th/7th gen   | Q270    | 2x DDR4 2400 | 1 / 1       | 7050 Micro with more CPU VRM phases for 65W CPU?               |
| Optiplex  | 7060 Micro         | None                 | IPCFL-BS/EK                | Pegatron |        |            | 8th gen       | Q370    | 2x DDR4 2666 | 1 / 1       | Identical to the 5060 Micro? · [Service board view](boardpics/Dell/7060%20Micro/7060-micro-service-board-view.jpg) · [Dell manual, p. 38](https://dl.dell.com/topicspdf/optiplex-7060-desktop_service-manual3_en-us.pdf#page=38) |
| Optiplex  | 7060 Micro 65W     | None                 | IPCFL-BS 65W               | Pegatron |        |            | 8th gen       | Q370    | 2x DDR4 2666 | 1 / 1       | 7060 Micro with more CPU VRM phases for 65W CPU?               |
| Optiplex  | 7070 Micro         | None                 | IPCFL-BS/EK                | Pegatron |        |            | 8th/9th gen   | Q370    | 2x DDR4 2666 | 1 / 1       | Same as 7060 Micro · [Service board view](boardpics/Dell/7060%20Micro/7060-micro-service-board-view.jpg) · [Dell manual mirror, p. 46](https://cadgulf.com/wp-content/uploads/2022/04/OptiPlex-7070-Micro-Desktop-datasheet.pdf#page=46) |
| Optiplex  | 7070 Micro 65W     | None                 | IPCFL-BS 65W               | Pegatron |        |            | 8th/9th gen   | Q370    | 2x DDR4 2666 | 1 / 1       | Same as 7060 Micro 65W                                         |
| Optiplex  | 7080 Micro         | None                 | IPCML-RN/ZB                | Pegatron |        |            | 10th gen      | Q470    | 2x DDR4 2933 | 2 / 2       | Similar to 5080 Micro, with 2 M-key slots. · [Photos](boardpics/Dell/7080%20Micro%20without%20PCIe) · [eBay listing](https://www.ebay.com/itm/358767802168) · [Service](docs/Dell/OptiPlex%207080%20Micro%20Service%20Manual.pdf) · [Layout](boardpics/Dell/7080%20Micro%20without%20PCIe/7080-micro-system-board-layout.jpg) · [Dell p. 13](https://dl.dell.com/content/manual34046383-optiplex-7080-micro-setup-and-specifications-guide.pdf?language=en-us#page=13) |
| Optiplex  | 7080 Micro 65W     | PCIe x8 unpopulated  | IPCML-RN65/DGFX            | Pegatron |        |            | 10th gen      | Q470    | 2x DDR4 2933 | 2 / 2       | 6 VRM phases, 5 USB 3 ports. · [Layout](boardpics/Dell/7080%20Micro%2065W/7080-micro-65w-system-board-layout.jpg) · [Dell p. 14](https://dl.dell.com/content/manual34046383-optiplex-7080-micro-setup-and-specifications-guide.pdf?language=en-us#page=14) |
| Optiplex  | 7080 Micro GPU     | PCIe x8 single width | IPCML-RN65/DGFX            | Pegatron |        |            | 10th gen      | Q470    | 2x DDR4 2933 | 2 / 2       | 4 VRM phases, 4 USB 3 ports. · [Photos](boardpics/Dell/7080%20Micro%2035W%20PCIe) · [Risers](riserpics/Dell/7080%20MFF%203YF0X) · [Chiphell](https://www.chiphell.com/thread-2328698-1-1.html) · [Layout](boardpics/Dell/7080%20Micro%2035W%20PCIe/7080-micro-gpu-system-board-layout.jpg) · [Dell p. 15](https://dl.dell.com/content/manual34046383-optiplex-7080-micro-setup-and-specifications-guide.pdf?language=en-us#page=15) |
| Optiplex  | 7090 Micro         | None                 | IPRKL-BO/CB                | Pegatron |        |            | 10th/11th gen | Q570    | 2x DDR4 3200 | 2 / 2       | Same as 5090 Micro but 2x M-key · [Board layout](boardpics/Dell/7090%20Micro/7090-micro-system-board-layout.jpg) · [Dell manual, p. 13](https://dl.dell.com/content/manual31373289-optiplex-7090-micro-form-factor-setup-and-specifications.pdf?language=en-us#page=13) · [Dell online layouts](https://www.dell.com/support/manuals/en-us/optiplex-7090-micro/opti7090mff_setupspecs/system-board-layout?guid=guid-038b0d8b-a457-4f74-a9cd-a3107fff3f63&lang=en-us) |
| Optiplex  | 7090 Micro 65W     | PCIe x8 unpopulated  | IPRKL-BO65/DGFX            | Pegatron |        |            | 10th/11th gen | Q570    | 2x DDR4 3200 | 2 / 2       | Same as 7080 Micro 65W but Q570 · [Board layout](boardpics/Dell/7090%20Micro%2065W/7090-micro-65w-system-board-layout.jpg) · [Dell manual, p. 14](https://dl.dell.com/content/manual31373289-optiplex-7090-micro-form-factor-setup-and-specifications.pdf?language=en-us#page=14) |
| Optiplex  | 7090 Micro GPU     | PCIe x8 single width | IPRKL-BO65/DGFX            | Pegatron |        |            | 10th/11th gen | Q570    | 2x DDR4 3200 | 2 / 2       | Same as 7080 Micro GPU but Q570 · [Board layout](boardpics/Dell/7090%20Micro%20GPU/7090-micro-gpu-system-board-layout.jpg) · [Dell manual, p. 12](https://dl.dell.com/content/manual31373289-optiplex-7090-micro-form-factor-setup-and-specifications.pdf?language=en-us#page=12) |
| Optiplex  | 7000 Micro 35W     | None                 | D1? ADL 6L HF              | Wistron  | 0FK10? | ??_007-1A  | 12th gen      | Q670    | 2x DDR4 3200 | 2 / 2       | Similar but not quite a 5000 Micro? · [Board layout](boardpics/Dell/7000%20Micro%2035W/7000-micro-35w-system-board-layout.jpg) · [Dell manual, p. 54](https://dl.dell.com/content/manual21273838-optiplex-7000-micro-service-manual.pdf?language=en-us#page=54) |
| Optiplex  | 7000 Micro 65W     | PCIe x8 unpopulated  | D12 ADL 8L                 | Wistron  | 0FF08? | 202008-1A  | 12th gen      | Q670    | 2x DDR5 4800 | 2 / 2       | 3x DP · [Board layout](boardpics/Dell/7000%20Micro%2065W/7000-micro-65w-system-board-layout.jpg) · [Dell manual, p. 53](https://dl.dell.com/content/manual21273838-optiplex-7000-micro-service-manual.pdf?language=en-us#page=53) |
| Optiplex  | Micro 7010         | None                 | D13 MF? Lu?                | Wistron  | 0G803? | ??2045-??  | 12th/13th gen | Q670    | 2x DDR4 3200 | 1 / 2       | DP + HDMI, one M-key populated. Is this 5000 series rebranded? · [Board layout](boardpics/Dell/Micro%207010/micro-7010-system-board-layout.jpg) · [Dell manual mirror, p. 65](https://inquirecontent2.ingrammicro.com/User-Manual/1080560954.pdf#page=65) |
| Optiplex  | Micro Plus 7010    | PCIe x8 unpopulated  | D12 ADL 8L 3rd X01         | Wistron  | 0FF15? | 222016-SB  | 13th gen      | Q670    | 2x DDR5 4800 | 2 / 2       | 3x DP · [Board layout](boardpics/Dell/Micro%20Plus%207010/micro-plus-7010-system-board-layout.jpg) · [Dell manual mirror, p. 65](https://inquirecontent2.ingrammicro.com/User-Manual/1077071056.pdf#page=65) |
| Optiplex  | Micro 7020         | None                 | OPTI 3 D13.5 MFF LUXOR-LOW | Wistron  | 0HH03? | 222035-1A  | 12th/14th gen | Q670    | 2x DDR5 5600 | 2 / 2       | Back to 2x M-key and got DDR5 now · [Board layout](boardpics/Dell/Micro%207020/micro-7020-system-board-layout.jpg) · [Dell manual, p. 68](https://dl.dell.com/content/manual43193729-optiplex-micro-7020-owner-s-manual.pdf?language=en-us#page=68) |
| Optiplex  | Micro Plus 7020    | PCIe x8 unpopulated  | D13.5 MFF Luxor High       | Wistron  | 0HG04? | 232014-SA  | 14th gen      | Q670    | 2x DDR5 5600 | 2 / 2       | 3x DP · [Board layout](boardpics/Dell/Micro%20Plus%207020/micro-plus-7020-system-board-layout.jpg) · [Dell manual mirror, p. 70](https://inquirecontent2.ingrammicro.com/User-Manual/1081755017.pdf#page=70) |
| Dell Pro  | Micro QCM1250 14g  |                      |                            | ?        | ?      | ?          | 14th gen      | Q670    | 2x DDR5 5600 | 2 / ?       |                                                                |
| Dell Pro  | Micro QCM1250      | None                 |                            | Wistron  | ?      | 232023-1A  | Ultra 200     | Q870    | 2x DDR5 6400 | 2 / 2       | [Board layout](boardpics/Dell/Pro%20Micro/micro-qcm1250-system-board-layout.jpg) · [Dell manual, p. 105](https://dl.dell.com/content/manual27439440-dell-pro-micro-qcm1250-owner-s-manual.pdf?language=en-us#page=105) |
| Dell Pro  | Micro Plus QBM1250 | Custom unpopulated   |                            | Wistron  | 0JG04? | 232024-1A  | Ultra 200     | Q870    | 2x DDR5 6400 | 2 / 2       | [Board layout](boardpics/Dell/Pro%20Micro%20Plus/micro-plus-qbm1250-system-board-layout.jpg) · [Dell manual, p. 109](https://dl.dell.com/content/manual21252292-dell-pro-micro-plus-qbm1250-owner-s-manual.pdf?language=en-us#page=109) |
| Dell Pro  | 5 Micro P5M1260    |                      | DL0829                     |          |        | 252021-1A  | Core Ultra Series 3 |         | 2x DDR5 5600–7200 | 2 documented | DDR5-7200 on select Core Ultra 7 configs. · [Dell manuals](https://www.dell.com/support/product-details/en-us/product/dell-pro-p5m1260-micro/resources/manuals) · [Photo](boardpics/Dell/Pro%205%20Micro%20P5M1260/dell-manual-p81-top-in-chassis.jpg) · [Map](boardpics/Dell/Pro%205%20Micro%20P5M1260/dell-manual-p80-system-board-connectors.jpg) · [Service](docs/Dell/Pro%205%20Micro%20P5M1260%20Service%20Manual.pdf) |
| Dell Pro  | Essential Micro PVM1265 |                      |                            |          |        |            | Ryzen 100/200 |         | 2x DDR5 4800–5600 | 2 documented | Ryzen 3 210 supports one SSD slot. [Dell manuals](https://www.dell.com/support/product-details/en-us/product/dell-pro-pvm1265-micro/resources/manuals) · [Board layout](boardpics/Dell/Pro%20Essential%20Micro%20PVM1265/essential-micro-pvm1265-system-board-layout.jpg) · [Dell manual, p. 56](https://dl.dell.com/content/manual19505570-dell-pro-essential-micro-pvm1265-service-manual.pdf?language=en-us#page=56) |
| Dell Pro  | Micro Thin Client Q9M1260 |                      |                            |          |        |            | Intel N150/N250/N350 | SoC     | 1x DDR5      | 1 documented | M.2 2230 SSD option alongside configurations with UFS. [Dell specs](https://www.dell.com/en-us/shop/Desktop/spd/DellProMicroQ9M1260TC/q9m1260_reg_01) · [Board layout](boardpics/Dell/Pro%20Micro%20Thin%20Client%20Q9M1260/micro-thin-client-q9m1260-system-board-layout.jpg) · [Dell manual, p. 69](https://dl.dell.com/content/manual15543207-dell-pro-micro-thin-client-q9m1260-service-manual.pdf?language=en-us#page=69) |
|           |                    |                      |                            |          |        |            |               |         |              |             |                                                                |
|           |                    |                      |                            |          |        |            |               |         |              |             |                                                                |
|           |                    |                      |                            |          |        |            |               |         |              |             |                                                                |
| Optiplex  | 9020M              | None                 | ?                          | ?        | ?      | ?          | 4th gen       | Q87     | 2x DDR3L     |1 / 1 (B-key)| Similar to 3020M, with B-key and more USB 3 ports. · [Layout](boardpics/Dell/9020M/9020m-system-board-layout.jpg) · [Dell p. 35](https://dl.dell.com/topicspdf/optiplex-9020m-desktop_Owners-Manual_en-us.pdf#page=35) · [Online layout](https://www.dell.com/support/manuals/en-us/optiplex-9020m-desktop/opti9020mpub-v1/system-board-layout?guid=guid-4bed6002-b3a7-4104-b14e-6ad5b5382c6f&lang=en-us) |
|           |                    |                      |                            |          |        |            |               |         |              |             |                                                                |
| Precision | 3240 Compact       | PCIe x8 double width | IPCML-RN65/DGFX            | Pegatron |        |            | 10th gen      | W480    | 2x DDR4 3200 | 2 / 2       | Same board as 7080 Micro 65W/GPU but fully featured · [Board layout](boardpics/Dell/Precision%203240%20Compact/3240-compact-system-board-layout.jpg) · [Dell manual, p. 85](https://dl.dell.com/topicspdf/precision-3240-workstation_owners-manual_en-us.pdf#page=85) |
| Precision | 3260 Compact       | Gen 4 x8 half-height | D12 ADL 8L                 | Wistron  | 0FF07? | 202008-1A  | 12th/13th gen | W680    | 2x DDR5 5600 | 2 / 2       | 7000 65W PCB with PCIe. Riser shares SATA bay. Second M.2 tested at Gen 4. · [Photos](boardpics/Dell/Precision%203260%20Compact) · [Riser](riserpics/Dell/Precision%203260%20Compact/goofish-riser-815727245818.webp) · [Riser comparison](riserpics/Dell/Precision%203280%20CFF/chiphell-riser-comparison-with-3260-10846904.png) · [Teardown](https://www.chiphell.com/forum.php?mod=viewthread&tid=2408210) · [SSD test](https://www.chiphell.com/forum.php?mod=viewthread&tid=2439857) · [Slot specs](https://www.dell.com/support/manuals/en-us/precision-3260-workstation/precision_3260_cff_setupandspecs/Internal-slots?guid=guid-f9efe419-d950-4b74-8c98-04fcd9232e4c) · [Layout](boardpics/Dell/Precision%203260%20Compact/3260-compact-system-board-layout.jpg) · [Dell p. 62](https://dl.dell.com/content/manual27296999-precision-3260-compact-service-manual.pdf?language=en-us#page=62) |
| Precision | 3280 CFF           | PCIe x8 + x1 Custom  |                            | Wistron  | 0HF03? | 222043-1A  | 14th gen      | W680    | 2x DDR5 5600 | 2 / 2       | Open-ended x8 + x1 wiring. Low-profile dual-slot GPU. · [Photos](boardpics/Dell/Precision%203280%20CFF) · [Risers](riserpics/Dell/Precision%203280%20CFF) · [Chiphell](https://www.chiphell.com/forum.php?mod=viewthread&tid=2600768) · [Dell layout](https://www.dell.com/support/manuals/en-us/oth-3280-xe/precision_3280_cff_om/installing-the-system-board?guid=guid-6229e80e-4db1-49b1-8d05-c9baf251d8d3&lang=en-us) · [Layout](boardpics/Dell/Precision%203280%20CFF/3280-cff-system-board-layout.jpg) · [Dell p. 88](https://dl.dell.com/content/manual23490351-precision-3280-cff-owner-s-manual.pdf?language=en-us#page=88) |
| Dell Pro  | Max Micro FCM2250  | PCIe x8 + x1 Custom  |                            | Wistron  | 0JG03? | 232024-1A  | Ultra 200     | W880    | 2x DDR5 6400 | 2 / 2       | Same board as Micro Plus QBM1250 but with riser slot populated · [Board layout](boardpics/Dell/Pro%20Max%20Micro/max-micro-fcm2250-system-board-layout.jpg) · [Dell manual, p. 90](https://dl.dell.com/content/manual21401009-dell-pro-max-micro-fcm2250-owner-s-manual.pdf?language=en-us#page=90) |
|           |                    |                      |                            |          |        |            |               |         |              |             |                                                                |
| Dell Pro  | Micro QCM1255      | None                 | ?                          | Wistron  | ?      | ?          | Ryzen 8000GE  | Pro 665 | 2x DDR5 4800 | 2 / 2       | Dell made an AMD one!!! · [Board layout](boardpics/Dell/Pro%20Micro%20QCM1255/micro-qcm1255-system-board-layout.jpg) · [Dell manual, p. 102](https://dl.dell.com/content/manual39398283-dell-pro-micro-qcm1255-owner-s-manual.pdf?language=en-us#page=102) |


## Dell Wyse 5070 thin clients

| Model | CPU | Memory | Storage | Card expansion | Chassis (without stand) | Documentation |
|-------|-----|--------|---------|----------------|-------------------------|---------------|
| Wyse 5070 | Celeron J4105 or Pentium Silver J5005 | 2x DDR4 SO-DIMM | M.2 2260/2280 SATA, with eMMC on some configurations | Configurable rear I/O | 184 × 184 × 35.6 mm (1.21 L) | [User guide](docs/Dell/Wyse%205070%20Thin%20Client%20User%20Guide.pdf#page=32) · [Board photo](boardpics/Dell/Wyse%205070/parkytowers-board-in-chassis.webp) · [ParkyTowers](https://www.parkytowers.me.uk/thin/wyse/5070/board.shtml) |
| Wyse 5070 Extended | Pentium Silver J5005 | 2x DDR4 SO-DIMM | M.2 2260/2280 SATA, with eMMC on some configurations | Low-profile PCIe expansion via riser. Dell offered a Radeon E9173. | 184 × 184 × 66 mm (2.23 L) | [User guide](docs/Dell/Wyse%205070%20Extended%20Thin%20Client%20User%20Guide.pdf#page=29) · [Board photo](boardpics/Dell/Wyse%205070%20Extended/servethehome-board-in-chassis.jpg) · [ServeTheHome forum](https://forums.servethehome.com/index.php?threads/us-90-dollar-wyse-5070-thin-client-mini-server.29242/post-272878) · [Riser photo](riserpics/Dell/Wyse%205070%20Extended/servethehome-pcie-riser.jpg) |

## Known Dell prototype boards

| Model | Prototype details | Photos | Source |
|-------|-------------------|--------|--------|
| Precision 3260 Compact | Blue 13th-gen test board with more populated capacitors under the CPU socket than the photographed 12th-gen board. | [Board photos](boardpics/Dell/Prototypes/Precision%203260%20Compact) | [羽中RF on SMZDM](https://post.smzdm.com/p/agqgveo6/) |
| Dell Pro Micro Plus QBM1250 | Blue test board with a soldered power switch and an unpopulated PCIe connector footprint. | [Board photos](boardpics/Dell/Prototypes/Pro%20Micro%20Plus%20QBM1250) | [羽中RF on SMZDM](https://post.smzdm.com/p/amv9e9v4/) |
| Dell Pro Max Micro FCM2250 | Preproduction board with a chipset marked Q3NM. | [Chipset close-up](boardpics/Dell/Prototypes/Pro%20Max%20Micro%20FCM2250/q3nm-chipset.jpg) | [羽中RF on SMZDM](https://post.smzdm.com/p/amv9e9v4/) |
| Dell Pro Micro QCM1255 | AMD test board with a populated 20-pin debug header and a four-pin connector. | [Board photos](boardpics/Dell/Prototypes/Pro%20Micro%20QCM1255) | [羽中RF on SMZDM](https://post.smzdm.com/p/amv9e9v4/) |

## Spec pdfs:

<details>

<summary> Click here to view links </summary>

https://i.dell.com/sites/doccontent/shared-content/data-sheets/en/Documents/OptiPlex-3050-Towers-Technical-Specifications.pdf  
https://data.technimax.cz/attach/artilky/dell-optiplex-3070-specs-sheet.pdf  

https://i.dell.com/sites/csdocuments/Shared-Content_data-Sheets_Documents/en/OptiPlex-5050-Towers-Technical-Specifications.pdf  
https://dl.dell.com/topicspdf/optiplex-5060-desktop_specifications3_en-us.pdf  
https://www.bhphotovideo.com/lit_files/584704.pdf  
https://i.dell.com/sites/csdocuments/Merchandizing_Docs/en/optiplex-5080-spec-sheet.pdf  
https://dl.dell.com/topicspdf/optiplex-5090-desktop_owners-manual3_en-us.pdf  
https://doi-product-assets.s3.amazonaws.com/pub/User-Manual/1073775889.pdf  

https://www.delltechnologies.com/asset/en-us/products/desktops-and-all-in-ones/technical-support/optiplex-micro-spec-sheet.pdf  
https://i.dell.com/sites/csdocuments/Shared-Content_data-Sheets_Documents/en/OptiPlex-7050-Towers-Technical-Specifications.pdf  
https://c-data.co.il/Content/Images/uploaded/OptiPlex%207050%20Towers%20Technical%20Specifications.pdf  
https://dl.dell.com/topicspdf/optiplex-7060-desktop_specifications3_en-us.pdf  
https://www.dignited.com/wp-content/uploads/2022/05/opti7070-micro-setup-specs-en-us.pdf  
https://hardware-corner.net/wp-content/uploads/2021/02/dell-optiplex-7080-datasheet.pdf  
https://dl.dell.com/content/manual16805704-optiplex-7080-micro-setup-and-specifications-guide.pdf  
https://dl.dell.com/content/manual46045081-optiplex-7080-micro-service-manual.pdf  
https://www.informatika.com/wp-content/uploads/2021/09/optiplex-7090-towers-spec-sheet.pdf  
https://dl.dell.com/content/manual18875407-optiplex-7090-micro-form-factor-service-manual.pdf  
https://doi-product-assets.s3.amazonaws.com/pub/User-Manual/1077151049.pdf  
https://dl.dell.com/content/manual21273838-optiplex-7000-micro-service-manual.pdf  
https://www.delltechnologies.com/asset/en-us/products/desktops-and-all-in-ones/technical-support/optiplex-micro-7010-technical-guidebook.pdf  
https://dl.dell.com/content/manual17424428-optiplex-micro-7010-owner-s-manual.pdf  
https://dl.dell.com/content/manual17560719-optiplex-micro-plus-7010-owner-s-manual.pdf  
https://dl.dell.com/content/manual43193729-optiplex-micro-7020-owner-s-manual.pdf  
https://dl.dell.com/content/manual32906471-optiplex-micro-plus-7020-owner-s-manual.pdf  
https://dl.dell.com/content/manual27439440-dell-pro-micro-qcm1250-owner-s-manual.pdf  
https://dl.dell.com/content/manual21252292-dell-pro-micro-plus-qbm1250-owner-s-manual.pdf  


https://dl.dell.com/topicspdf/optiplex-9020m-desktop_owners-manual_en-us.pdf  

https://dl.dell.com/content/manual24399514-precision-3240-compact-setup-and-specifications.pdf  
https://dl.dell.com/topicspdf/precision-3240-workstation_owners-manual_en-us.pdf  
https://dl.dell.com/content/manual34204451-precision-3260-compact-setup-and-specifications.pdf  
https://dl.dell.com/content/manual27296999-precision-3260-compact-service-manual.pdf  
https://dl.dell.com/content/manual23490351-precision-3280-cff-owner-s-manual.pdf    
https://dl.dell.com/content/manual21401009-dell-pro-max-micro-fcm2250-owner-s-manual.pdf  

https://dl.dell.com/content/manual39398283-dell-pro-micro-qcm1255-owner-s-manual.pdf  

</details>

# HP EliteDesk and ProDesk Mini

todo

| Series    | Model           | Expansion slots      | Board name                 | Design   | Model  | Board code        | ID   | CPU type      | Chipset | Memory type  | M-key slots | Comment                                                  |
|-----------|-----------------|----------------------|----------------------------|----------|--------|-------------------|------|---------------|---------|--------------|-------------|----------------------------------------------------------|
| ProDesk   | 400 G1 Mini     | None                 | BILBO                      | Foxconn? |        |                   |      | 4th gen       | H81     | 2x DDR3L     | 1 / 1       |                                                          |
| ProDesk   | 400 G2 Mini     | None                 | DINO                       | Foxconn? |        |                   |      | 6th gen       | H110    | 2x DDR4 2133 | 1 / 1       |                                                          |
| ProDesk   | 400 G3 Mini     | Flex IO v1           | Virgo MB Rev A             | Wistron  | 07N02? | 16514-1           |      | 6th/7th gen   | H270    | 2x DDR4 2400 | 1 / 1       |                                                          |
| ProDesk   | 400 G4 Mini     | Flex IO v1           | Mandolin Rev A             | Quanta   | F80    | DA0F80MB6A0 REV:A |      | 8th gen       | B360    | 2x DDR4 2666 | 1 / 1       |                                                          |
| ProDesk   | 400 G5 Mini     | Flex IO v1           | Mandolin-R Rev 0A          | Quanta   | F80B   | DAF80BMB6D0 REV:D |      | 8th/9th gen   | B360    | 2x DDR4 2666 | 1 / 1       |                                                          |
| ProDesk   | 400 G6 Mini     | Flex IO v2, 2nd      | Missandei Rev A            | Quanta   | F91    | DA0F91MB6F0 REV:F |      | 10th gen      | Q470    | 2x DDR4 2933 | 1 / 2       | Unpopulated dGPU connector and why Q470??? (again??)     |
| Pro       | Mini 400 G9     | Flex IO v?           | ?                          | Quanta   | F96    | DA0F96MB8F0 REV:F |      | 12/13/14th gen| Q670    | 2x DDR4 3200 or DDR5 4800 | 1 / 2       | Unpopulated dGPU connector and why Q670??? [HP specs](https://support.hp.com/gr-el/document/ish_6181857-6182018-16?fallbackLocale=us-en) |
|           |                 |                      |                            |          |        |                   |      |               |         |              |             |                                                          |
| ProDesk   | 600 G1 Mini     | None                 | FRODO                      | Foxconn? |        |                   |      | 4th gen       | Q85     | 2x DDR3L     | 1 / 1       | Looks identical to 400 G1 Mini with extra DP populated   |
| ProDesk   | 600 G2 Mini     | Serial/DP option     | DOLOMITE REV A             | Foxconn? |        |                   |      | 6th gen       | Q150    | 2x DDR4 2133 | 1 / 1       |                                                          |
| ProDesk   | 600 G3 Mini     | Flex IO v1           | Scorpius Rev A             | Wistron  | 06N35  | 16515-1           |      | 6th/7th gen   | Q270    | 2x DDR4 2400 | 1 / 1       |                                                          |
| ProDesk   | 600 G4 Mini     | Flex IO v1           | Harp/Lute Rev A            | Quanta   | F81    | DA0F81MB6A0 REV:A |      | 8th gen       | Q370    | 2x DDR4 2666 | 2 / 2       |                                                          |
| ProDesk   | 600 G5 Mini     | Flex IO v1           | Harp-R/Lute-R REV.0A       | Quanta   | F81B   | DAF81BMB6D0 REV:D |      | 8th/9th gen   | Q370    | 2x DDR4 2666 | 2 / 2       | Looks identical to 600 G4 Mini                           |
| ProDesk   | 600 G6 Mini     | Flex IO v2, 2nd      | Drogo Daario -AUD Rev. B   | Quanta   | F93    | DAF93MB26B0 REV:B |      | 10th gen      | Q470    | 2x DDR4 2933 | 2 / 2       | Unpopulated dGPU connector                               |
| ProDesk   | 600 G8 Mini     | ?                    | ?                          | ?        | ?      | ?                 |      | ?             | ?       | ?            | ?           | Its existence is implied but there is like no info???    |
| Elite     | Mini 600 G9     | Flex I/O             |                            |          |        |                   |      | 12th/13th gen | Q670    | 2x DDR5 4800 | 2 documented | [HP specs](https://support.hp.com/emea_middle_east-en/document/ish_5868243-5868287-16) |
|           |                 |                      |                            |          |        |                   |      |               |         |              |             |                                                          |
| EliteDesk | 800 G1 Mini     | None                 | FRODO                      | Foxconn? |        |                   |      | 4th gen       | Q87     | 2x DDR3L     | 1 / 1       | Same as 600 G1 Mini but with Q87 and more USB3           |
| EliteDesk | 800 G2 Mini     | Serial/DP option     | DOLOMITE REV A             | Foxconn? |        |                   |      | 6th gen       | Q170    | 2x DDR4 2133 | 1 / 1       | Same as 600 G2 Mini but with Q170 and more USB3          |
|           | 800 G3 Mini     |                      |                            |          |        |                   |      |               |         |              |             |                                                          |
|           | 800 G4 Mini     |                      | Banjo/Huluhu REV:A         | Quanta   | F83    | DA0F83MB6A0 REV:A |      |               |         |              |             |                                                          |
|           | 800 G5 Mini 35W |                      | Banjo-R/Huluhu-R REV:0A    | Quanta   | F83A   | DAF83AMB6D0 REV:D | 8595 |               |         |              |             |                                                          |
|           |                 |                      |                            |          |        |                   |      |               |         |              |             |                                                          |
|           | 800 G6 Mini     |                      |                            |          |        |                   |      |               |         |              |             |                                                          |
|           | 800 G8 Mini     |                      |                            |          |        |                   |      |               |         |              |             |                                                          |
| Elite     | Mini 800 G9     | Flex I/O             |                            |          |        |                   |      | 12th/13th gen | Q670    | 2x DDR5 4800 | 2 documented | [HP specs](https://support.hp.com/au-en/document/ish_5868444-5868508-16) [Board photos](boardpics/HP/Mini%20800%20G9) · [eBay listing](https://www.ebay.com/itm/227070690845) · [Board callouts, PDF p. 50](docpics/HP/Elite%20Mini%20800%20G9/hp-guide-p50-system-board-callouts.jpg) · [Service guide](docs/HP/Elite%20Mini%20800%20G9%20Maintenance%20and%20Service%20Guide.pdf) |
| EliteDesk | 8 Mini G1i      | Flex I/O v3          |                            |          |        |                   |      | Ultra 200     | Q870    | 2x DDR5 5600 | 3 documented | [HP specs](https://support.hp.com/hk-en/document/ish_12167381-12167453-16) |
| EliteDesk | 8 Mini G2i      | Two Flex I/O positions |                            |          |        |                   |      | Core Ultra Series 3 |         | 2x DDR5 up to 6400 | 3 documented | Optional discrete graphics. [HP QuickSpecs](https://h20195.www2.hp.com/v2/getpdf.aspx/c09235337.pdf) |
|           |                 |                      |                            |          |        |                   |      |               |         |              |             |                                                          |
| Z2 | Mini G9 | Flex I/O and PCIe 4.0 x8 (x16 mechanical) via riser on Performance models | | | | | | 12th–14th gen | W680 | 2x DDR5 SO-DIMM, ECC or non-ECC | 2 documented | HP GPU bracket. · [Guide](docs/HP/Z2%20Mini%20G9%20Maintenance%20and%20Service%20Guide.pdf#page=32) · [HP specs](https://jp.ext.hp.com/content/dam/jp-ext-hp-com/jp/ja/ec/lib/products/workstations/spec_z2_mini_g9.pdf#page=4) · [Photo](boardpics/HP/Z2%20Mini%20G9/storagereview-m2-and-pcie-area.jpg) · [StorageReview](https://www.storagereview.com/review/hp-z2-mini-g9-workstation-review) · [CPU/RAM](boardpics/HP/Z2%20Mini%20G9/storagereview-memory-and-cpu-area.jpg) · [Map](docpics/HP/Z2%20Mini%20G9/hp-guide-p45-system-board-callouts.jpg) · [Guide p. 45](docs/HP/Z2%20Mini%20G9%20Maintenance%20and%20Service%20Guide.pdf#page=45) · [Riser](riserpics/HP/Z2%20Mini%20G9/goofish-M88041-001-1104768273398.webp) · [Goofish](https://www.goofish.com/item?id=1104768273398) |
| Z2        | Mini G1i        | Flex IO v?           |                            |          |        |                   |      | Ultra 200     | W880    | 2x DDR5 6400 | 2 / 2 ?     |                                                          |
| Z2        | Mini G1a        |                      |                            |          |        |                   |      |               |         |              |             |                                                          |
| ZGX       | Nano G1n        |                      |                            |          |        |                   |      | NVIDIA GB10   | SoC     | 128 GB unified LPDDR5X |             | M.2 2242 NVMe storage. [HP QuickSpecs](https://h20195.www2.hp.com/v2/getpdf.aspx/c09212373.pdf) |
|           |                 |                      |                            |          |        |                   |      |               |         |              |             |                                                          |
|           | 405 G4 Mini     |                      |                            |          |        |                   |      |               |         |              |             |                                                          |
|           | 405 G6 Mini     |                      |                            |          |        |                   |      |               |         |              |             |                                                          |
| ProDesk   | 405 G8 Mini     |                      |                            |          |        |                   |      |               |         |              |             |                                                          |
|           |                 |                      |                            |          |        |                   |      |               |         |              |             |                                                          |
|           | 705 G2 Mini     |                      |                            |          |        |                   |      |               |         |              |             |                                                          |
|           | 705 G3 Mini     |                      |                            |          |        |                   |      |               |         |              |             |                                                          |
|           | 705 G4 Mini     |                      |                            |          |        |                   |      |               |         |              |             |                                                          |
|           | 705 G5 Mini     |                      |                            |          |        |                   |      |               |         |              |             |                                                          |
|           |                 |                      |                            |          |        |                   |      |               |         |              |             |                                                          |
|           | 805 G6 Mini     |                      |                            |          |        |                   |      |               |         |              |             |                                                          |
|           | 805 G8 Mini     |                      |                            |          |        |                   |      |               |         |              |             |                                                          |
| EliteDesk | 8 Mini G1a      |                      |                            |          |        |                   |      |               |         |              |             |                                                          |
| EliteDesk | 8 Mini G2a      | Two Flex I/O positions |                            |          |        |                   |      | Ryzen AI 400 / PRO 400 |         | 2x DDR5 5600       | 3 documented | [HP QuickSpecs](https://h20195.www2.hp.com/v2/getpdf.aspx/c09253408.pdf) · [Board callouts, PDF p. 51](docpics/HP/EliteDesk%208%20Mini%20G2a/hp-guide-p51-system-board-callouts.jpg) · [Service guide](docs/HP/EliteDesk%208%20Mini%20G2a%20Maintenance%20and%20Service%20Guide.pdf) |
|           |                 |                      |                            |          |        |                   |      |               |         |              |             |                                                          |
| EliteDesk | 800 G1 USDT     | MXM                  |                            |          |        |                   |      |               |         | 2x DDR3L     | 1x mSATA    |                                                          |
| ?         | 260 G1          | None                 | ?                          | ?        | ?      | ?                 |      | 4th gen U     | SoC     | 2x DDR3L     | 1 / 1       |                                                          |

-- note: don't forget random 700 models

## HP t-series thin clients

| Model | CPU | Memory | Storage | Card expansion | Chassis (without stand) | Documentation |
|-------|-----|--------|---------|----------------|-------------------------|---------------|
| t620 Plus | AMD GX-420CA | 2x DDR3L SO-DIMM | M.2 flash. Early configurations also documented mSATA. | Low-profile PCIe x4 (x16 mechanical) via riser | 240 × 219.7 × 65 mm (3.43 L) | [Guide](docs/HP/t620%20Series%20Hardware%20Reference%20Guide.pdf#page=29) · [QuickSpecs](https://www.hp.com/hpinfo/newsroom/press_kits/2013/HPDiscoverBarcelona/HP_t620_quick_specs.pdf#page=3) · [Shared board](boardpics/HP/t620%20Plus/parkytowers-system-board.webp) · [Board source](https://www.parkytowers.me.uk/thin/hp/t620/board.shtml) · [Riser](riserpics/HP/t620%20Plus/parkytowers-pcie-riser.webp) · [Teardown](https://www.parkytowers.me.uk/thin/hp/t620/plus.shtml) · [Riser installed](riserpics/HP/t620%20Plus/parkytowers-pcie-riser-installed.webp) |
| t730 | AMD RX-427BB | 2x DDR3L SO-DIMM | One M.2 flash storage socket | Low-profile PCIe x8 (x16 mechanical) via riser | 240 × 221 × 67 mm (3.55 L) | [QuickSpecs](docs/HP/t730%20Thin%20Client%20QuickSpecs.pdf#page=2) · [Guide](docs/HP/t730%20Hardware%20Reference%20Guide.pdf) · [Photo](boardpics/HP/t730/parkytowers-board-in-chassis.webp) · [Board source](https://www.parkytowers.me.uk/thin/hp/t730/board.shtml) · [Riser](riserpics/HP/t730/parkytowers-pcie-slot.webp) · [Teardown](https://www.parkytowers.me.uk/thin/hp/t730/) |
| t740 | AMD Ryzen Embedded V1756B | 2x DDR4 SO-DIMM | Two M.2 storage sockets. One supports NVMe/eMMC and one supports SATA. | Low-profile PCIe x8 (x16 mechanical) via riser | 210 × 210 × 50 mm (2.21 L) | [QuickSpecs](docs/HP/t740%20Thin%20Client%20QuickSpecs.pdf#page=2) · [Guide](docs/HP/t740%20Hardware%20Reference%20Guide.pdf) · [Photo](boardpics/HP/t740/parkytowers-board-in-chassis.webp) · [ParkyTowers](https://www.parkytowers.me.uk/thin/hp/t740/board.shtml) · [Riser location](docpics/HP/t740/hp-guide-p22-riser-location.jpg) · [Guide p. 22](docs/HP/t740%20Hardware%20Reference%20Guide.pdf#page=22) |
| Elite t755 | AMD Ryzen Embedded V2546 | 2x DDR4 SO-DIMM | Two M.2 storage sockets for NVMe or eMMC | Low-profile PCIe x8 (x16 mechanical) | 210 × 210 × 50 mm (2.21 L) | [QuickSpecs](docs/HP/Elite%20t755%20Thin%20Client%20QuickSpecs.pdf#page=2) · [HP specs](https://support.hp.com/ca-en/document/ish_9808192-9808241-16) · [Photo](boardpics/HP/Elite%20t755/storagereview-board-in-chassis.jpg) · [StorageReview](https://www.storagereview.com/review/hp-elite-t755-review-powerful-thin-client-for-demanding-users) · [GPU fitted](boardpics/HP/Elite%20t755/storagereview-pcie-graphics-installed.jpg) |

## Known HP prototype boards

| Model | Prototype details | Photos | Source |
|-------|-------------------|--------|--------|
| Elite Mini 800 G9 | Yellow-edged board in a 35 W test unit with HP's discrete GPU connector. The photos show the RTX 3050 Ti configuration and its shared copper cooler. | [Board photos](boardpics/HP/Prototypes/Elite%20Mini%20800%20G9) | [羽中RF on SMZDM](https://post.smzdm.com/p/a0qzl6e9/) |

## Spec links

<details>

<summary> Click here to view links </summary>

Why'd HP take down all the older spec pages SMH

400 G1: https://web.archive.org/web/20210917143329/https://support.hp.com/us-en/document/c04564879  
400 G2: https://web.archive.org/web/20210920075058/https://support.hp.com/ie-en/document/c04843458  
400 G3: https://web.archive.org/web/20210924223229/https://support.hp.com/us-en/document/c05364056  
https://www.bargainhardware.co.uk/media/quick-specs/desktops/HP-ProDesk-400-G3-Mini-Quick-Specs.pdf  
400 G4: https://web.archive.org/web/20220111065823/https://support.hp.com/us-en/document/c06047054  
400 G5: https://web.archive.org/web/20210613003747/https://support.hp.com/us-en/document/c06403257  
https://www8.hp.com/h20195/v2/GetPDF.aspx/4AA7-5394EEAP.pdf  
400 G6: https://www8.hp.com/h20195/v2/GetPDF.aspx/c06640086.pdf  
400 G9: https://h20195.www2.hp.com/v2/GetPDF.aspx/c08161382.pdf  

600 G1: https://www.hp.com/hpinfo/newsroom/press_kits/2013/HPDiscoverBarcelona/ProDesk_600_G1_Desktop_Mini_QuickSpecs.pdf  
600 G2: https://web.archive.org/web/20211119121706/https://support.hp.com/us-en/document/c04819833  
600 G3: https://content.etilize.com/Manufacturer-Brochure/1061323301.pdf  
600 G4: https://web.archive.org/web/20230326103332/https://support.hp.com/us-en/document/c06057132  
600 G5: https://web.archive.org/web/20240603170755/https://support.hp.com/ca-en/document/c06403574  
https://www8.hp.com/h20195/v2/GetPDF.aspx/4AA7-5393EEAP.pdf  
600 G6: https://www8.hp.com/h20195/v2/GetPDF.aspx/c06640111.pdf  
600 G9: https://h20195.www2.hp.com/v2/GetPDF.aspx/c08050134.pdf  

800 G1: https://www.hp.com/hpinfo/newsroom/press_kits/2013/HPDiscoverBarcelona/EliteDesk800G1_Desktop_Mini_Datasheet.pdf  
800 G2: https://h30434.www3.hp.com/psg/attachments/psg/HardwareDPC/221621/1/HP%20EliteDesk%20800%20G2%20QuickSpecs%20v31.pdf  

8 G1i: https://kaas.hpcloud.hp.com/pdf-public/pdf_12049039_en-US-1.pdf

Z2 G1i: https://kaas.hpcloud.hp.com/pdf-public/pdf_12080525_en-US-1.pdf

kaas :sob:

HP part search with images: https://partsurfer.hp.com

</details>

## Flex IO module overview

todo


# Acer Veriton N

todo

| Model           | Expansion slots                               | Board name                 | Design   | Model  | Board code | CPU type      | Chipset | Memory type  | M-key slots | Comment                                         |
|-----------------|-----------------------------------------------|----------------------------|----------|--------|------------|---------------|---------|--------------|-------------|-------------------------------------------------|
| N4630G          | PCIe x1, ?                                    |                            |          |        |            | 4th gen       | H81     | 2x DDR3L     | 0 / 0       | [Board photos](boardpics/Acer/N4630G) · [eBay listing](https://www.ebay.com/itm/233748428725) |
| N4640G          | PCIe x16, ?                                   |                            |          |        |            | 6th/7th gen   | H110    | 2x DDR4 2400 | 1 / 1       | [Board photos](boardpics/Acer/N4640G) · [eBay listing](https://www.ebay.com.au/itm/264565835718) |
| N4660G          | PCIe x16, SATA box, Display/USB/Serial option | PIQ37L-Copperbox           | Wistron  | 0BB09? | 17557-1N   | 8th/9th gen   | B360    | 2x DDR4 2666 | 2 / 2       |                                                 |
| Also N4660G     | PCIe x16, SATA box, Display/USB/Serial option | PIQ37L-vCopperbox          | Wistron  | 0BB08? | 17557-1    | 8th/9th gen   | B360    | 2x DDR4 2666 | 2 / 2       |                                                 |
| N4670G          |                                               |                            |          |        |            |               |         |              |             | Seems identical to N4670GT                      |
| N4670GT         | PCIe x16, SATA box, Display/USB/Serial option | PIQ47L-Copperbox2          | Wistron  | 0E103? | 19447-1    | 10th gen      | H470?   | 2x DDR4 ?    | 2 / 2       | Very similar to N4660G but 10th gen             |
| N4680GT         | PCIe x16, SATA box, Display/USB/Serial option | PIQ57L-VRABOOT             | Wistron  | 0ET08? | 202017-1A  | 10th/11th gen | B560    | 2x DDR4 3200 | 1 / ?       | [Board photo, p. 34](boardpics/Acer/N4680GT/acer-manual-p34-top-in-chassis.jpg) · [Service manual](docs/Acer/Service%20Manual_Acer_1.0_A_A_N4680GT.pdf) |
| N4690GT         |                                               |                            |          |        |            | 12th gen      |         | DDR4         |             | [Acer SKU specs](https://www.acer.com/pl-pl/desktops-and-all-in-ones/veriton-business-desktops/veriton-6000-4000-mini/pdp/DT.VW7EP.003) |
| VN4690G         |                                               |                            |          |        |            | 12th gen      |         | DDR4         |             | [Acer SKU specs](https://www.acer.com/jp-ja/desktops-and-all-in-ones/veriton-business-desktops/veriton-6000-4000-mini/pdp/DT.VW6SJ.001) |
| N4710G          |                                               |                            |          |        |            |               |         |              |             |                                                 |
| N4710GT         |                                               |                            |          |        |            |               |         |              |             |                                                 |
| VN4710GT        |                                               |                            |          |        |            | 13th gen      | B660    | 2x DDR4      |             | [Acer board configuration](https://www.acer.com/ua-uk/desktops-and-all-in-ones/veriton-business-desktops/veriton-6000-4000-mini/pdp/DT.VXVME.00M), [two DIMM slots](https://www.acer.com/cz-cs/desktops-and-all-in-ones/veriton-business-desktops/veriton-4000-compact-tower/pdp/DT.VXVEC.00A) |
| VN4720GT        |                                               |                            |          |        |            |               |         |              |             | [Shared service guide](docs/Acer/Lifecycle%20Ext.%20Guide_Acer_1.0_A_A_VN4720GT_VN6720GT.pdf) |
|                 |                                               |                            |          |        |            |               |         |              |             |                                                 |
| N6660G          | PCIe x16, SATA box, Display/USB/Serial option | PIQ37L-Copperbox           | Wistron  | 0BB09? | 17557-1N   | 8th/9th gen   | Q370    | 2x DDR4 2666 | 2 / 2       | Same as N4660G but with Q370 and more USB3      |
| N6670G          |                                               |                            |          |        |            |               | Q470    | 2x DDR4 2933 |             |                                                 |
| N6680G          | PCIe x16, SATA box, Display/USB/Serial option |                            |          |        |            | 11th gen      | Q570    | 2x DDR4 3200 | 2 / ?       |                                                 |
| N6710G          |                                               |                            |          |        |            |               |         |              |             |                                                 |
| (V?)N6710GT     | PCIe x16, ?                                   |                            |          |        |            | ?/13th/? gen  | Q670    | 2x DDR4?     |             |                                                 |
| VN6720GT        | PCIe x16, SATA box, Display/USB/Serial option | PIQ67L-vAbraR MB           | Wistron  | 0HA03? | 232007-1   | ?/13/14th gen | B760    | 2x DDR5 4800?| 2 / ?       | [Shared service guide](docs/Acer/Lifecycle%20Ext.%20Guide_Acer_1.0_A_A_VN4720GT_VN6720GT.pdf) |
| N6730GT         |                                               |                            |          |        |            | Ultra 200     |         |              |             |                                                 |
| VVN4735G / VVN4735GT |                                               |                            |          |        |            | Core Ultra Series 2 |         | DDR5 5600 SO-DIMM |             | Veriton Vero 4000 Mini. M.2 2280 PCIe 4.0 SSD. [Acer specs](https://news.acer.com/acer-unveils-comprehensive-lineup-of-veriton-workstations-and-desktops) |
| VVN6735G / VVN6735GT |                                               |                            |          |        |            | Core Ultra Series 2 |         | DDR5 5600 SO-DIMM |             | Veriton Vero 6000 Mini with optional vPro. M.2 2280 PCIe 4.0 SSD. [Acer specs](https://news.acer.com/acer-unveils-comprehensive-lineup-of-veriton-workstations-and-desktops) |
| VRA110          |                                               |                            |          |        |            | Ryzen AI Max+ 395 | SoC     | Up to 128 GB LPDDR5X-8533 |             | Veriton RA110 AI Mini Workstation. M.2 2280 SSD. [Acer specs](https://news.acer.com/acer-unveils-comprehensive-lineup-of-veriton-workstations-and-desktops) |
| VRI110          | OCuLink PCIe 4.0 x4                           |                            |          |        |            | Core Ultra X7 358H | SoC     | Up to 96 GB LPDDR5X | 1 documented | Veriton RI110 AI Mini Workstation. M.2 2280 PCIe 4.0 SSD. [Acer specs](https://news.acer.com/acer-introduces-veriton-ri110-ai-mini-workstation-for-powering-hybrid-agentic-ai-workloads) |
| GN100           |                                               |                            |          |        |            | NVIDIA GB10   | SoC     | 128 GB unified LPDDR5X |             | Veriton GN100 AI Mini Workstation. [Acer specs](https://news.acer.com/acer-unveils-the-veriton-gn100-ai-mini-workstation-built-on-the-nvidia-gb10-superchip) |
|                 |                                               |                            |          |        |            |               |         |              |             |                                                 |
| Chromebox CXI5  | ?                                             | PIADLL-MOLI MB             | Wistron  | 0FV06? | 212050-1A  | 12th-gen Core / Celeron 7305 | SoC     | 2x DDR4      | 2 / ?       | one m-key is 2230 for emmc · [Board photo, p. 18](boardpics/Acer/Chromebox%20CXI5/acer-guide-p18-top-in-chassis.jpg) · [Service guide](docs/Acer/Lifecycle%20Ext.%20Guide_Acer_1.0_A_A_Chromebox_CXI5.pdf) · [Acer specifications](https://www.acer.com/nextatacer/mediacenter/20230103/2023_CES_H2H-Spec-Sheet.pdf#page=17) |
|                 |                                               |                            |          |        |            |               |         |              |             |                                                 |
# Schematics

Currently available schematics/boardviews I know about:

| Name                                | ODM      | Type                            | Applicable to                                          | Note                                                                                 |
|-------------------------------------|----------|---------------------------------|--------------------------------------------------------|--------------------------------------------------------------------------------------|
| JC110 / IQ170IH1                    | LiteON   | Schematic PDF                   | ThinkCentre M700/M900/M900x Tiny                       |                                                                                      |
| JC113 / IQ270IH1                    | LiteON   | Schematic PDF                   | ThinkCentre M710q/M910q/M910x + ThinkStation P320 Tiny |                                                                                      |
| EQ370 / IQ3X0IL / NM-B551           | LCFC     | Schematic .pdf & boardview .pdf | ThinkCentre M720q/M920q/M920x + ThinkStation P330 Tiny |                                                                                      |
| GH470 / NM-C621                     | LCFC     | Schematic .pdf                  | ThinkCentre M70q/M80q Gen 1                            | Also works for M90q gen 1 & P340 Tiny, except for DC-in & VRM area                   |
| HB560 / NM-D331                     | LCFC     | Schematic .pdf                  | ThinkCentre M70q Gen 2                                 |                                                                                      |
| NM-C901                             | LCFC     | Boardview .tvw                  | ThinkCentre M90q Gen 1 + ThinkStation P340 Tiny        | Also works for M70q & M80q Gen 1, except for DC-in & VRM area                        |
| HQ670 / NM-D581                     | LCFC     | Boardview .tvw                  | ThinkCentre M90q Gen 3 + ThinkStation P360 Tiny        |                                                                                      |
|                                     |          |                                 |                                                        |                                                                                      |
| KC790 / AM4IH                       | LiteON   | Schematic .pdf & boardview .pdf | ThinkCentre M715q/M715q 2nd Gen                        | the pdf boardview is pretty much useless                                             |
| M75Q-1 / KC792 / AM4KIH             | LiteON   | Schematic .pdf                  | ThinkCentre M75q Gen 1                                 |                                                                                      |
| M75Q-2 / AM4IV                      | USI      | Schematic .pdf                  | ThinkCentre M75q Gen 2                                 |                                                                                      |
|                                     |          |                                 |                                                        |                                                                                      |
| NM-C401                             | LCFC     | Schematic .pdf                  | ThinkCentre M90n-1 Nano                                |                                                                                      |
| Tiny M630e                          | AVC      | Schematic .pdf                  | ThinkCentre M630e + ThinkEdge SE50 + EPC300            |                                                                                      |
| VC790 / FT4IH                       | LiteON   | Schematic .pdf                  | ThinkCentre M625q                                      |                                                                                      |
|                                     |          |                                 |                                                        |                                                                                      |
| Cougar-MFF-35W-ML D9.5_MFF IPCFL-CG | Pegatron | Schematic .pdf                  | Optiplex 3070 Micro                                    |                                                                                      |
| D8-MFF-AF                           | Pegatron | Schematic .pdf & boardview .cad | Optiplex 5050 Micro                                    | also (incorrectly?) labeled Blackfish-MT 16510-1 VJ40T, but that's the tower version |
|                                     |          |                                 |                                                        |                                                                                      |
| PIQ37L-vCopperbox 17557-1           | Wistron  | Schematic .pdf                  | Acer Veriton N4660G & N6660G                           |                                                                                      |
|                                     |          |                                 |                                                        |                                                                                      |



If you're looking for one of these, feel free to email me at the address listed on my profile, I'll gladly send them to you.

# Useful links:

Info about ES Intel CPUs: https://e5450.com/socket-1151/all-es-versions/  
Lots of Intel cpu info: https://forums.overclockers.ru/viewforum.php?f=2&sid=093ead931ff01f3690441c8a38c881b4  
Latest Lenovo products: https://psref.lenovo.com/new/  
Lenovo support with part images: https://pcsupport.lenovo.com  
HP part search with images: https://partsurfer.hp.com  
Another HP part search: https://parts.hp.com  
Thinkcentre bios modding guide: https://web.archive.org/web/20241109114346/https://blog.nero.gay/lenovo/thinkcentre/index.html  


# In case you wanna help out

I'm always looking for more schematics/boardviews and information about any unique parts, configs, mods and models (non-Lenovo too). If you have or know about anything you think might be of interest here, I'd love to hear about it in an issue on this repo or in my email listed on my profile. Thanks!

# More todo:
download Lenovo PSREF, Dell owners/service manual, HP Quickspec, Acer Lifecycle Extension Guide PDFs into repo

restructure this whole thing lol, it's a mess:
- add useful info section per generation (regulator power capacity, pcie lane shenanigans)
- move highly specific things to separate files
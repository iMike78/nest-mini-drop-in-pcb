# Alternatív változat: PCB-antenna (S3 + C6) + fix kimenetű TPS + C6FH4 (2026-11-13)

Forrás: a 2026-11-13 07:01-es PCB-mentés és a hozzá tartozó kapcsolási rajz. Az eredeti projektmappa nem változott, ez egy önálló másolat. Ha nem kell, ez a mappa egyszerűen törölhető.

## Változások
| Hol | Mi |
|---|---|
| AE1 (S3 antenna) | Johanson 2450AT18A100E chipantenna helyett TI SWRA117D PCB inverted-F antenna (`RF_Antenna:Texas_SWRA117D_2.4GHz_Right`, KiCad alapkönyvtár). Nincs BOM/CPL tétel. |
| Antenna keepout | Új, egyenes GND-élű kivágás az antenna alatt (4 rézrétegen kitöltés, via és track tiltva). 15 GND via törölve a kivágásban/szélén, 1 új GND via (118.91, 67.57) a C23/C30 melletti GND-sziget bekötésére. |
| RF tápvonal | L4 → antenna betáplálás új nyomvonala (0,35 mm, F.Cu). |
| U2 | TPS62130A → TPS62133RGTR (fix 5,0 V) |
| U3 | TPS62130A → TPS62132RGTR (fix 3,3 V) |
| R9, R12 | 0 Ω (UNI-ROYAL 0603WAJ0000T5E, C21189): FB → GND, a TI ajánlása szerint fix változatnál |
| R8, R11, C10, C11 | DNP (az osztó felső tagja és a Cff nem kell) |
| U8 | ESP32-C6FH8 → ESP32-C6FH4 (4 MB flash). C6 firmware: `CONFIG_ESPTOOLPY_FLASHSIZE` 8MB → 4MB |

## 2026-11-13 08:0x frissítés
- S3 oldal: Imre átrajzolta a keepoutot, kiegyenesítette a betáplálást, L4/L5/C24 az antenna mellé került.
- C6 oldal (AE2): ugyanaz tükrözve: TI SWRA117D (`_Left`), keepout = az S3 keepout tükörképe, L10/L9/C55 és a nyomvonalak tükrözve, U8-ANT egyenesen C55 → U8. 5 ütköző GND via törölve. C46 0,12 mm-rel balra tolva (RF távolság miatt) → courtyard-átfedés L8/C55/C48-cal, kézzel rendezendő.
- GND stitching a keepout-élek mentén még hiányzik (mindkét oldalon).
- BOM/CPL Full: 209 alkatrész (AE1, AE2 nincs benne).

## Ellenőrzés (kicad-cli 10.0.7)
- DRC (08:0x): 3 courtyard-átfedés (C46, lásd fent), 0 bekötetlen, egyéb hiba nincs. Korábbi állapot: 0 aktív hiba, 0 bekötetlen. Maradt: a két régi, kizárt elem (touch 0,25 mm, J1/J3 courtyard) és 1 figyelmeztetés: AE1/AE2 pad 2 (GND rövidzár-láb) nem szerepel a kapcsolási rajzon, mert a szimbólum 1 lábú. Ez várt.
- ERC: 0 hiba.

## Nyitott
- TPS62133RGTR, TPS62132RGTR, ESP32-C6FH4 LCSC-szám nincs kitöltve (nem tudtam ellenőrizni).
- Az RF illesztés (L4, C24, L5) a chipantennára volt méretezve. A PCB-antennához hálózatanalizátorral újra kell hangolni. Javaslat (nem mért): első próbára L4 = 0 Ω és a sönt elemek DNP.
- Nem ellenőriztem, milyen NYÁK-vastagságra/stackupra méretezte a TI az SWRA117D-t; ha eltér a miénktől, a rezonancia is eltolódhat.

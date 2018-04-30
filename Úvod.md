***
# **Wiki je ve výstavbě**
![](https://upload.wikimedia.org/wikipedia/commons/7/74/Praha%2C_B%C5%99evnov%2C_Vypich%2C_obchodn%C3%AD_centrum_II.JPG)
***
Wiki stránka pro výukovou desku **Arduino Learning Kit Starter** vytvořenou v rámci komunity [RobotikaBrno](https://goo.gl/4PjeYu) pro kroužky/kurzy/workshopy pořádané [pobočkou Robotárna, Dům dětí a mládeže Brno, Helceletova](https://goo.gl/hgcqVy).

Arduino Learning Kit Starter byl navržen v opensource programu [KiCAD](http://kicad-pcb.org/), aby bylo možné jej volně distribuovat a upravovat.

Návrh je momentálně k dispozici pod licencí [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/).

Kit obsahuje 4 standardní LEDky, jednu RGB LED, tři tlačítka, dva potenciometry, reproduktor, fotorezistor a konektor na teploměr DHT11.
Deska byla navržena tak, aby ji bylo možné připojit do Arduino Uno, tak Arduino Nano (lze ji použít i jako přechodku pro Arduino Nano a shieldy určené pro Arduino Uno). 

Ve jednotlivých verzích byly určité chyby, které se průběžně opravují. Chyby jsou popsány v rámci [Issues](https://github.com/RoboticsBrno/ArduinoLearningKitStarter/issues).  

Nejaktuálnější výrobní podklady jsou k verzi 3.1 v [Releases](https://github.com/RoboticsBrno/ArduinoLearningKitStarter/releases/tag/v3.1).

Pokud budete mít jakékoliv otázky nebo připomínky napište nám na email [robotikabrno@robotikabrno.cz](mailto:robotikabrno@robotikabrno.cz).

## Jak začít

* nainstaluj si vývojové prostředí [Arduino IDE](arduino.cc)
* [občas je potřeba nainstalovat ovladač pro některé klony Arduina (čínské verze) s USB převodníkem CH340](http://robotikabrno.cz/docs/arduino/ch341ser.exe), [u ESP32 ovladač pro CP2102](https://www.silabs.com/documents/public/software/CP210x_Universal_Windows_Driver.zip)
* projdi si následující [tutoriál](https://github.com/RoboticsBrno/ArduinoLearningKitStarter/wiki/Home/#tutorial) 

## Tutorial
[Rychlý tutoriál na ArduinoLearningKitStarter.](https://www.youtube.com/watch?v=70eCpsUrcOA&feature=youtu.be)

Poznámka: V tutoriálu se používá knihovna [LearningKit.h](https://github.com/RoboticsBrno/ArduinoLearningKitStarter/releases/download/0.1/LearningKit.h). Tuto knihovnu je potřeba nahrát do složky s Arduino projektem nebo si stáhnout [demo projekt](https://github.com/RoboticsBrno/ArduinoLearningKitStarter/releases/download/0.1/ArduinoLearningKitStarter-demo-project.rar), v kterém je vše nachystáno.

## Pinout


| Prvek  | Značka  | Arduino | ESP32 |
| ------------- | ------------- | ------------- | ------------- |
| Červená LED  | L_R  | 12 | 22 |
| Zelená LED  | L_G  | 7 | 17 |
| Žlutá LED  | L_Y  | 13 | 23 |
| Modrá LED  | L_B  | 8 | 5 |
| RGB - Červená | L_RGB_R | 5 | 4 |
| RGB - Modrá | L_RGB_B | 11 | 21 |
| RGB - Zelená | L_RGB_G | 6 | 16 |
| Tlačítko 1 | SW1 | 2 | 15 |
| Tlačítko 2 | SW2 | 3 | 2 |
| Tlačítko 3 | SW3 | 4 | 0 |
| Potenciometr 1 | POT1 | A0 | 32 |
| Potenciometr 2 | POT2 | A1 | 33 |
| Piezo pin 1 | PIEZO1 | 9 | 19 |
| Piezo pin 2 | PIEZO2 | 10 | 18 |
| Snímač světla (fotorezistor) | PHOTO | A2 | 25 |
| Teploměr DHT | DHT_PIN | A3 | 26 |
| Servo 1 | S1 | 5 | 4 |
| Servo 2 | S2 | 6 | 16 |
| Servo 3 | S3 | 9 | 18 |
| Servo 4 | S4 | 10 | 19 |
| Servo 5 | S5 | 11 | 21 |

### [Testovací firmware](https://github.com/yaqwsx/ArduinoLearningKitStarter/blob/test_fw/test_fw/test_fw.ino)

### [Schema](https://github.com/yaqwsx/ArduinoLearningKitStarter/releases/download/0.1/robotarna_arduino.pdf)
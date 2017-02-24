Wiki stránka pro výukovou desku **Ardunino Learning Kit Starter** vytvořenou v rámci komunity [RobotikaBrno](https://goo.gl/4PjeYu) pro kroužky/kurzy/workshopy pořádané [pobočkou Robotárna, Dům dětí a mládeže Brno, Helceletova](https://goo.gl/hgcqVy).

Arduino Learning Kit Starter byl navržen v opensource programu [KiCAD](http://kicad-pcb.org/), aby bylo možné jej volně distribuovat a upravovat.

Návrh je momentálně k dispozici pod licencí [CC BY-NC-SA v4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/).

Kit obsahuje 4 standardní LEDky, jednu RGB LED, tři tlačítka, dva potenciometry, reproduktor, fotorezistor a konektor na teploměr DHT11.
Deska byla navržena tak, aby ji bylo možné připojit do Arduino Uno, tak Arduino Nano (lze ji použít i jako přechodku pro Arduino Nano a shieldy určené pro Arduino Uno). 

Konkrétní seznam použitých součástek zveřejníme časem.

Ve verzi 0.1 je několik chyb, které budou opraveny v další verzi. Jednotlivé chyby jsou sepsány v [Issues](https://github.com/RoboticsBrno/ArduinoLearningKitStarter/issues).  

Kompletní výrobní podklady k verzi 0.1 lze najít v [Releases](https://github.com/RoboticsBrno/ArduinoLearningKitStarter/releases/tag/0.1).

Pokud budete mít jakékoliv otázky nebo připomínky napište nám na email [robotikabrno@robotikabrno.cz](mailto:robotikabrno@robotikabrno.cz).

## Jak začít

* nainstaluj si vývojové prostředí [Arduino IDE](arduino.cc)
* [občas je potřeba nainstalovat ovladač pro některé klony Arduina (čínské verze) s USB převodníkem CH340](http://robotikabrno.cz/docs/arduino/ch341ser.exe)
* projdi si následující [tutoriál](https://github.com/RoboticsBrno/ArduinoLearningKitStarter/wiki/Home/#tutorial) 

## Tutorial
[Rychlý tutoriál na ArduinoLearningKitStarter.](https://www.youtube.com/watch?v=70eCpsUrcOA&feature=youtu.be)

Poznámka: V tutoriálu se používá knihovna [LearningKit.h](https://github.com/RoboticsBrno/ArduinoLearningKitStarter/releases/download/0.1/LearningKit.h). Tuto knihovnu je potřeba nahrát do složky s Arduino projektem nebo si stáhnout [demo projekt](https://github.com/RoboticsBrno/ArduinoLearningKitStarter/releases/download/0.1/ArduinoLearningKitStarter-demo-project.rar), v kterém je vše nachystáno.

## Pinout

```c
// ArduninoLearningKitStarter v0.1 
// JP&JM&JS 9-16

#define L_RGB_R       5 // LED_RGB_RED
#define L_RGB_G      11 // LED_RGB_GREEN
#define L_RGB_B       6 // LED_RGB_BLUE
  
#define L1_R         12 // LED_RED
#define L2_Y         13 // LED_YELLOW
#define L3_G          7 // LED_GREEN
#define L4_B          8 // LED_BLUE

#define SW1           3 // BUTTON_RIGHT
#define SW2           4 // BUTTON_MIDDLE
#define SW3           2 // BUTTON_LEFT

#define PIEZO_A       9 // PIN_PIEZO_A
#define PIEZO_B      10 // PIN_PIEZO_B 

#define P1           A0 // POT_RIGHT
#define P2           A1 // POT_LEFT

#define PR           A2 // LIGHT_SENSOR (PHOTORESISTOR)

#define DHT11        A3 // DHTPIN
```

### [Testovací firmware](https://github.com/yaqwsx/ArduinoLearningKitStarter/blob/test_fw/test_fw/test_fw.ino)

### [Schema](https://github.com/yaqwsx/ArduinoLearningKitStarter/releases/download/0.1/robotarna_arduino.pdf)

## ArduinoLearningKitStarter - vizualizace (v0.1)

![ArduinoLearningKitStarter-gerber_viewer-front](https://github.com/yaqwsx/ArduinoLearningKitStarter/releases/download/0.1/ArduinoLearningKitStarter-gerber_viewer-front.png)

## Foto
![ALKSv0.1-IMG03-LED+PIEZE-DETAIL2](https://github.com/RoboticsBrno/ArduinoLearningKitStarter/releases/download/0.1/ALKSv0.1-IMG03-LED_PIEZE-DETAIL2.JPG)

![ALKSv0.1-IMG04-BTNS+POTS](https://github.com/RoboticsBrno/ArduinoLearningKitStarter/releases/download/0.1/ALKSv0.1-IMG04-BTNS_POTS.JPG)

![ALKSv0.1-IMG07-ALL-TOP-DETAIL2](https://github.com/RoboticsBrno/ArduinoLearningKitStarter/releases/download/0.1/ALKSv0.1-IMG07-ALL-TOP-DETAIL2.JPG)



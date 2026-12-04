# Enhetscirkeln

En omnihjulsrobot i LEGO Mindstorms EV3 som styrs med en egenbyggd joystick, som i sin tur är en andra EV3. Byggd och programmerad på gymnasiet (Teknikprogrammet, 2021–2022), konstruerad i Stud.io. Roboten finns kvar på skolan och används för demonstrationer, så koden ligger kvar som den är.

![Joysticken till vänster och Enhetscirkeln till höger (Stud.io-rendering)](images/enhetscirkeln.webp)

## Hur den fungerar

Roboten har tre omnihjul med 120 graders mellanrum. Varje hjul kan bara driva i en riktning, men rullar fritt i sidled, så genom att blanda hjulens hastigheter kan roboten köra åt vilket håll som helst och samtidigt rotera.

<p align="center"><img src="images/riktningar.webp" alt="Robotens körriktningar sedd uppifrån" width="420"></p>

Joysticken har två spakar, och spakarna är EV3-motorer som används som vinkelgivare:

- **Vänster spak** roterar roboten på stället (motor B).
- **Höger spak** väljer körriktning (motor D och C, x och y). Riktningen avrundas till närmaste 30 grader, vilket gör den lättare att styra.

<p align="center"><img src="images/joystick.webp" alt="Joysticken sedd uppifrån" width="420"></p>

Joysticken gör allt räknande. Tio gånger i sekunden räknar den fram varje hjuls hastighet med enhetscirkeln, därav namnet:

```
hastighet = rotation + fart · cos(hjulets riktning − önskad riktning)
```

och skickar de tre hastigheterna till roboten via Bluetooth. Roboten tar bara emot och kör motorerna.

När joysticken startar kalibrerar den sig själv: varje spak körs till sitt ena och andra ändläge, och mitten blir noll. Spakarna har en dödzon, och för låga hastigheter avrundas till noll.

## Filer

| Fil | Körs på | Vad den gör |
|---|---|---|
| `joystickserver.py` | Joysticken | Kalibrerar spakarna, räknar fram hjulhastigheterna och skickar dem (Bluetooth-server). |
| `joystickreciever.py` | Roboten | Ansluter till joysticken, tar emot hastigheterna och kör hjulen. |
| `remotecontroller.py` | Roboten | En tidigare version som styrs med LEGO:s IR-fjärrkontroll i stället för joysticken. |
| `docs/enhetscirkeln-instruktionsmanual.pdf` | – | Manualen jag lämnade till skolan (2022): hur roboten styrs med fjärrkontrollen och med joysticken. |
| `model/enhetscirkeln.io` | – | Stud.io-modellen av roboten och joysticken (december 2021). Öppnas i [Stud.io](https://www.bricklink.com/v3/studio/download.page). |

## Köra den

Kräver två EV3:or med [Pybricks MicroPython](https://pybricks.com/ev3-micropython/) (EV3 MicroPython-bilden).

1. Para ihop de två EV3:orna via Bluetooth. Joystickens EV3 ska heta `hawking`, eftersom roboten letar efter det namnet.
2. Koppla in motorerna. Joysticken: B = rotationsspaken, D = x, C = y. Roboten: B = vänster hjul, D = höger hjul, C = bakhjulet. För `remotecontroller.py` sitter IR-sensorn i port 4.
3. Starta `joystickserver.py` på joysticken och rör inte spakarna medan den kalibrerar. När den säger *searching* väntar den på roboten.
4. Starta `joystickreciever.py` på roboten. Båda spelar ett bekräftelseljud när de är anslutna.

Om anslutningen bryts larmar joysticken och avslutar.

---

*English:* An omni-wheel LEGO Mindstorms EV3 robot controlled by a custom joystick that is a second EV3, built in high school (2021–2022). The joystick calibrates its sticks, computes each wheel's speed with the unit circle and sends the speeds to the robot over Bluetooth. Pybricks MicroPython. The robot is still used for demonstrations at the school, so the code is kept as it was.

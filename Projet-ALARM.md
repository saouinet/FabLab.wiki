# Indicateur par LED

ALARM utilise des LEDs Neopixels comme indicateur.

Plus d'informations: https://docs.micropython.org/en/latest/esp8266/tutorial/neopixel.html

Les indications suivantes sont utilisées:
* non connecté au wifi: rouge fixe
* défaut de configuration (LEDs vs. identifiants configurés): rouge clignotant
* test d'initialisation de la LED: vert
* indicateur de position de l'identifiant cherché: blanc
* en attente de scan: éteint

# Installation des librairies pour micro-python avec upip

Source: https://wiki.mchobby.be/index.php?title=MicroPython-Hack-upip

```python
import upip
upip.install("micropython-umqtt.robust")
```

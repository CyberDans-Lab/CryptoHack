# Introduction to CryptoHack

### Finding Flags
![Finding Flags](Finding Flags.png)

Kurze Einführung um mit Flags zuarbeiten. Ein Flag besteht aus einem Präfix "crypto" und kennzeichnet eindeutig die Platform, gefolgt von
geschweifte Klammern "{...}" mit einem Text inhalt.
Um das level zu lösen wurde einfach das bereits erwähnte "crypto{y0u_f0und_th3_fl4g}" Flag in das Lösungsfeld eingefügt.


### Great Snakes
![Great Snakes](Great-Snakes.png)

Das Level beschreibt die Wichtigkeit von programmierung und setzt dabei auf Python 3. Dabei wird uns ein "great_snakes.py" zurverfügung gestellt.
Da ich mit der VS-Code IDE arbeite installiere ich die Python extension und führe das skript aus.
Dabei erhalte ich den Flag "crypto{z3n_0f_pyth0n}".

Inhalt der datei:

```python
#!/usr/bin/env python3

import sys
# import this

if sys.version_info.major == 2:
    print("You are running Python 2, which is no longer supported. Please update to Python 3.")

ords = [81, 64, 75, 66, 70, 93, 73, 72, 1, 92, 109, 2, 84, 109, 66, 75, 70, 90, 2, 92, 79]

print("Here is your flag:")
print("".join(chr(o ^ 0x32) for o in ords))

``` 


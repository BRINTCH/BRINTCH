# Geoffrey Ngoula · BRINTCH

**Software Developer & Hardware Inventor**

I develop software and build electronic prototypes. I especially enjoy projects where I can design a circuit, write the C++ firmware that drives it, and test how the two work together.

## Featured project · [LED Visual Signal System](https://github.com/BRINTCH/LED-Visual-Signal-System.)

[![Two 100 ms pulses every 1.5 seconds on Arduino pin D12](https://raw.githubusercontent.com/BRINTCH/LED-Visual-Signal-System./main/signal.svg)](https://github.com/BRINTCH/LED-Visual-Signal-System.)

How can I tell at a glance whether an Arduino is still running its main loop? I use a single LED and a distinctive double flash.

- **Electronics** · A red LED and a 220 Ω resistor connect to pin D12. The circuit can be simulated in Wokwi.
- **Software** · The firmware switches between four modes over serial. Using `millis()` leaves the loop free to handle input between flashes.
- **Testing** · C++ tests check pulse timing, serial commands and timer rollover without a physical board.

[Read the firmware](https://github.com/BRINTCH/LED-Visual-Signal-System./blob/main/VisualSignal/VisualSignal.ino) · [Explore the tests](https://github.com/BRINTCH/LED-Visual-Signal-System./blob/main/tests/signal.cpp) · [Guide en français](https://github.com/BRINTCH/LED-Visual-Signal-System./blob/main/README.fr.md)

<details>
<summary>À propos de moi en français</summary>

Je suis développeur logiciel et inventeur en électronique. J’aime concevoir le circuit, programmer le microcontrôleur et tester le comportement de l’ensemble. Avec mon projet LED, deux éclats suffisent pour voir que la boucle du programme continue de tourner.

</details>

---

**BRINTCH** · *I write code. I build hardware. I invent.*

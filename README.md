<!--
author:   Physik-Fachbereich
version:  1.0.0
language: de
narrator: Deutsch Female
comment:  Physik Grundkurs Klasse 12 (Brandenburg, Sek II) – Themenfeld Schwingungen und Wellen:
          Entstehung, Form, Ausbreitung und Eigenschaften elektromagnetischer Wellen
          mit Wiederholung des elektromagnetischen Schwingkreises und Ausblick auf das EM-Spektrum.
-->

# Elektromagnetische Wellen

**Physik – Grundkurs Klasse 12**

> Radio, WLAN, Handy, Licht, Röntgenbild: Hinter all dem stecken elektromagnetische Wellen.
> In dieser Einheit klären wir, **wie** sie entstehen, **wie** sie aussehen, **wie** sie sich ausbreiten
> und **welche Eigenschaften** sie haben.

**Lernziele** – Am Ende dieser Einheit kannst du …

1. die Vorgänge im elektromagnetischen Schwingkreis beschreiben und die Thomsonsche Schwingungsgleichung anwenden,
2. erklären, wie aus einem geschlossenen Schwingkreis ein Hertzscher Dipol wird,
3. die Entstehung und Ablösung einer elektromagnetischen Welle qualitativ beschreiben,
4. die Struktur einer EM-Welle (Transversalwelle, $\vec E \perp \vec B \perp \vec c$) darstellen,
5. die Ausbreitungsgeschwindigkeit angeben und mit $c = \lambda \cdot f$ rechnen,
6. Reflexion, Brechung, Beugung, Interferenz und Polarisation als Welleneigenschaften nachweisen,
7. das elektromagnetische Spektrum grob gliedern.

**Gliederung**

1. Wiederholung: Der elektromagnetische Schwingkreis
2. Vom geschlossenen zum offenen Schwingkreis – der Hertzsche Dipol
3. Entstehung elektromagnetischer Wellen
4. Form und Struktur einer EM-Welle
5. Ausbreitung elektromagnetischer Wellen
6. Eigenschaften elektromagnetischer Wellen
7. Ausblick: Das elektromagnetische Spektrum
8. Abschlusstest


## 1. Wiederholung: Der elektromagnetische Schwingkreis

--{{0}}--
Bevor wir zu den Wellen kommen, wiederholen wir den elektromagnetischen Schwingkreis.
Er ist sozusagen die Keimzelle jeder elektromagnetischen Welle.

Ein **elektromagnetischer Schwingkreis** (LC-Schwingkreis) besteht aus einem **Kondensator** mit der Kapazität $C$ und einer **Spule** mit der Induktivität $L$.

```ascii
          S
   +-----/ ------+
   |             |
  ---            )
  --- C          ) L
   |             )
   |             |
   +-------------+
```

Wird der Kondensator aufgeladen und anschließend über die Spule entladen, entsteht eine **elektromagnetische Schwingung**: Ladung, Spannung und Stromstärke ändern sich periodisch.


### Ablauf einer Schwingungsperiode

--{{0}}--
Schauen wir uns eine Periode Schritt für Schritt an. Entscheidend ist, dass sich die Energie
ständig zwischen dem elektrischen Feld des Kondensators und dem magnetischen Feld der Spule hin- und herbewegt.

| Zeitpunkt | Kondensator | Spule | Energie |
|-----------|-------------|-------|---------|
| $t = 0$ | voll geladen, $U = U_{max}$ | $I = 0$ | nur im **elektrischen Feld**: $W_{el} = \frac{1}{2} C U_{max}^2$ |
| $t = \frac{T}{4}$ | entladen, $U = 0$ | $I = I_{max}$ | nur im **magnetischen Feld**: $W_{mag} = \frac{1}{2} L I_{max}^2$ |
| $t = \frac{T}{2}$ | umgekehrt geladen, $U = -U_{max}$ | $I = 0$ | wieder nur im elektrischen Feld |
| $t = \frac{3T}{4}$ | entladen, $U = 0$ | $I = -I_{max}$ | wieder nur im magnetischen Feld |
| $t = T$ | Ausgangszustand | $I = 0$ | — |

{{1}}
**Warum fließt der Strom weiter, obwohl der Kondensator schon leer ist?**

{{1}}
Die **Selbstinduktion** der Spule verhindert, dass der Strom schlagartig zusammenbricht. Das zusammenfallende Magnetfeld induziert eine Spannung, die den Strom aufrechterhält – der Kondensator wird dadurch umgekehrt aufgeladen. Die Spule wirkt also wie eine „träge Masse“ beim Federpendel.

{{2}}
> **Merke:** Spannung $U(t)$ und Stromstärke $I(t)$ sind um eine Viertelperiode ($\frac{T}{4}$, also $90°$) gegeneinander phasenverschoben.
>
> $$U(t) = U_{max} \cdot \cos(\omega t) \qquad I(t) = -I_{max} \cdot \sin(\omega t)$$


### Analogie zum Federschwinger

| Mechanischer Federschwinger | Elektromagnetischer Schwingkreis |
|---|---|
| Auslenkung $s$ | Ladung $Q$ |
| Geschwindigkeit $v$ | Stromstärke $I$ |
| Masse $m$ (Trägheit) | Induktivität $L$ |
| Federkonstante $D$ | Kehrwert der Kapazität $\frac{1}{C}$ |
| potenzielle (Spann-)Energie $\frac{1}{2} D s^2$ | elektrische Feldenergie $\frac{1}{2} \frac{Q^2}{C}$ |
| kinetische Energie $\frac{1}{2} m v^2$ | magnetische Feldenergie $\frac{1}{2} L I^2$ |
| $T = 2\pi \sqrt{\frac{m}{D}}$ | $T = 2\pi \sqrt{L \cdot C}$ |

--{{1}}--
Wenn du die Formel für den Federschwinger kennst, kannst du die Thomsonsche Gleichung direkt übersetzen:
Aus m wird L, aus D wird eins durch C.


### Die Thomsonsche Schwingungsgleichung

Für einen ungedämpften Schwingkreis gilt die **Thomsonsche Schwingungsgleichung** (William Thomson, später Lord Kelvin, 1853):

$$
\boxed{T = 2\pi \sqrt{L \cdot C}} \qquad \text{bzw.} \qquad \boxed{f = \frac{1}{2\pi \sqrt{L \cdot C}}}
$$

mit $[L] = 1\,\text{H}$ (Henry) und $[C] = 1\,\text{F}$ (Farad).

{{1}}
**Folgerungen:**

{{1}}
* Größere Kapazität oder größere Induktivität → **längere** Periodendauer, **kleinere** Frequenz.
* Für **hohe Frequenzen** braucht man **kleine** Werte für $L$ und $C$.

{{2}}
**Beispiel:** $L = 250\,\text{mH}$, $C = 4\,\mu\text{F}$

{{2}}
$$
T = 2\pi \sqrt{0{,}25\,\text{H} \cdot 4 \cdot 10^{-6}\,\text{F}} = 2\pi \cdot 10^{-3}\,\text{s} \approx 6{,}3\,\text{ms}
\quad \Rightarrow \quad f \approx 159\,\text{Hz}
$$


### Interaktiv: Thomson-Rechner

Verändere $L$ und $C$ mit den Schiebereglern und beobachte die Eigenfrequenz.

Induktivität $L$ in mH: <script input="range" input-always-active value="250" min="1" max="1000" step="1" default="250" output="L">@input</script>

Kapazität $C$ in µF: <script input="range" input-always-active value="4" min="0.1" max="100" step="0.1" default="4" output="C">@input</script>

Periodendauer $T$: <script>
let L = @input(`L`) * 1e-3;
let C = @input(`C`) * 1e-6;
(2 * Math.PI * Math.sqrt(L * C) * 1000).toFixed(3) + " ms"
</script>

Eigenfrequenz $f$: <script>
let L = @input(`L`) * 1e-3;
let C = @input(`C`) * 1e-6;
(1 / (2 * Math.PI * Math.sqrt(L * C))).toFixed(1) + " Hz"
</script>

**Arbeitsauftrag:** Wie musst du $C$ verändern, um die Frequenz zu verdoppeln, wenn $L$ gleich bleibt?

[(X)] $C$ auf ein Viertel verkleinern
[( )] $C$ halbieren
[( )] $C$ verdoppeln
[( )] $C$ vervierfachen
[[?]] In der Formel steht $C$ unter einer Wurzel.
****************************************
Da $f \sim \frac{1}{\sqrt{C}}$ gilt, muss $\sqrt{C}$ halbiert werden – also $C$ auf ein Viertel sinken.
****************************************


### Gedämpfte und ungedämpfte Schwingung

--{{0}}--
In einem echten Schwingkreis gibt es immer einen ohmschen Widerstand. Ein Teil der Energie wird in
thermische Energie umgewandelt, die Schwingung klingt ab.

* **Gedämpfte Schwingung:** Der ohmsche Widerstand $R$ der Leitungen und der Spule wandelt Energie in thermische Energie um → die Amplitude nimmt exponentiell ab.
* **Ungedämpfte Schwingung:** Die Energieverluste müssen im Takt der Eigenfrequenz ersetzt werden – z. B. durch eine **Rückkopplungsschaltung** (Meißner-Schaltung) mit Transistor.

```ascii
  gedämpft:                         ungedämpft (Rückkopplung):

  U |\                              U |  _     _     _     _
    | \  _                            | / \   / \   / \   /
    |  \/ \  _                        |/   \ /   \ /   \ /
    +------\/-\/~~~~~~~~ t            +-----\-----\-----\---- t
    |                                 |      \_/   \_/   \_/
```

**Frage:** Was passiert mit der Energie im Schwingkreis, wenn die Spannung am Kondensator gerade null ist?

[( )] Die Energie ist vollständig in Wärme umgewandelt.
[(X)] Die Energie steckt (fast) vollständig im Magnetfeld der Spule.
[( )] Die Energie steckt im elektrischen Feld des Kondensators.
[( )] Es ist keine Energie mehr im Schwingkreis.
****************************************
Bei $U = 0$ ist die Stromstärke maximal – die Energie ist im **magnetischen Feld** der Spule gespeichert: $W_{mag} = \frac{1}{2} L I_{max}^2$.
****************************************


## 2. Vom geschlossenen zum offenen Schwingkreis

--{{0}}--
Ein normaler Schwingkreis strahlt praktisch keine Energie ab: Das elektrische Feld bleibt im Kondensator,
das magnetische Feld in der Spule. Wie bekommen wir die Felder nach draußen?

**Problem:** Im geschlossenen Schwingkreis sind die Felder auf kleine Raumbereiche **konzentriert**:

* das elektrische Feld zwischen den Kondensatorplatten,
* das magnetische Feld im Inneren der Spule.

Es wird kaum Energie in den Raum abgestrahlt. Außerdem ist die Frequenz (Hz bis kHz) viel zu klein für eine wirksame Abstrahlung.

{{1}}
**Lösungsidee (Heinrich Hertz, 1886):** Den Schwingkreis „aufbiegen“!

{{1}}
```ascii
   geschlossener         Platten auseinander,      offener Schwingkreis:
   Schwingkreis          weniger Windungen         Hertzscher Dipol

   +--||--+               +-   -+                        +
   |      |              /       \                       |
   |      )             |         |                      |
   |      )              \       /                       |
   +------+               +-~~~-+                        |
                                                         +
    L, C groß             L, C kleiner              L, C sehr klein
    f klein               f größer                  f sehr groß
```

{{2}}
* Die Kondensatorplatten werden auseinandergezogen und verkleinert → $C$ wird kleiner.
* Die Spule wird zu einem geraden Leiterstück → $L$ wird kleiner.
* Nach Thomson: $f = \frac{1}{2\pi\sqrt{LC}}$ wird **sehr groß** (MHz bis GHz).
* Die Felder sind nicht mehr eingeschlossen, sondern greifen **weit in den Raum** hinaus.

{{3}}
> **Merke:** Ein gerader Leiter, in dem eine hochfrequente elektromagnetische Schwingung stattfindet, heißt **Hertzscher Dipol** (Dipolantenne). Er ist ein **offener Schwingkreis**.


### Der Hertzsche Dipol

--{{0}}--
Im Dipol schwingen die Elektronen hin und her. An den Enden sammelt sich abwechselnd positive und negative Ladung,
in der Mitte ist der Strom am größten.

Im Dipol schwingen Elektronen hochfrequent hin und her.

* An den **Enden** kann kein Strom fließen ($I = 0$), dort ist die Ladung bzw. Spannung maximal.
* In der **Mitte** ist die Stromstärke maximal, die Spannung null.

Es bildet sich eine **stehende Welle** von Strom und Spannung auf dem Stab:

```ascii
     Stromverteilung I            Spannungsverteilung U

           ___                    +                 
         /     \                    \               
        /       \                     \             
   ----+---------+----        ----+-----\-----+---- 
     Ende      Ende              Ende     \   Ende  
                                            \       
                                              -     
     Knoten   Bauch   Knoten     Bauch   Knoten   Bauch
```

{{1}}
Die **Grundschwingung** stellt sich ein, wenn die Dipollänge genau einer halben Wellenlänge entspricht:

{{1}}
$$
\boxed{l = \frac{\lambda}{2}} \qquad \Rightarrow \qquad f_0 = \frac{c}{2l}
$$

{{2}}
**Beispiel:** Für UKW-Radio mit $f = 100\,\text{MHz}$ gilt $\lambda = \frac{c}{f} = 3\,\text{m}$. Der passende $\frac{\lambda}{2}$-Dipol ist also **1,5 m** lang.


### Anregung und Nachweis

**Anregung (Sender):** Ein Dipol wird durch **induktive Kopplung** an einen ungedämpften Hochfrequenz-Schwingkreis angeregt. Stimmen Eigenfrequenz des Dipols und Erregerfrequenz überein, liegt **Resonanz** vor – der Dipol schwingt besonders stark.

**Nachweis (Empfänger):**

* Ein zweiter, gleich langer Dipol mit einem **Glühlämpchen** in der Mitte (dort ist der Strom am größten) leuchtet auf.
* Das Lämpchen leuchtet am hellsten, wenn der Empfangsdipol **parallel** zum Sendedipol ausgerichtet ist.
* Steht der Empfangsdipol **senkrecht** zum Sender, leuchtet das Lämpchen **nicht** → erster Hinweis auf **Polarisation**.

{{1}}
**Frage:** Ein Empfangsdipol soll auf einen Sender mit $f = 500\,\text{MHz}$ abgestimmt werden. Wie lang muss er sein?

{{1}}
[( )] 60 cm
[(X)] 30 cm
[( )] 15 cm
[( )] 1,5 m
[[?]] Berechne zuerst $\lambda = \frac{c}{f}$.
****************************************
$\lambda = \frac{3 \cdot 10^8\,\text{m/s}}{5 \cdot 10^8\,\text{Hz}} = 0{,}6\,\text{m}$, also $l = \frac{\lambda}{2} = 0{,}3\,\text{m} = 30\,\text{cm}$.
****************************************


## 3. Entstehung elektromagnetischer Wellen

--{{0}}--
Jetzt zum Kern: Wie löst sich ein Feld vom Dipol ab und wandert in den Raum? Die Antwort hat James Clerk Maxwell
schon um 1864 theoretisch gegeben – Hertz hat sie erst über zwanzig Jahre später experimentell bestätigt.

### Die Grundidee von Maxwell

James Clerk Maxwell (1831–1879) fasste alle Gesetze der Elektrodynamik in vier Gleichungen zusammen. Für uns sind zwei Aussagen entscheidend:

| | Aussage | bekannt als |
|---|---|---|
| **1** | Ein sich **zeitlich änderndes Magnetfeld** erzeugt ein elektrisches Wirbelfeld. | Induktion (Faraday) |
| **2** | Ein sich **zeitlich änderndes elektrisches Feld** erzeugt ein magnetisches Wirbelfeld. | Maxwells Ergänzung („Verschiebungsstrom“) |

{{1}}
> **Konsequenz:** Die beiden Felder können sich **gegenseitig erzeugen** – ganz ohne Ladungen oder Leiter. Ein einmal entstandenes, sich änderndes Feld „zieht“ das andere nach sich und breitet sich so im Raum aus.
>
> Diese sich selbst erhaltende Verkettung von $\vec E$- und $\vec B$-Feld heißt **elektromagnetische Welle**.

{{2}}
```ascii
   E ändert sich ──► erzeugt B ──► B ändert sich ──► erzeugt E ──► ...
       ▲                                                      │
       └──────────────────────────────────────────────────────┘
                      Ausbreitung in den Raum
```


### Ablösung der Feldlinien vom Dipol

--{{0}}--
Betrachten wir nun das elektrische Feld eines schwingenden Dipols in vier Momentaufnahmen.

Die elektrischen Feldlinien verlaufen vom positiv zum negativ geladenen Ende des Dipols. Wie sie sich ablösen, zeigt die Abfolge:

{{1}}
**① Aufbau:** Die Ladungen trennen sich, die Feldlinien wachsen nach außen.

{{2}}
**② Maximale Ladungstrennung:** Das Feld hat sich weit in den Raum ausgedehnt. Da es sich mit endlicher Geschwindigkeit $c$ ausbreitet, „wissen“ die äußeren Bereiche noch nichts von der nächsten Änderung.

{{3}}
**③ Rückfluss der Ladungen:** Die Ladungen bewegen sich zurück zur Mitte. Die Feldlinien werden eingeschnürt, die äußeren Teile laufen aber weiter nach außen.

{{4}}
**④ Ablösung:** Die Feldlinien schließen sich zu **geschlossenen Schleifen** und lösen sich vom Dipol. Gleichzeitig baut sich mit umgekehrter Polung das nächste Feld auf.

{{4}}
```ascii
          ___           ___
        /     \       /     \
       |   _   |  +  |   _   |
       |  / \  |  |  |  / \  |      geschlossene E-Feldlinien
       |  \_/  |  |  |  \_/  |      wandern nach außen
        \_____/   |   \_____/
                  -
               Dipol
```

{{5}}
Das magnetische Feld umgibt den Dipol als **konzentrische Kreise** (wie um jeden stromdurchflossenen Leiter) und löst sich ebenfalls ab. Es steht **senkrecht** auf den elektrischen Feldlinien.


### Nahfeld und Fernfeld

* **Nahfeld** (Abstand $r \lesssim \lambda$): $\vec E$ und $\vec B$ sind um $90°$ phasenverschoben – wie $U$ und $I$ im Schwingkreis. Die Energie pendelt größtenteils zwischen Dipol und Umgebung hin und her.
* **Fernfeld** (Abstand $r \gg \lambda$): $\vec E$ und $\vec B$ schwingen **in Phase**. Die Energie wird dauerhaft abgestrahlt – das ist die eigentliche elektromagnetische Welle.

{{1}}
**Abstrahlcharakteristik:** Ein Dipol strahlt **senkrecht** zu seiner Achse am stärksten ab. In Richtung der Dipolachse wird **keine** Energie abgestrahlt.

{{1}}
```ascii
                   Dipolachse
                       |
             .--.      |      .--.
           /      \    |    /      \
          |  stark |   +   | stark  |      ◄── Abstrahlung
           \      /    |    \      /           senkrecht zur Achse
             '--'      |      '--'             am größten
                       |
                  (keine Abstrahlung
                   entlang der Achse)
```

{{2}}
**Frage:** Welche Voraussetzungen sind nötig, damit eine elektromagnetische Welle entsteht? (Mehrfachauswahl)

{{2}}
[[X]] Es müssen sich elektrische bzw. magnetische Felder zeitlich ändern.
[[X]] Ladungen müssen beschleunigt bewegt werden (z. B. schwingen).
[[ ]] Es muss ein Medium (z. B. Luft) vorhanden sein.
[[ ]] Es muss ein konstanter Gleichstrom fließen.
****************************************
EM-Wellen entstehen durch **beschleunigte Ladungen** bzw. sich zeitlich **ändernde Felder**. Ein konstanter Gleichstrom erzeugt nur ein statisches Magnetfeld. Ein Medium ist **nicht** erforderlich.
****************************************


## 4. Form und Struktur einer EM-Welle

--{{0}}--
Wie sieht eine elektromagnetische Welle im Fernfeld aus? Wir betrachten eine Momentaufnahme entlang der Ausbreitungsrichtung.

Im Fernfeld eines Dipols lässt sich die Welle als **ebene, harmonische Welle** beschreiben:

```ascii
        E (y-Richtung)
        ^
        |    _               _
        |  /   \           /   \
        | /     \         /     \
  ------+--------\-------/-------\--------> x  (Ausbreitungsrichtung c)
       /|         \     /         \
      / |          \_ _/           \_ _/
     /  
    /    ~~ B schwingt in z-Richtung (senkrecht zu E und c), in Phase mit E ~~
   z
  B
```

> **Merke – Struktur einer EM-Welle:**
>
> 1. Eine elektromagnetische Welle ist eine **Transversalwelle**.
> 2. Elektrischer Feldvektor $\vec E$, magnetischer Feldvektor $\vec B$ und Ausbreitungsrichtung $\vec c$ stehen **paarweise senkrecht** aufeinander (Rechtssystem).
> 3. $\vec E$ und $\vec B$ schwingen im Fernfeld **in Phase** (gleichzeitig maximal und gleichzeitig null).
> 4. Für die Beträge gilt: $E = c \cdot B$.


### Mathematische Beschreibung

Für eine Welle, die sich in $x$-Richtung ausbreitet, gilt:

$$
E(x,t) = E_{max} \cdot \sin\left(2\pi \left(\frac{t}{T} - \frac{x}{\lambda}\right)\right)
\qquad
B(x,t) = B_{max} \cdot \sin\left(2\pi \left(\frac{t}{T} - \frac{x}{\lambda}\right)\right)
$$

Dabei gilt:

| Größe | Bedeutung |
|---|---|
| $\lambda$ | Wellenlänge: Abstand zweier benachbarter Punkte gleicher Phase |
| $T$ | Periodendauer der Schwingung (bestimmt durch den Sender) |
| $f = \frac{1}{T}$ | Frequenz |
| $E_{max}$, $B_{max}$ | Amplituden der Feldstärken |


### Polarisation

Bei der Dipolstrahlung schwingt der $\vec E$-Vektor immer **parallel zur Dipolachse**. Die Welle ist **linear polarisiert**.

* Die Ebene, in der $\vec E$ schwingt, heißt **Schwingungsebene**.
* Ein Empfangsdipol empfängt nur, wenn er (eine Komponente) **parallel** zu $\vec E$ hat.
* Ein **Metallgitter** aus parallelen Stäben lässt die Welle nur durch, wenn $\vec E$ **senkrecht** zu den Stäben schwingt. (Parallel zu den Stäben werden die Elektronen in Bewegung versetzt, die Energie wird absorbiert bzw. reflektiert.)

{{1}}
> **Polarisierbarkeit ist ein Nachweis für Transversalwellen.** Longitudinalwellen (z. B. Schall in Luft) lassen sich nicht polarisieren.

{{2}}
**Frage:** Ein Sender hat einen senkrecht stehenden Dipol. Wie muss ein Empfangsdipol ausgerichtet sein, um maximal zu empfangen?

{{2}}
[(X)] senkrecht (parallel zum Sendedipol)
[( )] waagerecht (senkrecht zum Sendedipol)
[( )] unter 45°
[( )] Die Ausrichtung spielt keine Rolle.
****************************************
$\vec E$ schwingt parallel zur Sendedipolachse, also senkrecht. Ein ebenfalls senkrechter Empfangsdipol wird maximal angeregt.
****************************************


## 5. Ausbreitung elektromagnetischer Wellen

### Ausbreitungsgeschwindigkeit

--{{0}}--
Maxwell konnte aus seinen Gleichungen die Geschwindigkeit der Welle berechnen – und stellte fest, dass sie genau mit der
damals bekannten Lichtgeschwindigkeit übereinstimmt. Daraus schloss er: Licht ist eine elektromagnetische Welle.

Maxwell berechnete die Ausbreitungsgeschwindigkeit aus zwei Naturkonstanten:

$$
\boxed{c = \frac{1}{\sqrt{\varepsilon_0 \cdot \mu_0}}}
$$

mit der elektrischen Feldkonstante $\varepsilon_0 = 8{,}854 \cdot 10^{-12}\,\frac{\text{As}}{\text{Vm}}$ und der magnetischen Feldkonstante $\mu_0 = 1{,}257 \cdot 10^{-6}\,\frac{\text{Vs}}{\text{Am}}$:

$$
c = \frac{1}{\sqrt{8{,}854 \cdot 10^{-12} \cdot 1{,}257 \cdot 10^{-6}}}\,\frac{\text{m}}{\text{s}} \approx 2{,}998 \cdot 10^{8}\,\frac{\text{m}}{\text{s}}
$$

{{1}}
> **Merke:** Alle elektromagnetischen Wellen breiten sich im Vakuum mit **Lichtgeschwindigkeit** aus:
> $$c_0 \approx 3 \cdot 10^8\,\frac{\text{m}}{\text{s}} = 300\,000\,\frac{\text{km}}{\text{s}}$$
> **Licht ist eine elektromagnetische Welle.**


### Grundgleichung der Wellenlehre

Wie für jede Welle gilt:

$$
\boxed{c = \lambda \cdot f}
$$

* Die **Frequenz** $f$ wird vom **Sender** festgelegt und ändert sich bei der Ausbreitung nicht.
* Die **Wellenlänge** $\lambda$ ergibt sich aus Frequenz und Ausbreitungsgeschwindigkeit.

**In Materie** ist die Ausbreitungsgeschwindigkeit kleiner:

$$
c = \frac{c_0}{n} \qquad (n: \text{Brechzahl, z. B. } n_{Glas} \approx 1{,}5)
$$

{{1}}
**Kein Medium nötig!** Anders als Schall- oder Wasserwellen brauchen elektromagnetische Wellen **keinen Träger**. Sie breiten sich auch im Vakuum aus – deshalb erreicht uns das Licht der Sonne durch den leeren Weltraum.

{{2}}
**Übung:** Ein WLAN-Router sendet mit $f = 2{,}4\,\text{GHz}$. Wie groß ist die Wellenlänge?

{{2}}
[( )] 1,25 m
[( )] 0,8 cm
[(X)] 12,5 cm
[( )] 72 cm
****************************************
$\lambda = \frac{c}{f} = \frac{3 \cdot 10^8\,\text{m/s}}{2{,}4 \cdot 10^9\,\text{Hz}} = 0{,}125\,\text{m} = 12{,}5\,\text{cm}$
****************************************


### Interaktiv: Wellenlängen-Rechner

Frequenz $f$ in MHz: <script input="range" input-always-active value="100" min="1" max="10000" step="1" default="100" output="f">@input</script>

Wellenlänge im Vakuum: <script>
let f = @input(`f`) * 1e6;
let lambda = 3e8 / f;
lambda >= 1 ? lambda.toFixed(2) + " m" : (lambda * 100).toFixed(2) + " cm"
</script>

Länge eines passenden λ/2-Dipols: <script>
let f = @input(`f`) * 1e6;
let l = 3e8 / f / 2;
l >= 1 ? l.toFixed(2) + " m" : (l * 100).toFixed(2) + " cm"
</script>


### Energietransport

Eine elektromagnetische Welle transportiert **Energie**, aber **keine Materie**.

* Die Energie ist zu gleichen Teilen im elektrischen und im magnetischen Feld gespeichert.
* Mit zunehmender Entfernung vom Sender verteilt sich die Energie auf eine immer größere Fläche → die **Intensität nimmt ab** (bei kugelförmiger Ausbreitung $I \sim \frac{1}{r^2}$).

{{1}}
**Anwendungen:** Rundfunk, Mobilfunk, WLAN, Bluetooth, Mikrowellenherd, Radar, GPS, Satellitenkommunikation …


## 6. Eigenschaften elektromagnetischer Wellen

--{{0}}--
Wenn elektromagnetische Strahlung wirklich eine Welle ist, muss sie alle typischen Welleneigenschaften zeigen.
Genau das hat Heinrich Hertz 1887 und 1888 experimentell nachgewiesen.

Heinrich Hertz wies 1887/88 nach, dass sich die Strahlung des Dipols genauso verhält wie Licht. Heute zeigt man das im Unterricht meist mit **Mikrowellen** ($\lambda \approx 3\,\text{cm}$, $f \approx 10\,\text{GHz}$), weil die Wellenlänge handlich ist.

**Versuchsaufbau:**

```ascii
   +---------+                                  +-----------+
   | Klystron|===>  Hornantenne  ~~~~~~~~~~~~>   | Empfangs- |----> Messgerät
   | (Sender)|                                  | diode     |
   +---------+                                  +-----------+
```


### Reflexion

* Mikrowellen werden an **Metallplatten** reflektiert.
* Es gilt das **Reflexionsgesetz**: Einfallswinkel = Reflexionswinkel ($\alpha = \alpha'$).

{{1}}
**Anwendung:** Radar, Parabolantennen (Satellitenschüssel), Abschirmung im Mikrowellenherd (Metallgitter in der Tür!).


### Brechung

* Beim Übergang in ein anderes Medium (z. B. ein Prisma aus Paraffin oder Kunststoff) ändern Mikrowellen ihre Richtung.
* Es gilt das **Brechungsgesetz**: $\frac{\sin\alpha}{\sin\beta} = \frac{c_1}{c_2}$.
* Eine **Paraffinlinse** kann Mikrowellen bündeln – genau wie eine Glaslinse Licht.


### Beugung

* Hinter einem **Spalt** oder an einer **Kante** breiten sich die Wellen auch in den geometrischen Schattenraum aus.
* Die Beugung ist besonders deutlich, wenn die Spaltbreite in der Größenordnung der Wellenlänge liegt.

{{1}}
**Alltag:** Langwellen-Radio empfängt man auch hinter Bergen und Gebäuden – die Wellen werden um Hindernisse gebeugt. Bei hohen Frequenzen (kleiner Wellenlänge) ist das kaum der Fall.


### Interferenz und stehende Wellen

**Interferenz am Doppelspalt:** Hinter einem Doppelspalt registriert der Empfänger abwechselnd **Maxima** (konstruktive Interferenz) und **Minima** (destruktive Interferenz).

**Stehende Wellen:** Werden Mikrowellen an einer Metallplatte senkrecht reflektiert, überlagern sich hinlaufende und reflektierte Welle zu einer **stehenden Welle**.

```ascii
  Sender  ~~~~>                                         ||
          <~~~~                                         || Metall-
                                                        || platte
   E-Feld:   _       _       _       _       _          ||
            / \     / \     / \     / \     / \         ||
          -+---+---+---+---+---+---+---+---+---+--------||
            \_/     \_/     \_/     \_/     \_/         ||
           Bauch  Knoten
           |<--- λ/2 --->|
```

{{1}}
> **Wellenlängenmessung:** Der Abstand zweier benachbarter Knoten (oder Bäuche) beträgt $\frac{\lambda}{2}$.
>
> Misst man mit der Empfangsdiode z. B. einen Knotenabstand von $d = 1{,}5\,\text{cm}$, dann ist $\lambda = 2d = 3\,\text{cm}$.
>
> Mit der bekannten Frequenz lässt sich so sogar $c = \lambda \cdot f$ bestimmen. Hertz hat auf diese Weise gezeigt, dass seine Wellen mit Lichtgeschwindigkeit laufen.

{{2}}
**Übung:** Bei einer stehenden Mikrowelle misst du über **fünf** aufeinanderfolgende Knotenabstände eine Strecke von $7{,}0\,\text{cm}$. Die Frequenz beträgt $f = 10{,}7\,\text{GHz}$. Welcher Wert ergibt sich für $c$?

{{2}}
[( )] $1{,}5 \cdot 10^8\,\frac{\text{m}}{\text{s}}$
[(X)] $3{,}0 \cdot 10^8\,\frac{\text{m}}{\text{s}}$
[( )] $7{,}5 \cdot 10^8\,\frac{\text{m}}{\text{s}}$
[( )] $6{,}0 \cdot 10^8\,\frac{\text{m}}{\text{s}}$
[[?]] Ein Knotenabstand ist $\frac{\lambda}{2}$.
****************************************
$5 \cdot \frac{\lambda}{2} = 7{,}0\,\text{cm} \Rightarrow \frac{\lambda}{2} = 1{,}4\,\text{cm} \Rightarrow \lambda = 2{,}8\,\text{cm}$

$c = \lambda \cdot f = 0{,}028\,\text{m} \cdot 10{,}7 \cdot 10^9\,\text{Hz} \approx 3{,}0 \cdot 10^8\,\frac{\text{m}}{\text{s}}$
****************************************


### Polarisation und Absorption

**Polarisation:** Ein Metallgitter zwischen Sender und Empfänger wird gedreht:

| Stellung der Gitterstäbe zu $\vec E$ | Beobachtung |
|---|---|
| parallel | kein Empfang (Welle wird absorbiert/reflektiert) |
| senkrecht | voller Empfang |
| dazwischen | teilweiser Empfang |

**Absorption:** Wasser absorbiert Mikrowellen stark. Die Wassermoleküle (Dipole) werden zum Schwingen angeregt, die Energie wird in thermische Energie umgewandelt → **Mikrowellenherd** ($f = 2{,}45\,\text{GHz}$).


### Zusammenfassung der Eigenschaften

> **Merke:** Elektromagnetische Wellen zeigen alle typischen Welleneigenschaften:
>
> | Eigenschaft | Nachweis |
> |---|---|
> | Reflexion | Metallplatte, Reflexionsgesetz |
> | Brechung | Paraffinprisma, Brechungsgesetz |
> | Beugung | Spalt, Kante |
> | Interferenz | Doppelspalt, stehende Wellen |
> | Polarisation | Metallgitter, Dipolausrichtung → **Transversalwelle** |
> | Absorption | Wasser, Metall |

**Frage:** Welches Experiment beweist, dass elektromagnetische Wellen **Transversalwellen** sind?

[( )] Reflexion an einer Metallplatte
[( )] Beugung am Spalt
[(X)] Polarisation mit einem Metallgitter
[( )] Interferenz am Doppelspalt
****************************************
Reflexion, Beugung und Interferenz zeigen alle Wellen – auch longitudinale. Nur **Transversalwellen** lassen sich polarisieren.
****************************************


## 7. Ausblick: Das elektromagnetische Spektrum

--{{0}}--
Radiowellen, Mikrowellen, Licht und Röntgenstrahlung sind physikalisch dasselbe: elektromagnetische Wellen.
Sie unterscheiden sich nur in Frequenz und Wellenlänge – und damit darin, wie sie entstehen und wie sie mit Materie wechselwirken.

Alle elektromagnetischen Wellen haben dieselbe Natur und breiten sich im Vakuum mit $c$ aus. Sie unterscheiden sich nur durch **Frequenz** bzw. **Wellenlänge**. Die Gesamtheit aller EM-Wellen bildet das **elektromagnetische Spektrum**.

```ascii
  Wellenlänge λ:
  1 km    1 m    1 mm    1 µm        1 nm       1 pm
   |-------|-------|-------|-----------|----------|
   | Radio-|Mikro- |Infra- |V|  UV  |  Röntgen | Gamma
   | wellen|wellen |rot    |I|      |          |
   |       |       |       |S|      |          |
  ---------------------------------------------------->
  kleine Frequenz,                       große Frequenz,
  geringe Energie                        hohe Energie
```

| Bereich | Wellenlänge (ca.) | Frequenz (ca.) | Entstehung | Anwendung / Vorkommen |
|---|---|---|---|---|
| **Radiowellen** | > 1 m | < 300 MHz | Schwingkreise, Antennen | Rundfunk, Funk, MRT |
| **Mikrowellen** | 1 mm – 1 m | 300 MHz – 300 GHz | Klystron, Magnetron, Halbleiter | Mobilfunk, WLAN, Radar, Mikrowellenherd |
| **Infrarot (IR)** | 780 nm – 1 mm | 300 GHz – 385 THz | Molekülschwingungen, warme Körper | Wärmebildkamera, Fernbedienung |
| **sichtbares Licht** | 380 nm – 780 nm | 385 THz – 790 THz | Elektronenübergänge in der Atomhülle | Sehen, Beleuchtung, Laser |
| **Ultraviolett (UV)** | 10 nm – 380 nm | 790 THz – 30 PHz | Elektronenübergänge, Sonne | Sonnenbräune, Desinfektion, Banknotenprüfung |
| **Röntgenstrahlung** | 10 pm – 10 nm | $3 \cdot 10^{16}$ – $3 \cdot 10^{19}$ Hz | Abbremsen schneller Elektronen, innere Atomschalen | Medizin, Materialprüfung |
| **Gammastrahlung** | < 10 pm | > $3 \cdot 10^{19}$ Hz | Atomkerne (radioaktiver Zerfall) | Strahlentherapie, Sterilisation |

{{1}}
> **Das sichtbare Licht** ist nur ein winziger Ausschnitt des Spektrums – von Violett (≈ 380 nm) bis Rot (≈ 780 nm).


### Ausblick: Energie und Wirkung

--{{0}}--
Hier deutet sich schon das nächste große Thema an: die Quantenphysik.

Mit steigender Frequenz nimmt die **Energie** zu, die die Strahlung pro Wechselwirkung an Materie abgeben kann. Das erklärt, warum

* UV-Licht Sonnenbrand verursacht, sichtbares Licht aber nicht,
* Röntgen- und Gammastrahlung **ionisierend** und damit gesundheitsschädlich sind,
* Radio- und Mikrowellen „nur“ erwärmen.

{{1}}
Wie genau dieser Zusammenhang aussieht, klären wir in der **Quantenphysik** mit dem Photoeffekt. Max Planck und Albert Einstein fanden dafür:

{{1}}
$$
E = h \cdot f \qquad (h = 6{,}626 \cdot 10^{-34}\,\text{Js} \text{: Plancksches Wirkungsquantum})
$$

{{2}}
**Frage:** Ordne richtig zu: Welche Strahlung hat die **größte** Wellenlänge?

{{2}}
[( )] UV-Strahlung
[( )] Röntgenstrahlung
[(X)] Infrarotstrahlung
[( )] sichtbares grünes Licht
****************************************
Reihenfolge nach abnehmender Wellenlänge: Infrarot > sichtbares Licht > UV > Röntgen.
****************************************


## 8. Abschlusstest

Teste dein Wissen zur gesamten Einheit.

**1. Die Periodendauer eines Schwingkreises beträgt $T$. Wie ändert sie sich, wenn sowohl $L$ als auch $C$ vervierfacht werden?**

[( )] Sie bleibt gleich.
[( )] Sie verdoppelt sich.
[(X)] Sie vervierfacht sich.
[( )] Sie versechzehnfacht sich.
****************************************
$T' = 2\pi\sqrt{4L \cdot 4C} = 2\pi\sqrt{16\,LC} = 4 \cdot 2\pi\sqrt{LC} = 4T$
****************************************

**2. Warum strahlt ein geschlossener Schwingkreis kaum elektromagnetische Wellen ab?** (Mehrfachauswahl)

[[X]] Die Felder sind auf Kondensator und Spule beschränkt.
[[X]] Die Frequenz ist zu gering.
[[ ]] Im geschlossenen Schwingkreis gibt es kein Magnetfeld.
[[ ]] Elektromagnetische Wellen benötigen ein Medium.
****************************************
Beim geschlossenen Schwingkreis sind die Felder räumlich konzentriert, und $L$ und $C$ sind groß, also ist $f$ klein. Erst beim offenen Schwingkreis (Dipol) greifen die Felder weit in den Raum, und die Frequenz ist hoch.
****************************************

**3. Wo befindet sich beim $\frac{\lambda}{2}$-Dipol in Grundschwingung der Strombauch?**

[( )] an beiden Enden
[(X)] in der Mitte
[( )] bei einem Viertel der Länge
[( )] Die Stromstärke ist überall gleich.
****************************************
An den Enden kann kein Strom fließen (Stromknoten). In der Mitte ist die Stromstärke maximal (Strombauch) – dort sitzt beim Empfangsdipol das Glühlämpchen.
****************************************

**4. Welche Aussagen über eine elektromagnetische Welle im Fernfeld sind richtig?** (Mehrfachauswahl)

[[X]] $\vec E$ und $\vec B$ stehen senkrecht aufeinander.
[[X]] $\vec E$ und $\vec B$ schwingen in Phase.
[[ ]] $\vec E$ schwingt parallel zur Ausbreitungsrichtung.
[[X]] Sie ist eine Transversalwelle.
[[ ]] Sie benötigt Luft als Ausbreitungsmedium.
****************************************
Im Fernfeld gilt: $\vec E \perp \vec B \perp \vec c$, $\vec E$ und $\vec B$ in Phase, Transversalwelle, kein Medium nötig.
****************************************

**5. Ein Radiosender strahlt auf der Wellenlänge $\lambda = 3{,}4\,\text{m}$. Welche Frequenz hat er?**

[( )] 10,2 MHz
[(X)] 88,2 MHz
[( )] 102 MHz
[( )] 1,13 GHz
****************************************
$f = \frac{c}{\lambda} = \frac{3 \cdot 10^8\,\text{m/s}}{3{,}4\,\text{m}} \approx 8{,}82 \cdot 10^7\,\text{Hz} = 88{,}2\,\text{MHz}$
****************************************

**6. Welche Aussage über das elektromagnetische Spektrum ist falsch?**

[( )] Alle EM-Wellen breiten sich im Vakuum gleich schnell aus.
[(X)] Röntgenstrahlung hat eine größere Wellenlänge als Mikrowellen.
[( )] Sichtbares Licht liegt zwischen Infrarot und UV.
[( )] Mit steigender Frequenz sinkt die Wellenlänge.
****************************************
Röntgenstrahlung hat eine **viel kleinere** Wellenlänge (pm bis nm) als Mikrowellen (mm bis m).
****************************************

**7. Wer sagte elektromagnetische Wellen theoretisch voraus, und wer wies sie experimentell nach?**

[( )] Hertz sagte sie voraus, Maxwell wies sie nach.
[(X)] Maxwell sagte sie voraus, Hertz wies sie nach.
[( )] Thomson sagte sie voraus, Faraday wies sie nach.
[( )] Faraday sagte sie voraus, Maxwell wies sie nach.
****************************************
James Clerk Maxwell sagte EM-Wellen um 1864 aus seinen Gleichungen voraus. Heinrich Hertz erzeugte und wies sie 1886–1888 nach.
****************************************


### Merkblatt: Das Wichtigste auf einen Blick

| Thema | Kernaussage |
|---|---|
| Schwingkreis | Energie pendelt zwischen elektrischem Feld ($\frac{1}{2}CU^2$) und magnetischem Feld ($\frac{1}{2}LI^2$) |
| Thomson-Gleichung | $T = 2\pi\sqrt{LC}$, $\quad f = \frac{1}{2\pi\sqrt{LC}}$ |
| Hertzscher Dipol | offener Schwingkreis, Grundschwingung bei $l = \frac{\lambda}{2}$ |
| Entstehung | sich ändernde $\vec E$- und $\vec B$-Felder erzeugen sich gegenseitig (Maxwell) |
| Form | Transversalwelle, $\vec E \perp \vec B \perp \vec c$, $\vec E$ und $\vec B$ in Phase |
| Ausbreitung | $c = \frac{1}{\sqrt{\varepsilon_0\mu_0}} \approx 3 \cdot 10^8\,\frac{\text{m}}{\text{s}}$, $\quad c = \lambda \cdot f$, kein Medium nötig |
| Eigenschaften | Reflexion, Brechung, Beugung, Interferenz, Polarisation, Absorption |
| Spektrum | Radio – Mikrowellen – IR – Licht – UV – Röntgen – Gamma |

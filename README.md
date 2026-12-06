<!--
author:   Physik-Fachbereich
version:  1.1.0
language: de
narrator: Deutsch Female
comment:  Physik Grundkurs Klasse 12 (Brandenburg, Sek II) – Themenfeld Schwingungen und Wellen:
          Entstehung, Form, Ausbreitung und Eigenschaften elektromagnetischer Wellen
          mit Wiederholung des elektromagnetischen Schwingkreises und Ausblick auf das elektromagnetische Spektrum.
-->

# Elektromagnetische Wellen

**Physik – Grundkurs Klasse 12**

> Rundfunk, WLAN, Mobilfunk, sichtbares Licht und Röntgenstrahlung beruhen auf demselben physikalischen Phänomen: elektromagnetischen Wellen.
> Diese Lerneinheit behandelt die Entstehung elektromagnetischer Wellen, ihre Struktur, ihre Ausbreitung sowie ihre charakteristischen Eigenschaften.

**Lernziele** – Nach Bearbeitung dieser Lerneinheit können Sie

1. die Vorgänge im elektromagnetischen Schwingkreis beschreiben und die Thomsonsche Schwingungsgleichung anwenden,
2. den Übergang vom geschlossenen Schwingkreis zum Hertzschen Dipol erläutern,
3. die Entstehung und Ablösung einer elektromagnetischen Welle qualitativ beschreiben,
4. die Struktur einer elektromagnetischen Welle ($\vec E \perp \vec B \perp \vec c$) darstellen,
5. die Ausbreitungsgeschwindigkeit angeben und Berechnungen mit $c = \lambda \cdot f$ durchführen,
6. Reflexion, Brechung, Beugung, Interferenz und Polarisation als Welleneigenschaften nachweisen,
7. das elektromagnetische Spektrum in seine Bereiche gliedern.

**Gliederung**

1. Wiederholung: Der elektromagnetische Schwingkreis
2. Vom geschlossenen zum offenen Schwingkreis – der Hertzsche Dipol
3. Entstehung elektromagnetischer Wellen
4. Form und Struktur einer elektromagnetischen Welle
5. Ausbreitung elektromagnetischer Wellen
6. Eigenschaften elektromagnetischer Wellen
7. Ausblick: Das elektromagnetische Spektrum
8. Abschlusstest


## 1. Wiederholung: Der elektromagnetische Schwingkreis

--{{0}}--
Zu Beginn wird der elektromagnetische Schwingkreis wiederholt. Er bildet die Grundlage für das Verständnis
der Erzeugung elektromagnetischer Wellen.

Ein **elektromagnetischer Schwingkreis** (LC-Schwingkreis) besteht aus einem **Kondensator** der Kapazität $C$ und einer **Spule** der Induktivität $L$.

![Schaltskizze eines LC-Schwingkreises mit Kondensator C, Spule L und Schalter S](img/schwingkreis.svg)

Wird der zuvor aufgeladene Kondensator über die Spule entladen, entsteht eine **elektromagnetische Schwingung**: Ladung, Spannung und Stromstärke ändern sich periodisch.


### Ablauf einer Schwingungsperiode

--{{0}}--
Im Folgenden wird eine vollständige Periode betrachtet. Wesentlich ist, dass die Energie fortlaufend zwischen
dem elektrischen Feld des Kondensators und dem magnetischen Feld der Spule umgewandelt wird.

| Zeitpunkt | Kondensator | Spule | Energie |
|-----------|-------------|-------|---------|
| $t = 0$ | vollständig geladen, $U = U_{max}$ | $I = 0$ | ausschließlich im **elektrischen Feld**: $W_{el} = \frac{1}{2} C U_{max}^2$ |
| $t = \frac{T}{4}$ | entladen, $U = 0$ | $I = I_{max}$ | ausschließlich im **magnetischen Feld**: $W_{mag} = \frac{1}{2} L I_{max}^2$ |
| $t = \frac{T}{2}$ | entgegengesetzt geladen, $U = -U_{max}$ | $I = 0$ | erneut ausschließlich im elektrischen Feld |
| $t = \frac{3T}{4}$ | entladen, $U = 0$ | $I = -I_{max}$ | erneut ausschließlich im magnetischen Feld |
| $t = T$ | Ausgangszustand | $I = 0$ | — |

{{1}}
**Weshalb fließt der Strom weiter, nachdem der Kondensator vollständig entladen ist?**

{{1}}
Ursache ist die **Selbstinduktion** der Spule. Das sich abbauende Magnetfeld induziert eine Spannung, die nach der Lenzschen Regel der Abnahme der Stromstärke entgegenwirkt. Dadurch wird der Stromfluss aufrechterhalten und der Kondensator mit umgekehrter Polung aufgeladen. Die Induktivität der Spule übernimmt damit eine ähnliche Rolle wie die träge Masse beim Federschwinger.

{{2}}
> **Merke:** Spannung $U(t)$ und Stromstärke $I(t)$ sind um eine Viertelperiode ($\frac{T}{4}$, entsprechend $90°$) gegeneinander phasenverschoben.
>
> $$U(t) = U_{max} \cdot \cos(\omega t) \qquad I(t) = -I_{max} \cdot \sin(\omega t)$$


### Analogie zum Federschwinger

| Mechanischer Federschwinger | Elektromagnetischer Schwingkreis |
|---|---|
| Auslenkung $s$ | Ladung $Q$ |
| Geschwindigkeit $v$ | Stromstärke $I$ |
| Masse $m$ (Trägheit) | Induktivität $L$ |
| Federkonstante $D$ | Kehrwert der Kapazität $\frac{1}{C}$ |
| Spannenergie $\frac{1}{2} D s^2$ | elektrische Feldenergie $\frac{1}{2} \frac{Q^2}{C}$ |
| kinetische Energie $\frac{1}{2} m v^2$ | magnetische Feldenergie $\frac{1}{2} L I^2$ |
| $T = 2\pi \sqrt{\frac{m}{D}}$ | $T = 2\pi \sqrt{L \cdot C}$ |

--{{1}}--
Die Gleichung für die Periodendauer des Federschwingers lässt sich unmittelbar übertragen:
Die Masse m entspricht der Induktivität L, die Federkonstante D dem Kehrwert der Kapazität.


### Die Thomsonsche Schwingungsgleichung

Für einen ungedämpften Schwingkreis gilt die **Thomsonsche Schwingungsgleichung** (William Thomson, später Lord Kelvin, 1853):

$$
\boxed{T = 2\pi \sqrt{L \cdot C}} \qquad \text{bzw.} \qquad \boxed{f = \frac{1}{2\pi \sqrt{L \cdot C}}}
$$

mit $[L] = 1\,\text{H}$ (Henry) und $[C] = 1\,\text{F}$ (Farad).

{{1}}
**Folgerungen:**

{{1}}
* Eine Vergrößerung der Kapazität oder der Induktivität führt zu einer **größeren** Periodendauer und damit zu einer **kleineren** Frequenz.
* **Hohe Frequenzen** erfordern **kleine** Werte für $L$ und $C$.

{{2}}
**Beispiel:** $L = 250\,\text{mH}$, $C = 4\,\mu\text{F}$

{{2}}
$$
T = 2\pi \sqrt{0{,}25\,\text{H} \cdot 4 \cdot 10^{-6}\,\text{F}} = 2\pi \cdot 10^{-3}\,\text{s} \approx 6{,}3\,\text{ms}
\quad \Rightarrow \quad f \approx 159\,\text{Hz}
$$


### Interaktiv: Berechnung der Eigenfrequenz

Verändern Sie $L$ und $C$ mithilfe der Schieberegler und beobachten Sie die Auswirkung auf die Eigenfrequenz.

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

**Aufgabe:** Wie muss die Kapazität $C$ verändert werden, damit sich die Eigenfrequenz bei konstanter Induktivität $L$ verdoppelt?

[(X)] $C$ muss auf ein Viertel verringert werden.
[( )] $C$ muss halbiert werden.
[( )] $C$ muss verdoppelt werden.
[( )] $C$ muss vervierfacht werden.
[[?]] Beachten Sie, dass $C$ in der Gleichung unter einer Wurzel steht.
****************************************
Wegen $f \sim \frac{1}{\sqrt{C}}$ muss $\sqrt{C}$ halbiert werden. Die Kapazität ist folglich auf ein Viertel zu verringern.
****************************************


### Gedämpfte und ungedämpfte Schwingung

--{{0}}--
In einem realen Schwingkreis ist stets ein ohmscher Widerstand vorhanden. Ein Teil der Energie wird daher
in thermische Energie umgewandelt, und die Amplitude der Schwingung nimmt ab.

* **Gedämpfte Schwingung:** Der ohmsche Widerstand $R$ der Leitungen und der Spule bewirkt eine Umwandlung elektrischer Energie in thermische Energie. Die Amplitude nimmt exponentiell ab.
* **Ungedämpfte Schwingung:** Die Energieverluste müssen im Takt der Eigenfrequenz ausgeglichen werden. Dies geschieht beispielsweise durch eine **Rückkopplungsschaltung** (Meißner-Schaltung) mit einem Transistor.

![Spannungsverlauf einer gedämpften und einer ungedämpften elektromagnetischen Schwingung](img/daempfung.svg)

**Frage:** Wo befindet sich die Energie des Schwingkreises in dem Moment, in dem die Spannung am Kondensator null ist?

[( )] Die Energie wurde vollständig in thermische Energie umgewandelt.
[(X)] Die Energie ist (nahezu) vollständig im Magnetfeld der Spule gespeichert.
[( )] Die Energie ist im elektrischen Feld des Kondensators gespeichert.
[( )] Im Schwingkreis ist keine Energie mehr vorhanden.
****************************************
Bei $U = 0$ ist die Stromstärke maximal. Die Energie ist im **magnetischen Feld** der Spule gespeichert: $W_{mag} = \frac{1}{2} L I_{max}^2$.
****************************************


## 2. Vom geschlossenen zum offenen Schwingkreis

--{{0}}--
Ein geschlossener Schwingkreis gibt nahezu keine Energie an seine Umgebung ab, da das elektrische Feld auf den Kondensator
und das magnetische Feld auf die Spule beschränkt bleibt. Es ist daher zu klären, wie die Felder in den umgebenden Raum gelangen können.

**Ausgangsproblem:** Im geschlossenen Schwingkreis sind die Felder auf kleine Raumbereiche **beschränkt**:

* das elektrische Feld auf den Raum zwischen den Kondensatorplatten,
* das magnetische Feld auf das Innere der Spule.

Eine Abstrahlung von Energie in den Raum findet praktisch nicht statt. Zudem ist die Frequenz (Hz- bis kHz-Bereich) für eine wirksame Abstrahlung zu gering.

{{1}}
**Lösungsansatz (Heinrich Hertz, 1886):** Der Schwingkreis wird schrittweise geöffnet.

{{1}}
![Schrittweiser Übergang vom geschlossenen Schwingkreis über einen geöffneten Schwingkreis zum Hertzschen Dipol](img/offener_schwingkreis.svg)

{{2}}
* Die Kondensatorplatten werden verkleinert und voneinander entfernt → $C$ nimmt ab.
* Die Spule wird auf eine Windung und schließlich auf ein gerades Leiterstück reduziert → $L$ nimmt ab.
* Gemäß der Thomsonschen Gleichung $f = \frac{1}{2\pi\sqrt{LC}}$ steigt die Frequenz dadurch **stark** an (MHz- bis GHz-Bereich).
* Die Felder sind nicht länger auf kleine Raumbereiche beschränkt, sondern reichen **weit in den Raum** hinein.

{{3}}
> **Merke:** Ein gerader Leiter, in dem eine hochfrequente elektromagnetische Schwingung stattfindet, wird als **Hertzscher Dipol** (Dipolantenne) bezeichnet. Er stellt einen **offenen Schwingkreis** dar.


### Der Hertzsche Dipol

--{{0}}--
Im Dipol führen die Elektronen eine hochfrequente Schwingung aus. An den Enden des Leiters sammelt sich abwechselnd
positive und negative Ladung, während die Stromstärke in der Mitte am größten ist.

Im Dipol schwingen die Leitungselektronen mit hoher Frequenz entlang des Leiters.

* An den **Enden** des Leiters kann kein Strom fließen ($I = 0$). Dort sind Ladung und Spannung maximal.
* In der **Mitte** ist die Stromstärke maximal und die Spannung null.

Entlang des Leiters bilden sich somit **stehende Wellen** von Stromstärke und Spannung aus:

![Strom- und Spannungsverteilung auf einem Lambda-halbe-Dipol mit Knoten und Bäuchen](img/dipol_verteilung.svg)

{{1}}
Die **Grundschwingung** stellt sich ein, wenn die Länge des Dipols einer halben Wellenlänge entspricht:

{{1}}
$$
\boxed{l = \frac{\lambda}{2}} \qquad \Rightarrow \qquad f_0 = \frac{c}{2l}
$$

{{2}}
**Beispiel:** Für UKW-Rundfunk mit $f = 100\,\text{MHz}$ ergibt sich $\lambda = \frac{c}{f} = 3\,\text{m}$. Ein abgestimmter $\frac{\lambda}{2}$-Dipol besitzt demnach eine Länge von **1,5 m**.


### Anregung und Nachweis

**Anregung (Sender):** Der Dipol wird durch **induktive Kopplung** mit einem ungedämpften Hochfrequenz-Schwingkreis angeregt. Stimmen Eigenfrequenz des Dipols und Erregerfrequenz überein, liegt **Resonanz** vor, und der Dipol schwingt mit maximaler Amplitude.

**Nachweis (Empfänger):**

* Ein zweiter Dipol gleicher Länge enthält in seiner Mitte, wo die Stromstärke maximal ist, ein **Glühlämpchen**. Dieses leuchtet auf, sobald der Empfangsdipol angeregt wird.
* Die größte Helligkeit wird erreicht, wenn der Empfangsdipol **parallel** zum Sendedipol ausgerichtet ist.
* Bei **senkrechter** Ausrichtung zum Sendedipol leuchtet das Lämpchen **nicht**. Dies ist ein erster Hinweis auf die **Polarisation** der Strahlung.

{{1}}
**Aufgabe:** Ein Empfangsdipol soll auf einen Sender mit $f = 500\,\text{MHz}$ abgestimmt werden. Welche Länge muss er besitzen?

{{1}}
[( )] 60 cm
[(X)] 30 cm
[( )] 15 cm
[( )] 1,5 m
[[?]] Berechnen Sie zunächst die Wellenlänge $\lambda = \frac{c}{f}$.
****************************************
$\lambda = \frac{3 \cdot 10^8\,\text{m/s}}{5 \cdot 10^8\,\text{Hz}} = 0{,}6\,\text{m}$, folglich $l = \frac{\lambda}{2} = 0{,}3\,\text{m} = 30\,\text{cm}$.
****************************************


## 3. Entstehung elektromagnetischer Wellen

--{{0}}--
Im Mittelpunkt dieses Abschnitts steht die Frage, wie sich ein Feld vom Dipol löst und in den Raum ausbreitet.
James Clerk Maxwell beantwortete diese Frage um 1864 theoretisch; der experimentelle Nachweis gelang Heinrich Hertz mehr als zwei Jahrzehnte später.

### Die Grundidee von Maxwell

James Clerk Maxwell (1831–1879) fasste die Gesetze der Elektrodynamik in vier Gleichungen zusammen. Für die Entstehung elektromagnetischer Wellen sind zwei Aussagen wesentlich:

| | Aussage | Bezeichnung |
|---|---|---|
| **1** | Ein sich **zeitlich änderndes Magnetfeld** erzeugt ein elektrisches Wirbelfeld. | Induktionsgesetz (Faraday) |
| **2** | Ein sich **zeitlich änderndes elektrisches Feld** erzeugt ein magnetisches Wirbelfeld. | Maxwellsche Ergänzung („Verschiebungsstrom“) |

{{1}}
> **Folgerung:** Elektrische und magnetische Felder können sich **wechselseitig erzeugen**, ohne dass Ladungen oder Leiter beteiligt sind. Ein sich änderndes Feld ruft jeweils das andere hervor; auf diese Weise breitet sich die Feldänderung im Raum aus.
>
> Diese sich selbst erhaltende Verkettung von $\vec E$- und $\vec B$-Feld wird als **elektromagnetische Welle** bezeichnet.

{{2}}
![Kreislauf der gegenseitigen Erzeugung von elektrischem und magnetischem Feld](img/maxwell_kreislauf.svg)


### Ablösung der Feldlinien vom Dipol

--{{0}}--
Die folgende Abbildung zeigt das elektrische Feld eines schwingenden Dipols in vier aufeinanderfolgenden Phasen.

Die elektrischen Feldlinien verlaufen vom positiv zum negativ geladenen Ende des Dipols. Ihre Ablösung erfolgt in vier Phasen:

![Ablösung der elektrischen Feldlinien vom Hertzschen Dipol in vier Phasen](img/feldabloesung.svg)

{{1}}
**① Ladungstrennung:** Die Ladungen werden getrennt, und das elektrische Feld breitet sich nach außen aus.

{{2}}
**② Maximale Ladungstrennung:** Das Feld hat sich weit in den Raum ausgedehnt. Da sich Feldänderungen nur mit der endlichen Geschwindigkeit $c$ ausbreiten, werden die äußeren Bereiche des Feldes von nachfolgenden Änderungen erst verzögert erfasst.

{{3}}
**③ Rückfluss der Ladungen:** Die Ladungen bewegen sich zur Mitte des Dipols zurück. Die Feldlinien werden in Dipolnähe eingeschnürt, während sich ihre äußeren Teile weiter nach außen bewegen.

{{4}}
**④ Ablösung:** Die Feldlinien schließen sich zu **geschlossenen Feldlinien** und lösen sich vom Dipol. Zugleich baut sich mit umgekehrter Polung das Feld der nächsten Halbperiode auf.

{{5}}
Das magnetische Feld umgibt den Dipol in Form **konzentrischer Kreise**, wie bei jedem stromdurchflossenen Leiter, und löst sich ebenfalls ab. Es steht **senkrecht** auf den elektrischen Feldlinien.


### Nahfeld und Fernfeld

* **Nahfeld** (Abstand $r \lesssim \lambda$): $\vec E$ und $\vec B$ sind um $90°$ phasenverschoben – analog zu $U$ und $I$ im Schwingkreis. Die Energie pendelt überwiegend zwischen Dipol und Umgebung hin und her.
* **Fernfeld** (Abstand $r \gg \lambda$): $\vec E$ und $\vec B$ schwingen **in Phase**. Die Energie wird dauerhaft abgestrahlt; es liegt die eigentliche elektromagnetische Welle vor.

{{1}}
**Abstrahlcharakteristik:** Ein Dipol strahlt **senkrecht** zu seiner Achse am stärksten ab. In Richtung der Dipolachse erfolgt **keine** Abstrahlung.

{{1}}
![Abstrahlcharakteristik eines Hertzschen Dipols: maximale Abstrahlung senkrecht zur Achse, keine Abstrahlung entlang der Achse](img/abstrahlcharakteristik.svg)

{{2}}
**Frage:** Welche Voraussetzungen müssen für die Entstehung einer elektromagnetischen Welle erfüllt sein? (Mehrfachauswahl)

{{2}}
[[X]] Elektrische bzw. magnetische Felder müssen sich zeitlich ändern.
[[X]] Ladungen müssen beschleunigt bewegt werden (z. B. durch Schwingung).
[[ ]] Es muss ein Medium (z. B. Luft) vorhanden sein.
[[ ]] Es muss ein konstanter Gleichstrom fließen.
****************************************
Elektromagnetische Wellen entstehen durch **beschleunigte Ladungen** bzw. zeitlich **veränderliche Felder**. Ein konstanter Gleichstrom erzeugt lediglich ein statisches Magnetfeld. Ein Medium ist **nicht** erforderlich.
****************************************


## 4. Form und Struktur einer elektromagnetischen Welle

--{{0}}--
Im Folgenden wird die Struktur einer elektromagnetischen Welle im Fernfeld betrachtet. Die Abbildung zeigt eine Momentaufnahme entlang der Ausbreitungsrichtung.

Im Fernfeld eines Dipols lässt sich die Welle als **ebene, harmonische Welle** beschreiben:

![Momentaufnahme einer elektromagnetischen Welle: E-Feld in y-Richtung, B-Feld in z-Richtung, Ausbreitung in x-Richtung](img/em_welle.svg)

> **Merke – Struktur einer elektromagnetischen Welle:**
>
> 1. Eine elektromagnetische Welle ist eine **Transversalwelle**.
> 2. Elektrischer Feldvektor $\vec E$, magnetischer Feldvektor $\vec B$ und Ausbreitungsrichtung $\vec c$ stehen **paarweise senkrecht** aufeinander und bilden ein Rechtssystem.
> 3. $\vec E$ und $\vec B$ schwingen im Fernfeld **in Phase**, d. h. sie erreichen gleichzeitig ihre Maximal- und Nullwerte.
> 4. Für die Beträge gilt: $E = c \cdot B$.


### Mathematische Beschreibung

Für eine Welle, die sich in $x$-Richtung ausbreitet, gilt:

$$
E(x,t) = E_{max} \cdot \sin\left(2\pi \left(\frac{t}{T} - \frac{x}{\lambda}\right)\right)
\qquad
B(x,t) = B_{max} \cdot \sin\left(2\pi \left(\frac{t}{T} - \frac{x}{\lambda}\right)\right)
$$

Dabei bezeichnen:

| Größe | Bedeutung |
|---|---|
| $\lambda$ | Wellenlänge: Abstand zweier benachbarter Punkte gleicher Phase |
| $T$ | Periodendauer der Schwingung (durch den Sender vorgegeben) |
| $f = \frac{1}{T}$ | Frequenz |
| $E_{max}$, $B_{max}$ | Amplituden der Feldstärken |


### Polarisation

Bei der Dipolstrahlung schwingt der Vektor $\vec E$ stets **parallel zur Dipolachse**. Die Welle ist somit **linear polarisiert**.

* Die Ebene, in der $\vec E$ schwingt, wird als **Schwingungsebene** bezeichnet.
* Ein Empfangsdipol wird nur angeregt, wenn er eine Komponente **parallel** zu $\vec E$ aufweist.
* Ein **Metallgitter** aus parallelen Stäben lässt die Welle nur dann passieren, wenn $\vec E$ **senkrecht** zu den Stäben schwingt. Bei paralleler Ausrichtung werden die Elektronen in den Stäben zu Schwingungen angeregt; die Energie der Welle wird absorbiert bzw. reflektiert.

{{1}}
> **Die Polarisierbarkeit ist ein Nachweis für Transversalwellen.** Longitudinalwellen, beispielsweise Schallwellen in Luft, lassen sich nicht polarisieren.

{{2}}
**Frage:** Ein Sender besitzt einen senkrecht stehenden Dipol. Wie ist ein Empfangsdipol auszurichten, um maximalen Empfang zu erzielen?

{{2}}
[(X)] senkrecht (parallel zum Sendedipol)
[( )] waagerecht (senkrecht zum Sendedipol)
[( )] unter einem Winkel von 45°
[( )] Die Ausrichtung ist ohne Bedeutung.
****************************************
$\vec E$ schwingt parallel zur Achse des Sendedipols, also senkrecht. Ein ebenfalls senkrecht ausgerichteter Empfangsdipol wird daher maximal angeregt.
****************************************


## 5. Ausbreitung elektromagnetischer Wellen

### Ausbreitungsgeschwindigkeit

--{{0}}--
Maxwell berechnete aus seinen Gleichungen die Ausbreitungsgeschwindigkeit elektromagnetischer Wellen. Der Wert stimmte mit der
damals bekannten Lichtgeschwindigkeit überein. Maxwell folgerte daraus, dass Licht eine elektromagnetische Welle ist.

Die Ausbreitungsgeschwindigkeit ergibt sich aus zwei Naturkonstanten:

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

* Die **Frequenz** $f$ wird durch den **Sender** festgelegt und bleibt während der Ausbreitung unverändert.
* Die **Wellenlänge** $\lambda$ ergibt sich aus Frequenz und Ausbreitungsgeschwindigkeit.

**In Materie** ist die Ausbreitungsgeschwindigkeit geringer:

$$
c = \frac{c_0}{n} \qquad (n: \text{Brechzahl, z. B. } n_{Glas} \approx 1{,}5)
$$

{{1}}
**Kein Ausbreitungsmedium erforderlich:** Im Gegensatz zu Schall- oder Wasserwellen benötigen elektromagnetische Wellen **keinen Träger**. Sie breiten sich auch im Vakuum aus. Aus diesem Grund erreicht das Sonnenlicht die Erde durch den nahezu leeren Weltraum.

{{2}}
**Aufgabe:** Ein WLAN-Router sendet mit $f = 2{,}4\,\text{GHz}$. Bestimmen Sie die Wellenlänge.

{{2}}
[( )] 1,25 m
[( )] 0,8 cm
[(X)] 12,5 cm
[( )] 72 cm
****************************************
$\lambda = \frac{c}{f} = \frac{3 \cdot 10^8\,\text{m/s}}{2{,}4 \cdot 10^9\,\text{Hz}} = 0{,}125\,\text{m} = 12{,}5\,\text{cm}$
****************************************


### Interaktiv: Berechnung der Wellenlänge

Frequenz $f$ in MHz: <script input="range" input-always-active value="100" min="1" max="10000" step="1" default="100" output="f">@input</script>

Wellenlänge im Vakuum: <script>
let f = @input(`f`) * 1e6;
let lambda = 3e8 / f;
lambda >= 1 ? lambda.toFixed(2) + " m" : (lambda * 100).toFixed(2) + " cm"
</script>

Länge eines abgestimmten λ/2-Dipols: <script>
let f = @input(`f`) * 1e6;
let l = 3e8 / f / 2;
l >= 1 ? l.toFixed(2) + " m" : (l * 100).toFixed(2) + " cm"
</script>


### Energietransport

Elektromagnetische Wellen transportieren **Energie**, jedoch **keine Materie**.

* Die Energie ist zu gleichen Teilen im elektrischen und im magnetischen Feld gespeichert.
* Mit zunehmendem Abstand vom Sender verteilt sich die Energie auf eine immer größere Fläche. Die **Intensität nimmt daher ab**; bei kugelförmiger Ausbreitung gilt $I \sim \frac{1}{r^2}$.

{{1}}
**Anwendungen:** Rundfunk, Mobilfunk, WLAN, Bluetooth, Mikrowellengerät, Radar, GPS, Satellitenkommunikation.


## 6. Eigenschaften elektromagnetischer Wellen

--{{0}}--
Handelt es sich bei der Dipolstrahlung tatsächlich um eine Welle, so muss sie alle typischen Welleneigenschaften aufweisen.
Diesen Nachweis erbrachte Heinrich Hertz in den Jahren 1887 und 1888.

Heinrich Hertz wies 1887/88 nach, dass sich die Strahlung des Dipols in gleicher Weise verhält wie Licht. Im Unterricht werden hierfür üblicherweise **Mikrowellen** ($\lambda \approx 3\,\text{cm}$, $f \approx 10\,\text{GHz}$) verwendet, da ihre Wellenlänge Experimente im Labormaßstab ermöglicht.

**Versuchsaufbau:**

![Versuchsaufbau mit Mikrowellensender, Hornantennen, Empfangsdiode und Messgerät](img/mikrowellen_aufbau.svg)


### Reflexion

* Mikrowellen werden an **Metallplatten** reflektiert.
* Es gilt das **Reflexionsgesetz**: Einfallswinkel und Reflexionswinkel sind gleich ($\alpha = \alpha'$).

{{1}}
**Anwendungen:** Radar, Parabolantennen, Abschirmung im Mikrowellengerät (Metallgitter in der Gerätetür).


### Brechung

* Beim Übergang in ein anderes Medium, beispielsweise in ein Prisma aus Paraffin oder Kunststoff, ändern Mikrowellen ihre Ausbreitungsrichtung.
* Es gilt das **Brechungsgesetz**: $\frac{\sin\alpha}{\sin\beta} = \frac{c_1}{c_2}$.
* Mit einer **Paraffinlinse** lassen sich Mikrowellen bündeln, analog zur Bündelung von Licht durch eine Glaslinse.


### Beugung

* Hinter einem **Spalt** oder an einer **Kante** breiten sich die Wellen auch in den geometrischen Schattenraum aus.
* Die Beugung ist besonders ausgeprägt, wenn die Spaltbreite in der Größenordnung der Wellenlänge liegt.

{{1}}
**Beispiel:** Langwellensender können auch hinter Bergen und Gebäuden empfangen werden, da die Wellen an Hindernissen gebeugt werden. Bei hohen Frequenzen und entsprechend kleinen Wellenlängen ist dieser Effekt nur gering.


### Interferenz und stehende Wellen

**Interferenz am Doppelspalt:** Hinter einem Doppelspalt registriert der Empfänger abwechselnd **Maxima** (konstruktive Interferenz) und **Minima** (destruktive Interferenz).

**Stehende Wellen:** Werden Mikrowellen senkrecht an einer Metallplatte reflektiert, überlagern sich einlaufende und reflektierte Welle zu einer **stehenden Welle**.

![Stehende elektromagnetische Welle vor einer Metallplatte mit Knoten, Bäuchen und dem Knotenabstand Lambda halbe](img/stehende_welle.svg)

{{1}}
> **Bestimmung der Wellenlänge:** Der Abstand zweier benachbarter Knoten (bzw. Bäuche) beträgt $\frac{\lambda}{2}$.
>
> Wird mit der Empfangsdiode beispielsweise ein Knotenabstand von $d = 1{,}5\,\text{cm}$ gemessen, so gilt $\lambda = 2d = 3\,\text{cm}$.
>
> Bei bekannter Frequenz lässt sich daraus mit $c = \lambda \cdot f$ die Ausbreitungsgeschwindigkeit bestimmen. Auf diese Weise zeigte Hertz, dass sich die von ihm erzeugten Wellen mit Lichtgeschwindigkeit ausbreiten.

{{2}}
**Aufgabe:** Bei einer stehenden Mikrowelle wird über **fünf** aufeinanderfolgende Knotenabstände eine Strecke von $7{,}0\,\text{cm}$ gemessen. Die Frequenz beträgt $f = 10{,}7\,\text{GHz}$. Welcher Wert ergibt sich für die Ausbreitungsgeschwindigkeit $c$?

{{2}}
[( )] $1{,}5 \cdot 10^8\,\frac{\text{m}}{\text{s}}$
[(X)] $3{,}0 \cdot 10^8\,\frac{\text{m}}{\text{s}}$
[( )] $7{,}5 \cdot 10^8\,\frac{\text{m}}{\text{s}}$
[( )] $6{,}0 \cdot 10^8\,\frac{\text{m}}{\text{s}}$
[[?]] Ein Knotenabstand entspricht $\frac{\lambda}{2}$.
****************************************
$5 \cdot \frac{\lambda}{2} = 7{,}0\,\text{cm} \Rightarrow \frac{\lambda}{2} = 1{,}4\,\text{cm} \Rightarrow \lambda = 2{,}8\,\text{cm}$

$c = \lambda \cdot f = 0{,}028\,\text{m} \cdot 10{,}7 \cdot 10^9\,\text{Hz} \approx 3{,}0 \cdot 10^8\,\frac{\text{m}}{\text{s}}$
****************************************


### Polarisation und Absorption

**Polarisation:** Zwischen Sender und Empfänger wird ein Metallgitter gedreht:

| Ausrichtung der Gitterstäbe relativ zu $\vec E$ | Beobachtung |
|---|---|
| parallel | kein Empfang (Welle wird absorbiert bzw. reflektiert) |
| senkrecht | maximaler Empfang |
| dazwischen | verminderter Empfang |

**Absorption:** Wasser absorbiert Mikrowellen stark. Die Wassermoleküle sind elektrische Dipole und werden durch das Wechselfeld zu Drehschwingungen angeregt. Die Energie der Welle wird dabei in thermische Energie umgewandelt. Dieses Prinzip nutzt das **Mikrowellengerät** ($f = 2{,}45\,\text{GHz}$).


### Zusammenfassung der Eigenschaften

> **Merke:** Elektromagnetische Wellen zeigen sämtliche typischen Welleneigenschaften:
>
> | Eigenschaft | Nachweis |
> |---|---|
> | Reflexion | Metallplatte, Reflexionsgesetz |
> | Brechung | Paraffinprisma, Brechungsgesetz |
> | Beugung | Spalt, Kante |
> | Interferenz | Doppelspalt, stehende Wellen |
> | Polarisation | Metallgitter, Ausrichtung des Dipols → **Transversalwelle** |
> | Absorption | Wasser, Metall |

**Frage:** Welches Experiment belegt, dass elektromagnetische Wellen **Transversalwellen** sind?

[( )] Reflexion an einer Metallplatte
[( )] Beugung am Spalt
[(X)] Polarisation mit einem Metallgitter
[( )] Interferenz am Doppelspalt
****************************************
Reflexion, Beugung und Interferenz treten bei allen Wellen auf, also auch bei Longitudinalwellen. Polarisierbar sind hingegen ausschließlich **Transversalwellen**.
****************************************


## 7. Ausblick: Das elektromagnetische Spektrum

--{{0}}--
Radiowellen, Mikrowellen, Licht und Röntgenstrahlung sind physikalisch gleichartig: Es handelt sich jeweils um elektromagnetische Wellen.
Sie unterscheiden sich ausschließlich in Frequenz und Wellenlänge und damit in ihrer Entstehung sowie in ihrer Wechselwirkung mit Materie.

Alle elektromagnetischen Wellen sind physikalisch gleichartig und breiten sich im Vakuum mit der Geschwindigkeit $c$ aus. Sie unterscheiden sich lediglich in **Frequenz** und **Wellenlänge**. Die Gesamtheit aller elektromagnetischen Wellen wird als **elektromagnetisches Spektrum** bezeichnet.

![Das elektromagnetische Spektrum von Radiowellen bis Gammastrahlung mit vergrößertem Bereich des sichtbaren Lichts](img/spektrum.svg)

| Bereich | Wellenlänge (ca.) | Frequenz (ca.) | Entstehung | Anwendung / Vorkommen |
|---|---|---|---|---|
| **Radiowellen** | > 1 m | < 300 MHz | Schwingkreise, Antennen | Rundfunk, Funk, MRT |
| **Mikrowellen** | 1 mm – 1 m | 300 MHz – 300 GHz | Klystron, Magnetron, Halbleiteroszillatoren | Mobilfunk, WLAN, Radar, Mikrowellengerät |
| **Infrarot (IR)** | 780 nm – 1 mm | 300 GHz – 385 THz | Molekülschwingungen, warme Körper | Wärmebildkamera, Fernbedienung |
| **sichtbares Licht** | 380 nm – 780 nm | 385 THz – 790 THz | Elektronenübergänge in der Atomhülle | Sehen, Beleuchtung, Laser |
| **Ultraviolett (UV)** | 10 nm – 380 nm | 790 THz – 30 PHz | Elektronenübergänge, Sonnenstrahlung | Desinfektion, Prüfung von Banknoten |
| **Röntgenstrahlung** | 10 pm – 10 nm | $3 \cdot 10^{16}$ – $3 \cdot 10^{19}$ Hz | Abbremsung schneller Elektronen, Übergänge in inneren Atomschalen | Medizin, Materialprüfung |
| **Gammastrahlung** | < 10 pm | > $3 \cdot 10^{19}$ Hz | Atomkerne (radioaktiver Zerfall) | Strahlentherapie, Sterilisation |

{{1}}
> **Das sichtbare Licht** umfasst nur einen sehr kleinen Ausschnitt des Spektrums – von Violett (≈ 380 nm) bis Rot (≈ 780 nm).


### Ausblick: Energie und Wirkung

--{{0}}--
An dieser Stelle zeichnet sich bereits das folgende Themenfeld ab: die Quantenphysik.

Mit zunehmender Frequenz steigt die **Energie**, die die Strahlung bei einer einzelnen Wechselwirkung an Materie übertragen kann. Dies erklärt, weshalb

* UV-Strahlung Sonnenbrand hervorruft, sichtbares Licht hingegen nicht,
* Röntgen- und Gammastrahlung **ionisierend** wirken und daher gesundheitsschädlich sind,
* Radio- und Mikrowellen lediglich eine Erwärmung bewirken.

{{1}}
Dieser Zusammenhang wird im Themenfeld **Quantenphysik** anhand des Photoeffekts genauer untersucht. Max Planck und Albert Einstein formulierten dafür die Beziehung:

{{1}}
$$
E = h \cdot f \qquad (h = 6{,}626 \cdot 10^{-34}\,\text{Js} \text{: Plancksches Wirkungsquantum})
$$

{{2}}
**Frage:** Welche der folgenden Strahlungsarten besitzt die **größte** Wellenlänge?

{{2}}
[( )] UV-Strahlung
[( )] Röntgenstrahlung
[(X)] Infrarotstrahlung
[( )] sichtbares grünes Licht
****************************************
Nach abnehmender Wellenlänge geordnet gilt: Infrarot > sichtbares Licht > UV > Röntgenstrahlung.
****************************************


## 8. Abschlusstest

Überprüfen Sie Ihre Kenntnisse zur gesamten Lerneinheit.

**1. Ein Schwingkreis besitzt die Periodendauer $T$. Wie ändert sich diese, wenn sowohl $L$ als auch $C$ vervierfacht werden?**

[( )] Sie bleibt unverändert.
[( )] Sie verdoppelt sich.
[(X)] Sie vervierfacht sich.
[( )] Sie versechzehnfacht sich.
****************************************
$T' = 2\pi\sqrt{4L \cdot 4C} = 2\pi\sqrt{16\,LC} = 4 \cdot 2\pi\sqrt{LC} = 4T$
****************************************

**2. Weshalb strahlt ein geschlossener Schwingkreis kaum elektromagnetische Wellen ab?** (Mehrfachauswahl)

[[X]] Die Felder sind auf Kondensator und Spule beschränkt.
[[X]] Die Frequenz ist zu gering.
[[ ]] Im geschlossenen Schwingkreis tritt kein Magnetfeld auf.
[[ ]] Elektromagnetische Wellen benötigen ein Ausbreitungsmedium.
****************************************
Im geschlossenen Schwingkreis sind die Felder räumlich begrenzt. Zudem sind $L$ und $C$ groß, sodass die Frequenz gering ist. Erst im offenen Schwingkreis (Dipol) reichen die Felder weit in den Raum, und die Frequenz ist hinreichend hoch.
****************************************

**3. An welcher Stelle befindet sich beim $\frac{\lambda}{2}$-Dipol in Grundschwingung der Strombauch?**

[( )] an beiden Enden
[(X)] in der Mitte
[( )] bei einem Viertel der Dipollänge
[( )] Die Stromstärke ist entlang des Dipols konstant.
****************************************
An den Enden kann kein Strom fließen (Stromknoten). In der Mitte ist die Stromstärke maximal (Strombauch). Aus diesem Grund befindet sich das Glühlämpchen des Empfangsdipols an dieser Stelle.
****************************************

**4. Welche Aussagen über eine elektromagnetische Welle im Fernfeld sind zutreffend?** (Mehrfachauswahl)

[[X]] $\vec E$ und $\vec B$ stehen senkrecht aufeinander.
[[X]] $\vec E$ und $\vec B$ schwingen in Phase.
[[ ]] $\vec E$ schwingt parallel zur Ausbreitungsrichtung.
[[X]] Es handelt sich um eine Transversalwelle.
[[ ]] Sie benötigt Luft als Ausbreitungsmedium.
****************************************
Im Fernfeld gilt: $\vec E \perp \vec B \perp \vec c$; $\vec E$ und $\vec B$ schwingen in Phase; es handelt sich um eine Transversalwelle, die kein Ausbreitungsmedium benötigt.
****************************************

**5. Ein Rundfunksender strahlt mit der Wellenlänge $\lambda = 3{,}4\,\text{m}$. Welche Frequenz besitzt er?**

[( )] 10,2 MHz
[(X)] 88,2 MHz
[( )] 102 MHz
[( )] 1,13 GHz
****************************************
$f = \frac{c}{\lambda} = \frac{3 \cdot 10^8\,\text{m/s}}{3{,}4\,\text{m}} \approx 8{,}82 \cdot 10^7\,\text{Hz} = 88{,}2\,\text{MHz}$
****************************************

**6. Welche Aussage über das elektromagnetische Spektrum ist falsch?**

[( )] Alle elektromagnetischen Wellen breiten sich im Vakuum mit derselben Geschwindigkeit aus.
[(X)] Röntgenstrahlung besitzt eine größere Wellenlänge als Mikrowellen.
[( )] Sichtbares Licht liegt im Spektrum zwischen Infrarot und Ultraviolett.
[( )] Mit zunehmender Frequenz nimmt die Wellenlänge ab.
****************************************
Röntgenstrahlung besitzt eine **wesentlich kleinere** Wellenlänge (Pikometer- bis Nanometerbereich) als Mikrowellen (Millimeter- bis Meterbereich).
****************************************

**7. Wer sagte elektromagnetische Wellen theoretisch voraus, und wer wies sie experimentell nach?**

[( )] Hertz sagte sie voraus, Maxwell wies sie nach.
[(X)] Maxwell sagte sie voraus, Hertz wies sie nach.
[( )] Thomson sagte sie voraus, Faraday wies sie nach.
[( )] Faraday sagte sie voraus, Maxwell wies sie nach.
****************************************
James Clerk Maxwell sagte elektromagnetische Wellen um 1864 auf Grundlage seiner Gleichungen voraus. Heinrich Hertz erzeugte und wies sie in den Jahren 1886 bis 1888 experimentell nach.
****************************************


### Übersicht: Die wichtigsten Ergebnisse

| Thema | Kernaussage |
|---|---|
| Schwingkreis | Die Energie wird periodisch zwischen elektrischem Feld ($\frac{1}{2}CU^2$) und magnetischem Feld ($\frac{1}{2}LI^2$) umgewandelt. |
| Thomsonsche Gleichung | $T = 2\pi\sqrt{LC}$, $\quad f = \frac{1}{2\pi\sqrt{LC}}$ |
| Hertzscher Dipol | offener Schwingkreis; Grundschwingung bei $l = \frac{\lambda}{2}$ |
| Entstehung | Zeitlich veränderliche $\vec E$- und $\vec B$-Felder erzeugen sich wechselseitig (Maxwell). |
| Struktur | Transversalwelle; $\vec E \perp \vec B \perp \vec c$; $\vec E$ und $\vec B$ in Phase |
| Ausbreitung | $c = \frac{1}{\sqrt{\varepsilon_0\mu_0}} \approx 3 \cdot 10^8\,\frac{\text{m}}{\text{s}}$; $\quad c = \lambda \cdot f$; kein Medium erforderlich |
| Eigenschaften | Reflexion, Brechung, Beugung, Interferenz, Polarisation, Absorption |
| Spektrum | Radiowellen – Mikrowellen – Infrarot – sichtbares Licht – UV – Röntgen – Gamma |

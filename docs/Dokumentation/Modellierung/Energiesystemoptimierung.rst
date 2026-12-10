~~~~~~~~~~~~~~~~~~~~~~~~
Energiesystemoptimierung
~~~~~~~~~~~~~~~~~~~~~~~~

Um eine Wärmelast mithilfe verschiedener Versorgungsanlagen zu jeder Zeit aus
Sicht eines wirtschaftlich handelnden Akteurs bestmöglich zu decken, können
Auslegung und Einsatz der verfügbaren Anlagen hinsichtlich der Kosten und
Erlöse optimiert werden. Dazu nutzt das OWP-Tool gemischt-ganzzahlige lineare
Optimierung (engl. *Mixed Integer Linear Programming*, MILP) unter der Annahme
vollständiger Voraussicht (engl. *perfect foresight*). Das heißt, alle
Zeitreihen, wie Wärmebedarf und Energiepreise, sind über den gesamten
Betrachtungszeitraum im Voraus bekannt.

Lösungsverfahren
================

Das Energiesystem wird mit *oemof.solph* modelliert (siehe :doc:`solph`). Um
das System in ein abstraktes mathematisches Modell zu überführen, nutzt *solph*
intern das Open-Source-Python-Paket *Pyomo* :cite:p:`Hart2017`. Sobald die
mathematische Formulierung des Problems feststeht, wird es von einem externen
Solver gelöst. Im OWP-Tool stehen dafür der Open-Source-Solver *HiGHS*
:cite:p:`Huangfu2018`, der ebenfalls frei verfügbare Solver *SCIP*
:cite:p:`Bolusani2024` sowie der proprietäre Solver *Gurobi*
:cite:p:`Gurobi2024` zur Auswahl. *Gurobi* ist in der Regel deutlich schneller
und für akademische Zwecke kostenfrei lizenzierbar.

Zielfunktion
============

Bei MILP wird eine lineare Zielfunktion unter Einhaltung von Nebenbedingungen,
sogenannten Constraints, minimiert. Die Zielfunktion in Gleichung
:eq:`objective` bildet die Wirtschaftlichkeit des Wärmeversorgungssystems ab.
Sie besteht aus den in jedem Zeitschritt :math:`t` auftretenden variablen
Betriebskosten :math:`C_{op,var,a}` aller im System betrachteten Anlagen
:math:`a`, abzüglich der Erlöse :math:`R`. Wenn darüber hinaus die Kapazitäten
einer bestimmten Untermenge von Anlagen :math:`b` zu dimensionieren sind,
werden zusätzlich deren Investitionsannuitäten :math:`C_{ann,b}` und fixe
Betriebskosten :math:`C_{op,fix,b}` berücksichtigt.

.. math::
   :label: objective

   \min \left[ \sum_t \sum_a C_{op,var,a}(t) + \sum_b \left( C_{ann,b} + C_{op,fix,b} \right) - \sum_t R(t) \right]

Alle Kosten und Erlöse sind abhängige Variablen des Optimierungsproblems und
ergeben sich aus dessen Nebenbedingungen. Bei der Auslegungsoptimierung wird
die optimale Zusammensetzung der Versorgungsanlagen ermittelt. Die
Entscheidungsvariablen sind hier die Kapazitäten der Anlagen, die innerhalb
vorgegebener minimaler und maximaler Kapazitäten liegen müssen. Bei der
Einsatzoptimierung sind die Entscheidungsvariablen dagegen die Wärmeströme in
jedem Zeitschritt, die zur Deckung des Wärmebedarfs nötig sind. Bei der
kombinierten Auslegungs- und Einsatzoptimierung werden die Wärmeströme jeder
Anlage folglich durch ihre jeweilige Kapazität begrenzt.

Investitions- und Fixkosten
---------------------------

Um einmalige Investitionen mit jährlich wiederkehrenden Kosten vergleichbar zu
machen, werden die Investitionskosten :math:`C_{inv,b}` mit dem
Annuitätenfaktor multipliziert, also dem Kehrwert des
Barwertsummenfaktors (siehe Gleichung :eq:`inv_annuities`). Dabei werden die
Nutzungsdauer :math:`n` und ein fester Kapitalzins :math:`i` berücksichtigt,
die im OWP-Tool für alle Anlagen einheitlich vorgegeben werden.

.. math::
   :label: inv_annuities

   C_{ann,b} = C_{inv,b} \cdot \frac{i \cdot (1+i)^n}{(1+i)^n - 1}

Die Investitionskosten :math:`C_{inv,b}` und die fixen Betriebskosten
:math:`C_{op,fix,b}` sind zeitunabhängig und proportional zur
anlagenspezifischen Bezugsgröße :math:`X_b` (siehe Gleichungen
:eq:`cost_inv` und :eq:`cost_fix`). Je nach Anlagentyp ist dies die
installierte thermische Leistung der Wärmeerzeuger, die Kollektorfläche der
Solarthermie oder die Speicherkapazität der Wärmespeicher. Die Faktoren
:math:`c_{inv,b}` und :math:`c_{op,fix,b}` sind die spezifischen
Investitionskosten bzw. fixen Betriebskosten. Eine Investitionskostenförderung
wird über den relativen Förderanteil :math:`f_{inv,b}` berücksichtigt.

.. math::
   :label: cost_inv

   C_{inv,b} = c_{inv,b} \cdot X_b \cdot \left( 1 - f_{inv,b} \right)

.. math::
   :label: cost_fix

   C_{op,fix,b} = c_{op,fix,b} \cdot X_b

Die verwendeten Bezugsgrößen und Kostenansätze aller Anlagen sind in
:doc:`/Dokumentation/Datengrundlage` dokumentiert.

Variable Betriebskosten
-----------------------

Neben den zeitunabhängigen Kosten enthält das Optimierungsproblem
zeitabhängige Terme, die in jedem Zeitschritt :math:`t` des
Betrachtungszeitraums ausgewertet werden. Die Energiemenge :math:`E(t)` eines
Flows ergibt sich aus dem Energiestrom :math:`\dot E(t)` und der Dauer des
Zeitschritts :math:`\Delta t` (siehe Gleichung :eq:`energy_conversion`). Im
OWP-Tool beträgt :math:`\Delta t` eine Stunde.

.. math::
   :label: energy_conversion

   E(t) = \dot E(t) \cdot \Delta t

Die variablen Betriebskosten :math:`C_{op,var,a}` hängen vom Betrieb der
jeweiligen Anlage ab und sind in Gleichung :eq:`cost_var` verallgemeinert
dargestellt. Sie setzen sich aus zwei Anteilen zusammen:

* **Energieträgerkosten:** Für den Bezug von Strom oder Erdgas fallen Kosten
  an, die proportional zur eingesetzten Energie :math:`E_{in,a}(t)` und zum
  zugehörigen spezifischen Energieträgerpreis :math:`c_{in,a}(t)` sind.
* **Anlagenspezifische variable Betriebskosten:** Diese beziehen sich je nach
  Anlage auf die eingesetzte Energie :math:`E_{in,a}(t)` oder auf die
  abgegebene Energie :math:`E_{out,a}(t)`. Eine Betriebskostenförderung wird
  über den relativen Förderanteil :math:`f_{op,a}` berücksichtigt.

.. math::
   :label: cost_var

   C_{op,var,a}(t) = E_{in,a}(t) \cdot c_{in,a}(t) + \left( E_{in,a}(t) \cdot c_{op,var,in,a} + E_{out,a}(t) \cdot c_{op,var,out,a} \right) \cdot \left( 1 - f_{op,a} \right)

Im OWP-Tool setzen sich die Energieträgerpreise wie folgt zusammen:

* **Erdgas:** Gaspreis zuzüglich CO₂-Preis multipliziert mit dem
  Emissionsfaktor von Erdgas. Für Gaskessel kommt die Energiesteuer hinzu.
* **Strom aus dem Netz:** Spotmarktpreis zuzüglich der Strompreisbestandteile
  für den Netzbezug.
* **Strom aus eigenen KWK-Anlagen:** Wird er von Wärmepumpen oder
  Elektrodenheizkesseln genutzt, fallen nur die Strompreisbestandteile für die
  Eigennutzung an.

Erlöse
------

Die Erlöse :math:`R` sind nicht direkt einzelnen Anlagen zugeordnet. Sie
werden für jeden Zeitschritt :math:`t` berechnet (siehe Gleichung
:eq:`revenue`). Die Wärmelieferung erzielt Erlöse aus dem Wärmebedarf
:math:`E_{dem}(t)` und dem Wärmepreis :math:`r_{dem}`. Da der Wärmebedarf
vorgegeben ist und sich während der Optimierung nicht ändert, ist dieser Anteil
konstant in Bezug auf die Entscheidungsvariablen. Zusätzlich können
KWK-Anlagen Erlöse erzielen, indem sie Strom :math:`E_{el,chp}(t)` am
Spotmarkt verkaufen. Der Erlös :math:`r_{elm}(t)` setzt sich aus dem
Spotmarktpreis und den vermiedenen Netznutzungsentgelten zusammen.

.. math::
   :label: revenue

   R(t) = E_{dem}(t) \cdot r_{dem} + E_{el,chp}(t) \cdot r_{elm}(t)

Förderungen, etwa der KWK-Zuschlag oder die Bundesförderung für effiziente
Wärmenetze (BEW), werden nicht als eigene Erlösterme abgebildet. Je nach
Fördermechanismus mindern sie stattdessen die Investitions- oder
Betriebskosten über die Förderanteile :math:`f_{inv,b}` und :math:`f_{op,a}`.

Wärmebilanz
===========

Die wohl wichtigste und somit zentrale Nebenbedingung ist die Deckung des 
Wärmebedarfs :math:`\dot Q_{dem}`, die zu jedem Zeitpunkt gewährleistet sein 
muss. Diese wird durch die Wärmebilanz in Gleichung :eq:`energy_balance` 
sichergestellt. Der Wärmebedarf muss durch alle Wärmeerzeuger :math:`u` 
gedeckt werden, unter Berücksichtigung der Beladung :math:`\dot Q_{in,tes}`
und Entladung :math:`\dot Q_{out,tes}` der thermischen Speicher.

.. math::
   :label: energy_balance

   \dot Q_{dem}(t) = \sum_u \dot Q_u(t) + \sum_{tes} \left( \dot Q_{out,tes}(t) - \dot Q_{in,tes}(t) \right)

Modellierung der Anlagen
========================

Zur Abbildung der einzelnen Anlagen nutzt das OWP-Tool die vordefinierten
Komponenten von *solph* (siehe :doc:`solph`). Alle Anlagen werden linear
abgebildet, d. h. mit konstanten Wirkungsgraden bzw. Leistungszahlen, die
weder von der Auslastung noch von Temperaturen abhängen.

Teillastgrenzen
---------------

Wärmepumpen, KWK-Anlagen, Gas- und Elektrodenheizkessel können nur innerhalb
einer relativen minimalen und maximalen Auslastung betrieben werden oder
müssen ganz abgeschaltet sein. Dazu wird für jede dieser Anlagen :math:`a` und
jeden Zeitschritt eine binäre Variable :math:`Y_a(t)` eingeführt. Sie nimmt
den Wert eins an, wenn die Anlage in Betrieb ist, und null, wenn sie
abgeschaltet ist. Die Wärmeleistung :math:`\dot Q_a` wird dann durch die
Gleichungen :eq:`Q_max` und :eq:`Q_min` begrenzt, wobei :math:`\dot Q_{N,a}`
die Nennwärmeleistung und :math:`q_{max,a}` bzw. :math:`q_{min,a}` die
relative maximale bzw. minimale Auslastung sind.

.. math::
   :label: Q_max

   \dot Q_a(t) \leq q_{max,a} \cdot \dot Q_{N,a} \cdot Y_a(t)

.. math::
   :label: Q_min

   \dot Q_a(t) \geq q_{min,a} \cdot \dot Q_{N,a} \cdot Y_a(t)

Durch diese binären Variablen wird das Optimierungsproblem gemischt-ganzzahlig.
Wird die Nennwärmeleistung im Rahmen der Auslegung optimiert, ist
:math:`\dot Q_{N,a}` selbst eine Entscheidungsvariable. Das Produkt aus
Nennwärmeleistung und Binärvariable linearisiert *solph* in diesem Fall intern.

Wärmepumpe
----------

Wärmepumpen werden mit einem *solph*-``Converter`` mit einem Eingang (Strom)
und einem Ausgang (Wärme) abgebildet. Zwischen der aufgenommenen elektrischen
Leistung :math:`P_{el,hp}` und der bereitgestellten Wärmeleistung
:math:`\dot Q_{hp}` wird ein proportionaler Zusammenhang mit einer konstanten
Leistungszahl :math:`COP_{hp}` angenommen (siehe Gleichung
:eq:`converter_hp`). Der Betrieb ist zusätzlich durch die Teillastgrenzen in
den Gleichungen :eq:`Q_max` und :eq:`Q_min` beschränkt.

.. math::
   :label: converter_hp

   \dot Q_{hp}(t) = COP_{hp} \cdot P_{el,hp}(t)

Die Leistungszahl ist über den gesamten Betrachtungszeitraum gleich.
Weder die Abhängigkeit von den Temperaturen der Wärmequelle und des
Wärmenetzes noch ein veränderter Wirkungsgrad im Teillastbetrieb werden
abgebildet.

Kraft-Wärme-Kopplung
--------------------

In KWK-Anlagen werden Strom und Wärme gleichzeitig erzeugt. Trotz ihres
vergleichsweise komplexen Aufbaus werden sowohl das Gas- und Dampfkraftwerk
(GuD) als auch das Blockheizkraftwerk (BHKW) linear mit einem *solph*-``Converter``
mit einem Eingang (Erdgas) und zwei Ausgängen (Strom und Wärme) abgebildet.
Zwischen dem zugeführten Brennstoffenergiestrom :math:`\dot H_{in,chp}` und
der bereitgestellten Wärmeleistung :math:`\dot Q_{chp}` bzw. der erzeugten
elektrischen Leistung :math:`P_{chp}` wird jeweils ein proportionaler
Zusammenhang mit dem thermischen Wirkungsgrad :math:`\eta_{th,chp}` bzw. dem
elektrischen Wirkungsgrad :math:`\eta_{el,chp}` angenommen (siehe Gleichungen
:eq:`converter_chp_th` und :eq:`converter_chp_el`). Die Teillastgrenzen aus
den Gleichungen :eq:`Q_max` und :eq:`Q_min` beziehen sich auf die
Wärmeleistung.

.. math::
   :label: converter_chp_th

   \dot Q_{chp}(t) = \eta_{th,chp} \cdot \dot H_{in,chp}(t)

.. math::
   :label: converter_chp_el

   P_{chp}(t) = \eta_{el,chp} \cdot \dot H_{in,chp}(t)

Strom und Wärme werden damit in einem festen Verhältnis erzeugt. Der Strom
wird entweder am Spotmarkt verkauft oder von Wärmepumpen und
Elektrodenheizkesseln im System genutzt.

Gas- und Elektrodenheizkessel
-----------------------------

Gas- und Elektrodenheizkessel sind technisch deutlich einfacher als die zuvor
beschriebenen Wärmeerzeuger. Sie werden mit einem *solph*-``Converter`` mit
einem Eingang und einem Ausgang abgebildet. Zwischen dem zugeführten
Energiestrom, also dem Brennstoffenergiestrom :math:`\dot H_{in,gb}` bzw. der
elektrischen Leistung :math:`P_{el,eb}`, und der bereitgestellten
Wärmeleistung wird ein proportionaler Zusammenhang mit einem konstanten
Wirkungsgrad angenommen (siehe Gleichungen :eq:`converter_gb` und
:eq:`converter_eb`). Auch hier gelten die Teillastgrenzen aus den Gleichungen
:eq:`Q_max` und :eq:`Q_min`.

.. math::
   :label: converter_gb

   \dot Q_{gb}(t) = \eta_{gb} \cdot \dot H_{in,gb}(t)

.. math::
   :label: converter_eb

   \dot Q_{eb}(t) = \eta_{eb} \cdot P_{el,eb}(t)

Solarthermie
------------

Die Solarthermie wird als *solph*-``Source`` abgebildet, die Wärme direkt in
das Wärmenetz einspeist. Grundlage ist eine vorab berechnete Zeitreihe der
flächenspezifischen solaren Einstrahlung :math:`G_{irr}` für den gewählten
Standort (Schleswig, Chemnitz oder Stuttgart, siehe
:doc:`/Dokumentation/Datengrundlage`). Die bereitgestellte Wärmeleistung
:math:`\dot Q_{sol}` ergibt sich aus der Einstrahlung, der Kollektorfläche
:math:`A_{col}` und dem konstanten Kollektorwirkungsgrad :math:`\eta_{col}`
(siehe Gleichung :eq:`solar_thermal_heat`).

.. math::
   :label: solar_thermal_heat

   \dot Q_{sol}(t) = G_{irr}(t) \cdot A_{col} \cdot \eta_{col}

Die Wärmeleistung ist fest vorgegeben. Die gesamte solar bereitgestellte Wärme
muss also im System genutzt oder eingespeichert werden. Ein Abregeln ist nicht
möglich.

Externe Wärmequelle
-------------------

Eine externe Wärmequelle, etwa industrielle Abwärme, wird ebenfalls als
*solph*-``Source`` abgebildet, die Wärme direkt in das Wärmenetz einspeist. Die
Wärmeleistung :math:`\dot Q_{exhs}` ist durch die Nennleistung
:math:`\dot Q_{N,exhs}` begrenzt (siehe Gleichung :eq:`exhs_max`). Optional
kann vorgegeben werden, dass die Wärmequelle in jedem Zeitschritt mit voller
Nennleistung einspeist.

.. math::
   :label: exhs_max

   0 \leq \dot Q_{exhs}(t) \leq \dot Q_{N,exhs}

Thermischer Speicher
--------------------

Thermische Speicher werden mit der *solph*-Komponente ``GenericStorage``
abgebildet. In jedem Zeitschritt kann der Speicher mit einem Wärmestrom
:math:`\dot Q_{in,tes}` beladen oder mit einem Wärmestrom
:math:`\dot Q_{out,tes}` entladen werden, wodurch sich der Speicherfüllstand
:math:`Q_{tes}` erhöht bzw. verringert. Wärmeverluste an die Umgebung werden
über eine relative Verlustrate :math:`\lambda_{tes}` abgebildet, die sich auf
den Speicherfüllstand bezieht. Der Speicherfüllstand in jedem Zeitschritt
ergibt sich damit nach Gleichung :eq:`status_tes`. Be- und Entladung erfolgen
verlustfrei.

.. math::
   :label: status_tes

   Q_{tes}(t) = Q_{tes}(t-1) \cdot \left( 1 - \lambda_{tes} \right) + \left( \dot Q_{in,tes}(t) - \dot Q_{out,tes}(t) \right) \cdot \Delta t

Der Speicherfüllstand ist durch die Speicherkapazität :math:`Q_{N,tes}`
begrenzt. Die maximale Be- und Entladeleistung ergibt sich aus der
Speicherkapazität und dem jeweils vorgegebenen Verhältnis :math:`k_{in,tes}`
bzw. :math:`k_{out,tes}` (siehe Gleichungen :eq:`Q_tes_max` bis
:eq:`Q_out_max_tes`). Anders als bei den Wärmeerzeugern gibt es keine
Mindestleistung und damit auch keine binäre Variable.

.. math::
   :label: Q_tes_max

   0 \leq Q_{tes}(t) \leq Q_{N,tes}

.. math::
   :label: Q_in_max_tes

   0 \leq \dot Q_{in,tes}(t) \leq k_{in,tes} \cdot Q_{N,tes}

.. math::
   :label: Q_out_max_tes

   0 \leq \dot Q_{out,tes}(t) \leq k_{out,tes} \cdot Q_{N,tes}

Der Speicherfüllstand zu Beginn des Betrachtungszeitraums wird relativ zur
Speicherkapazität vorgegeben. Optional kann zusätzlich gefordert werden, dass
der Speicherfüllstand am Ende des Betrachtungszeitraums dem Anfangswert
entspricht.

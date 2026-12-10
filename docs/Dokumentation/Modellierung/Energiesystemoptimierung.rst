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

Die Annuitäten und Fixkosten der nicht zu dimensionierenden Anlagen gehen
nicht in die Zielfunktion ein, da sie von den Entscheidungsvariablen
unabhängig sind. Sie werden aber in der nachgelagerten
Wirtschaftlichkeitsbetrachtung berücksichtigt.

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
===========================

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
=======================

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
======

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

Eine zentrale Nebenbedingung ist die Deckung des Wärmebedarfs
:math:`\dot Q_{dem}` zu jedem Zeitpunkt. Diese wird durch die Wärmebilanz in
Gleichung :eq:`energy_balance` sichergestellt. Der Wärmebedarf muss durch alle
Wärmeerzeuger :math:`u` gedeckt werden, unter Berücksichtigung der Beladung
:math:`\dot Q_{in,tes}` und Entladung :math:`\dot Q_{out,tes}` der
thermischen Speicher.

.. math::
   :label: energy_balance

   \dot Q_{dem}(t) = \sum_u \dot Q_u(t) + \sum_{tes} \left( \dot Q_{out,tes}(t) - \dot Q_{in,tes}(t) \right)

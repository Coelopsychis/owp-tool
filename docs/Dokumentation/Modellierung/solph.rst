-----------
oemof.solph
-----------

Das OWP-Tool basiert auf dem in Python programmierten Open-Source-Paket
`oemof.solph <https://github.com/oemof/oemof-solph>`_ oder auch *solph*
:cite:p:`oemof2026`, das Teil des Open Energy Modelling Framework (*oemof*)
:cite:p:`Hilpert2018` ist. Mit *solph* wird das zu untersuchende
Wärmeversorgungssystem zunächst als Energiesystem beschrieben. Daraus erzeugt
*solph* automatisch ein mathematisches Optimierungsproblem, das anschließend
von einem Solver gelöst wird. Wie dieses Optimierungsproblem aufgebaut ist,
beschreibt der Abschnitt :doc:`Energiesystemoptimierung`. Eine ausführliche
Beschreibung aller Komponenten und ihrer Parameter bietet die
`Dokumentation von oemof.solph <https://oemof-solph.readthedocs.io/en/stable/>`_.

Grundlage bildet eine graphenbasierte Repräsentation von Energiesystemen, in
der Knoten über gerichtete Kanten miteinander verbunden sind. Knoten sind etwa
Busse, die mehrere ein- und ausströmende Flows (Flüsse) verbinden, oder
Komponenten, die Flows bereitstellen, aufnehmen, umwandeln oder speichern.
Diese Flows bzw. Kanten repräsentieren Energie- und Stoffflüsse, wie etwa
elektrische Leistungen oder Wärmeströme. Neben diesen Elementen enthält das
Energiesystem einen Zeitindex, der den Betrachtungszeitraum des Modells
festlegt.

.. figure:: /_static/images/dokumentation/graph_energiesystem.svg
   :alt: Graphenbasierte Darstellung eines beispielhaften Energiesystems mit Bussen, Komponenten und gerichteten Flows.
   :width: 100%
   :align: center

   Graphenbasierte Repräsentation eines beispielhaften Energiesystems in *oemof.solph*.

**Flows**

Flows verbinden Komponenten mit Bussen und bilden die Energieströme zwischen
ihnen ab. Der Wert eines Flows in jedem Zeitschritt ist eine
Entscheidungsvariable des Optimierungsproblems. Zusätzlich können einem Flow
Eigenschaften zugewiesen werden, etwa eine Nennleistung, minimale und maximale
Auslastungen, variable Kosten oder Erlöse sowie Investitionsparameter, wenn die
Leistung im Rahmen der Auslegung optimiert werden soll.

**Busse**

Busse repräsentieren Energieträger wie Strom, Wärme oder Erdgas. Sie stellen
eine Energiebilanz sicher. In jedem Zeitschritt muss die Summe aller
zufließenden Flows der Summe aller abfließenden Flows entsprechen. Im OWP-Tool
gibt es einen Wärme-, einen Strom- und einen Gasbus. Ein zusätzlicher interner
Bus nimmt den Strom der KWK-Anlagen auf, der entweder am Spotmarkt verkauft
oder von Wärmepumpen und Elektrodenheizkesseln genutzt werden kann.

**Komponenten**

Komponenten stellen Flows bereit, nehmen sie auf, wandeln sie um oder
speichern sie. Die Anlagen und Märkte des OWP-Tools werden dabei folgenden
Komponententypen von *solph* zugeordnet:

``Source``
   Bereitstellung von Energie ohne Eingangsflow, z. B. Gas- und Strombezug aus
   dem Netz, Solarthermie oder eine externe Wärmequelle.

``Sink``
   Aufnahme von Energie ohne Ausgangsflow, z. B. der Wärmebedarf oder der
   Stromverkauf am Spotmarkt.

``Converter``
   Umwandlung eines oder mehrerer Eingangsflows in einen oder mehrere
   Ausgangsflows, z. B. Wärmepumpen, Gaskessel, Elektrodenheizkessel sowie die
   KWK-Anlagen BHKW und GuD.

``GenericStorage``
   Zeitliche Verschiebung von Energie, z. B. thermische Speicher.

Darüber hinaus können in *solph* eigene Komponenten implementiert werden.

**Zeitindex**

Die Modellzeit wird durch die Anzahl der Intervalle und deren Länge definiert.
In *solph* muss die Länge der einzelnen Intervalle nicht gleich sein. Das
OWP-Tool verwendet eine stündliche Auflösung, deren Länge sich aus den
Zeitreihen der Eingangsdaten ergibt.

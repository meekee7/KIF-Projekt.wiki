     WHILE (Graph hat Knoten ohne Linien)

           IF (Graph hat Antennen)

              Ernenne Antennenknoten zu Endpunkten

           ELSE

              Ernenne einige freie Nachbarn von unfreien Knoten zu Endpunkten von neuen Linien

           Verlängere sofort zum unfreien Nachbarn

           Entwickle alle Linien einen Knoten weiter

           IF (Zwei Endpunkte mit höchstens ein Knoten Abstand beieinander)

                Vereinige beide Linien

      WHILE Es werden Haltestellen zu Linien hinzugefügt

           Finde Knoten, welche nur eine Endhaltestelle haben (und damit nur eine Linie)

           Verlängere die Linie um einen Knoten

      WHILE Liniennetz hat mehr als eine Zusammenhangskomponente

           Wähle die zwei kleinsten Komponenten

           Wähle aus beiden Komponenten je eine Linie

           Wähle für beide Linien je eine Endhaltestelle

           Berechne kürzesten Pfad zwischen beiden Haltestellen

           Füge neue Linie auf dem Pfad hinzu
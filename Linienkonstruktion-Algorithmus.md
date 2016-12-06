     PHASE 1: Linien erstellen

     WHILE (Graph hat Knoten ohne Linien)

          IF (Graph hat freie Blätter)

              Ernenne frei Blätter zu Endpunkten neuer Linien

         ELSE

              Ernenne einige freie Nachbarn von unfreien Knoten zu Endpunkten

              Verlängere sofort zum unfreien Nachbarn

         Expandiere alle Linien einen Knoten weiter

         WHILE (Vereinigung möglich)

              IF (Zwei Endpunkte mit mit Abstand <= 2 Knoten beieinander)

                  Vereinige beide Linien




      PHASE 2: Expandieren

      WHILE (Es werden Knoten zu Linien hinzugefügt)

           Finde Knoten, welche nur eine Endhaltestelle haben (und damit nur eine Linie)

           Verlängere die Linie um einen Knoten




      PHASE 3: Vereinigen

      WHILE (Vereinigung möglich)

         IF (Zwei Endpunkte mit mit Abstand <= 2 Knoten beieinander)

              Vereinige beide Linien

      


      PHASE 4: Zusammenhang herstellen

      WHILE Liniennetz hat mehr als eine Zusammenhangskomponente

           Wähle die zwei kleinsten Komponenten

           Wähle aus beiden Komponenten je eine Linie

           Wähle für beide Linien je eine Endhaltestelle

           Berechne kürzesten Pfad zwischen beiden Haltestellen

           Füge neue Linie auf dem Pfad hinzu
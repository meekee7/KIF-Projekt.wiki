WHILE (Graph hat Knoten ohne Linien)  
    IF (Graph hat Antennen)  
        Ernenne Antennenknoten zu Endpunkten von neuen Linien  
    ELSE  
        Ernenne einige freie Nachbarn von unfreien Knoten zu Endpunkten  
        Verlängere sofort zum unfreien Nachbarn  
    Entwickle alle Linien einen Knoten weiter  
    IF (Zwei Endpunkte mit höchstens zwei Knoten Abstand beieinander)  
        Vereinige beide Linien  


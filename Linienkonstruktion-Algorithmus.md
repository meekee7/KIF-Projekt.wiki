WHILE (Graph hat Knoten ohne Linien)  
	IF (Graph hat Antennen)  
		Ernenne Antennenknoten zu Endpunkten von neuen Linien  
	ELSE  
		Ernenne einige freie Nachbarn von unfreien Knoten zu Endpunkten  
		Verlängere sofort zum unfreien Nachbarn  
	Entwickle alle Linien einen Knoten weiter  
	IF (Zwei Endpunkte treffen an einem Knoten zusammen OR Knoten hat zwei Endpunkte als Nachbarn)  
		Vereinige beide Linien  


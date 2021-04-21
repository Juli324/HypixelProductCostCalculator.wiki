End Ziel: 
Zu einem genannten Item dazugehöriger profit oder
Item mit meisten profit

Profit eines Items herausfinden:
Item Average Lowest BIN AH Sell Price (BINSELL) - Bazaar buy price aller komponenten (BUYPRICE)

BINSELL herausfinden:
1. JSON mit Sellprizes pullen.
2. Wichtige Informationen aus dem JSON in ein Spezifiziert JSON schreiben.
3. In der JSON nach Item Suchen, BINSELL ausrechen und abspeichern.

BUYPRICE herausfinden:
1. JSON mit dem Rezept aus dem Dateisystem laden.
2. Aus dem JSON die Komponenten auslesen und nur die IDs der Kompononente abspeichern.
3. JSON mit BuyPrices pullen.
4. Wichtige Informationen aus dem JSON in ein Spezifiziert JSON schreiben.
5. Für jeden Komponenten den BuyPrice im JSON suchen, addieren und Abspeichern.

Profit errechnen:
1. BINSELL und BUYPRICE auslesen und subtrahieren.
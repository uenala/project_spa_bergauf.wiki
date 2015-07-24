### Daten-Ausgangslage:
master-exped.json liefert alle Reisen (inkl. Velotouren) 1,2MB!  auf 30’000 Zeilen -> Zu gross für Direktzugriff..
master-bergtouren.json liefert alle Bergtouren 0,4MB auf knapp 10’000 Zeilen

### Security: 
Webservice-Zugriffe könnten mit Basic-Authentication geschützt werden (Apache-Konfig)

### Webservice Reisen: 
GET ../rs/reisen -> soll nur je 1 Übersichtsbild und Eckdaten aller Reisen in einem JSON liefern
GET ../rs/reisen/ski -> soll nur je 1 Übersichtsbild und Eckdaten aller Ski-Reisen in einem JSON liefern (type=ski)
GET ../rs/reisen/velo-> soll nur je 1 Übersichtsbild und Eckdaten aller Velo-Reisen in einem JSON liefern (type=velo)
GET ../rs/reisen/{type}-> soll nur je 1 Übersichtsbild und Eckdaten aller {type}-Reisen in einem JSON liefern
GET ../rs/reisen/skitouren-im-iran -> soll Eckdaten der Reise „skitouren-im-iran“ und alle Gallerienbilder in einem JSON liefern (ca. 130kB, 4000 Zeilen JSON)
GET ../rs/reisen/{galleries.identifier} -> soll Eckdaten der Reise {galleries.identifier} und alle Gallerienbilder aller Gallerien in einem JSON liefern (mehrere Galerien)
POST/PUT/DELETE werden nicht implementiert
// 1 Reise beinhaltet mehrere Gallerien

### Webservice Velotouren:
GET ../rs/velotouren -> soll nur Übersichtsbild und Eckdaten der Velotouren in einem JSON liefern
GET ../rs/velotouren/{galleries.identifier} -> soll Eckdaten der Velotour {galleries.identifier} und alle Gallerienbilder in einem JSON liefern
POST/PUT/DELETE werden nicht implementiert
// 1 Velotour beinhaltet 1 Gallerie

### Webservice Bergtouren:
GET ../rs/bergtouren -> soll nur Übersichtsbild und Eckdaten der Bergtouren in einem JSON liefern
GET ../rs/bergtouren/{galleries.identifier} -> soll Eckdaten der Bergtour {galleries.identifier} und alle Gallerienbilder in einem JSON liefern
POST/PUT/DELETE werden nicht implementiert
// 1 Bergtour beinhaltet 1 Gallerie

### Webservice Userverwaltung:
../rs/users/{userid}
GET/POST/PUT/DELETE werden implementiert. 
Damit können Benutzerdaten geladen, neu erfasst, updated und gelöscht werden

### Webservice Warenkorb:
GET/POST/DELETE ../rs/users/{userid}/cart
Damit kann der Warenkorb eines Benutzers geladen, neu erfasst und gelöscht werden
PUT ../rs/users/{userid}/cart kann zum hinzufügen entfernen von Fotobestellungen benutzt werden
wobei ein JSON mit dem gesamten Inhalt des carts mitzuschicken ist.
GET../rs/users/{userid}/cart/{photoId} liefert eine einzelne Fotobestellung zurück
POST../rs/users/{userid}/cart/{photoId} fügt eine einzelne Fotobestellung hinzu
DELETE../rs/users/{userid}/cart/{photoId} löscht eine einzelne Fotobestellung
1. **Benutzeranmeldung**:
   - Benutzer können sich mit ihrem Wallet auf der Website anmelden.

2. **Event-Übersicht**:
   - Alle existierenden Events werden auf der Website aufgelistet.

3. **Event-Erstellung**:
   - Benutzer können ein neues Event erstellen.
   - Für die Erstellung eines Events müssen Titel, Beschreibung, Ticketanzahl und Ticketpreis angegeben werden.
   - Jedes erstellte Event erhält eine eindeutige ID und wird mit dem Wallet des Erstellers verknüpft.
   - Änderungen an Eventdaten nach der Erstellung sind nicht möglich.

4. **Ticketverkauf**:
   - Benutzer können Tickets für Events kaufen, indem sie auf das Event klicken und den angegebenen Preis bezahlen.
   - Nach erfolgreicher Zahlung erhält der Käufer ein Ticket mit einer eindeutigen ID.
   - Bei jedem Ticketkauf wird die Anzahl der verkauften Tickets des Events aktualisiert.
   - Ein Ticketkauf ist nicht möglich, wenn alle Tickets für das Event bereits verkauft sind.
   - Jedes Ticket speichert seine Kaufreihenfolge (z.B. als wie vieltes Ticket es verkauft wurde) und seinen Status (eingelöst oder nicht eingelöst).

5. **Ticketvalidierung**:
   - Tickets können vom Eventersteller validiert (eingelöst) werden.
   - Bei der Einlösung eines Tickets ändert sich dessen Status.
   - Nur der Eventersteller hat die Möglichkeit, Tickets zu validieren.

6. **Zahlungsabwicklung**:
   - Das Geld für den Ticketkauf wird direkt an den Eigentümer (Ersteller) des Events überwiesen.

| Datenart                        | Blockchain        | Datenbank        | Begründung und Details                                                                                   |
|---------------------------------|-------------------|------------------|----------------------------------------------------------------------------------------------------------|
| **Benutzeridentifikation**      | Nein              | Ja               | Wallet-Adressen für die Anmeldung; keine persönlichen Daten auf der Blockchain.                          |
| **Event-IDs**                   | Ja                | Ja               | Einzigartige Kennung für Events; auf der Blockchain für Unveränderlichkeit, in der DB für Abfragen.       |
| **Grundlegende Event-Infos**    | Ja                | Ja               | Informationen wie Ticketanzahl und Preis; auf der Blockchain für Transparenz und Integrität.              |
| **Erweiterte Event-Infos**      | Nein              | Ja               | Titel, Beschreibung etc.; in der DB für Flexibilität und Änderbarkeit.                                    |
| **Ticket-IDs**                  | Ja                | Ja               | Eindeutige Kennung für Tickets; auf der Blockchain für die Zuordnung zu Events und Benutzern.            |
| **Ticketbesitz und -status**    | Ja                | Ja               | Auf der Blockchain zur Sicherstellung der Transparenz und Unveränderlichkeit.                             |
| **Kaufreihenfolge der Tickets** | Ja                | Ja               | Wichtig für die Validierung und Organisation des Einlasses.                                               |
| **Zahlungstransaktionen**       | Ja                | Optional         | Aufzeichnung von Ticketkäufen direkt auf der Blockchain für Transparenz und Unveränderlichkeit.           |
| **Eventersteller-Verknüpfung**  | Ja                | Ja               | Verknüpfung des Events mit dem Wallet des Erstellers auf der Blockchain für Authentizität.                |
| **Ticketvalidierung**           | Ja                | Optional         | Statusänderung des Tickets bei Einlösung; auf der Blockchain für Unveränderlichkeit.                      |

### Erklärung:

- **Blockchain**: Wird für die Speicherung von Informationen genutzt, die Unveränderlichkeit und Transparenz erfordern, wie die Zuordnung von Tickets zu Nutzern, Ticketstatus und grundlegende Event-Informationen.

- **Datenbank**: Geeignet für veränderliche, erweiterte Informationen und Nutzerdaten. Bietet Flexibilität, schnellen Zugriff und Datenschutz.

- **Duplizierte Speicherung**: Einige Informationen, wie Event- und Ticket-IDs, werden möglicherweise sowohl auf der Blockchain als auch in der Datenbank gespeichert, um die Vorteile beider Systeme zu nutzen: Sicherheit und Transparenz der Blockchain sowie die Effizienz und Flexibilität der Datenbank.
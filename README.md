02.12.2026: Erweiterung Workflow EDB Analyse:

Was macht der Workflow: Der Workflow lädt die PDF der EDB, extrahiert deren Inhalt und prüft diesen, außerdem wird der Text in Chunks aufgeteilt, schließlich durch KI aufbereitet, damit die Daten mit PDF von alten GEO-Ausgaben abgeglichen werden können

Ziel und Nutzen: Die zeitfressende Recherche nach passenden Inhalten für GEO soll drastisch reduziert werden.

Beschreibung der Erweiterung: Auf Basis der Lerneinheiten der letzten Tage wurde für das Heranziehen der Quelle (EDB) ein "Read files from Disk"-Node ergänzt. Der Workflow greift nun direkt auf die auf dem Rechner gespeicherte PDF zurück. Die Quelle kann nun im Ordner leichter aktualisiert und/oder ergänzt werden

Ablauf des Workflows: Workflow wird mit manuellem Trigger gestartet. Dann "Read files From Disk" Node um PDF von Rechner zu laden, dann Extract From PDF-Node, Code "Text Prüfen" und "Text aufteilen" in Chunks 

Daten: Die EDB-PDF ist nur zum hausinternen Gebrauch gedacht, eine CLoud-Lösung muss daher genau geprüft werden

Integration im Unternehmen: Vor allem die Bereitstellung alter GEO Ausgaben als PDF muss noch geordnet werden. Die Pflege dieses Datenpools kann durch Archivar, der sich bereits um andere PDF und Printausgaben kümmert erfolgen.

Risiken und Gegenmaßnahmen: Weitergabe oder Offenlegung

Prüfung durch Menschen: Die Artikelvorschläge müssen final von Menschen geprüft werden



30.11.2026:

Projektziel
Automatisierung des Rechercheprozesses aus der PDF-Datenbank des Magazins GEO Epoche

Verwendete Tools
• n8n
• Outlook
• Excel
• Anthropic
• Telegram

Workflow
1. Empfangen Jahrestage & runde Geburtstage aus EGB
2. Verbindung zu Zeitschriftenvergleich zur Untersuchung
3. KI-Auswertung
4. Abgleich mit verlagsübergreifender Gesamtdatenbank
5. Zusammenstellung Artikel mit Kommentar zu Forschungssituation


Screenshots

Herausforderungen
Welche Probleme mussten gelöst werden?

Lernerfahrungen
Was wurde gelernt?

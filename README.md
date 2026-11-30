# revune-katalog

Signierte Liste freier Plugins für den Plugin-Manager von Revune (*Hilfe › Plugins verwalten*).

* `katalog.json` – Plugins mit Version, Lizenz, Download-Adresse und Prüfsumme je Plattform
* `katalog.json.sig` – Ed25519-Signatur; Revune nimmt den Katalog nur mit gültiger Signatur an

Die Plugins selbst werden von den Seiten ihrer Projekte geladen und vor der Installation gegen die Prüfsumme geprüft.

---

Signed list of free plugins for Revune's plugin manager (*Help › Manage plugins*). Revune only accepts the catalog
with a valid signature and checks every download against its checksum.

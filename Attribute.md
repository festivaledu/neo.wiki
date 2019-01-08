#### Allgemein
- ##### `instance.`  
  Attribut wird beim Beenden des Servers entfernt
- ##### `session.`  
  Attribut wird beim Disconnect des Benutzers entfernt (dementsprechend nur auf User anwendbar)

#### Liste der Attribute
|Attribut|Kann vorkommen auf|Mögliche Werte|Beschreibung|
|---|---|---|---|
|`neo.origin`|User|`"neo.client"` (Echter Benutzer), `"neo.server"` (Root-Account), `%PluginId%` (Virtueller Benutzer)|Gibt an, wie eine User Instanz entstaden ist.|


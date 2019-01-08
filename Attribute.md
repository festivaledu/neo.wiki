#### Allgemein
- ##### `instance.`  
  Attribut wird beim Beenden des Servers entfernt
- ##### `session.`  
  Attribut wird beim Disconnect des Benutzers entfernt (dementsprechend nur auf User anwendbar)

#### Liste der Attribute
|Attribut|Kann vorkommen auf|Mögliche Werte|Beschreibung|
|---|---|---|---|
|`neo.origin`|User|`"neo.client"` (Echter Benutzer)<br>`"neo.server"` (Root-Account)<br>`%PluginId%` (Virtueller Benutzer)|Gibt an, wie eine User Instanz entstaden ist.|


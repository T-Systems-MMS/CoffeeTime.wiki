Unter Windows 7 geht nur der Umweg über die Docker-Toolbox. Native Docker wird nicht unterstützt.
https://docs.docker.com/toolbox/toolbox_install_windows/

Nachdem das installiert wurde, muss man eine Docker-Machine erstellen, die mit dem Firmen-Proxy klar kommt:
```
docker-machine create --driver virtualbox \
                      --engine-env HTTP_PROXY=<HIER DER PROXY> \
                      --engine-env HTTPS_PROXY=<HIER DER PROXY> \
                      --engine-env NO_PROXY="<HIER DIE STANDARD NO PROXY SETTINGS>" \
                      default
```
Ach ja, VirtualBox muss dafür natürlich auch installiert sein.

Danach kann man die Docker-Machine starten: 
```
docker-machine start
```
Wenn in der verwendeten Shell bereits Proxy-Konfigurationen definiert sind (Umgebungsvariablen HTTP_PROXY, HTTPS_PROXY, NO_PROXY, ...) wird der lokale Docker-Client bei jedem Kommando versuchen, die Kommunikation mit dem Docker-Daemon über den Proxy laufen zu lassen. Das kann man verhindern, indem man beim Setzen der Umgebungsvariablen für die Kommunikation des Clients mit dem Daemon (Docker-Machine) die IP der VM ausliest und der NO_PROXY-Variablen hinzufügt. Als Einzeiler sieht z.B. das so aus:
```
eval "$( docker-machine env --no-proxy my-machine | sed 's/no_proxy/NO_PROXY/g' )"
```
Nun noch fix die MongoDB hochgezogen:
```
docker run --name mongo -d -p 27017:27017 mongo --noauth --bind_ip=0.0.0.0
```
Diese MongoDB-Instanz hat keinen persistenten Speicher und läuft nun als Docker-Container im Hintergrund. Geprüft werden kann es mit:
```
docker ps
```
Gestoppt werden kann er mit:
```
docker stop mongo
```
Als der MongoDB-Container mit Docker gestartet wurde, wurde der Docker Container-Port 27017 an der Port der Docker Toolbox VM (Docker-Machine) gebunden -> `-p 27017:27017`. Nun muss noch irgendein Port unseres Hosts an den der Docker-Machine gebunden werden:
```
- VirtualBox öffnen
- Rechtsklick auf die "Default" VM
- 'Ändern' auswählen
- Netzwerk-Tab auswählen, Adapter 1 NAT auswählen und 'erweitern' ausklicken, Port-Forwarding öffnen
- Plus-Icon auswählen und neuen Eintrag anlegen
  - Name: mongo
  - Host-IP und Gast-IP leer lassen
  - Protokol TCP
  - Gast-Port 27017
  - Host-Port <whateveryoulike> .... maybe 1111
```

Datenbank GUI Client: https://robomongo.org/download
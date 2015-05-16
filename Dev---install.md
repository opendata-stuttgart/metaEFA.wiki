# Ubuntu 15.04
```
# System updaten
sudo apt-get update && sudo apt-get upgrade
# Benoetigte Programme installieren 
sudo apt-get install docker.io git python-pip
pip install -U docker-compose
# Git - Respo Klonen
git clone https://github.com/momorientes/metaEFA.git
# User zur Gruppe Docker hinzufuegen
sudo adduser USER docker
# Neu anmelden
# ins Verzeichnis wechseln
alias dc=docker-compose # alternativ dc durch docker-compose ersetzen
# Dockercontainer erstellen
dc build
dc run web reset_db
dc run web migrate
#shell_plus oeffnen
dc run web shell_plus
#vvs Daten importieren
from main.utils import populate_stations
populate_stations()
# shell mit strg d beenden

```
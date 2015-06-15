Dokumentationen nedan går igenom steg för steg hur DFlow installeras inom följande servermiljö:
* Ubuntu 14.04.2
* PostgreSQL 9.4

Var uppmärksam på detta ifall er miljö kräver andra lösningar.

## Installera Ubuntu
(Detta steg går jag inte igenom i klartext, då förfarandet skiljer sig mellan miljöer, och inte har någon relevans för applikationen som sådan.)

## Se till att installationen är uppdaterad
`sudo apt-get install`

## Installera RVM (Ruby Version Manager)
RVM är ett verktyg för att hantera olika versioner av ruby. RVM är det rekommenderade verktyget för både utvecklings och produktionsmiljöer.

`sudo gpg --keyserver hkp://keys.gnupg.net --recv-keys D39DC0E3`

`\curl -sSL https://get.rvm.io | sudo bash -s stable --ruby`
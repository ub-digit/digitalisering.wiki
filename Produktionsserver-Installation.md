Dokumentationen nedan går igenom steg för steg hur följande servermiljö installeras för att köra DFlow.
* Ubuntu 16.04.1
* PostgreSQL 9.5.4
* Apache 2.4.18
* Phusion Passenger 5.0.30
* RVM 1.27.0
* Ruby 2.3.1
* NVM 0.31.4
* Node 6.3.1
* Redis 3.0.6

Var uppmärksam på detta ifall er miljö kräver andra lösningar.

Med [ANVÄNDARNAMN] menas den användare ni vill använda er av för att installera och köra dFlow (ex. 'rails', 'installer', ...)

## Installera Ubuntu
(Detta steg går jag inte igenom i klartext, då förfarandet skiljer sig mellan miljöer, och inte har någon relevans för applikationen som sådan.)

## Se till att installationen är uppdaterad
    sudo apt-get install

## Installera RVM (Ruby Version Manager)
RVM är ett verktyg för att hantera olika versioner av ruby. RVM är det rekommenderade verktyget för både utvecklings och produktionsmiljöer.

    sudo gpg --keyserver hkp://keys.gnupg.net --recv-keys D39DC0E3

    \curl -sSL https://get.rvm.io | sudo bash -s stable --ruby

###Följ eventuella instruktioner.

### Lägg till användaren i RVM gruppen
    sudo adduser [ANVÄNDARNAMN] rvm

### Kör RVM via korrekt katalog
    source /usr/local/rvm/scripts/rvm

### Logga ut (För att användarrättigheterna ska laddas om)
    exit

### Logga in igen

### Installera korrekt ruby version för dFlow

    rvm install 2.3.1
    rvm use 2.3.1 --default

### Uppdatera rubygems och installera bundler

    gem update --system
    gem install bundle

## Installera NVM och Node

### Installera NVM
Följ instruktionerna på https://github.com/creationix/nvm för senaste versionen. För tillfälletgäller följande:

    curl -o- https://raw.githubusercontent.com/creationix/nvm/v0.31.4/install.sh | bash

Logga ut och in igen

### Installera Node

    nvm install 6.3.1

### Installera bower

    npm install -g bower

## Installera PostgreSQL

    sudo apt-get install postgresql postgresql-contrib

Om du får ett Locale error, lägg till följande i slutet på "/etc/environment":
    LC_ALL="en_US.utf-8"

Om du får meddelande om add kluster ej existerar, kör följande: 
    sudo pg_createcluster 9.5 main --start

### Skapa användare
    sudo su - postgres
    createuser <username> --createdb --createrole --pwprompt

### Skapa databas
    createdb dflow_production

Lägg till följande i /etc/postgresql/9.3/main/pg_hba.conf för att ge samtliga interna anslutningar tillgång till databasen. 
OBS: Detta är inte nödvändigtvis rekommenderad praxis, sätt upp produktionsdatabaser i samråd med driftsansvarig!

    ``
    host    all             all             127.0.0.1/32            trust
    host    all             all             ::1/128                 trust
    ..

Starta om postgresql

    sudo service postgresql restart


Installera extension som behövs för att köra postgres via rails

    sudo apt-get install libpq-dev

## Installera Redis

    sudo apt-get install redis-server

##Installera Apache

    sudo apt-get install apache2

Installera passenger

    gem install passenger

    sudo apt-get install libcurl4-openssl-dev

    sudo apt-get install apache2-dev

    passenger-install-apache2-module

Ifall du promptas att installera missing libraries, följ instruktionerna.

Lägg till passenger-config i /etc/apache2/apache2.conf

    LoadModule passenger_module /usr/local/rvm/gems/ruby-2.3.1/gems/passenger-5.0.30/buildout/apache2/mod_passenger.so
       <IfModule mod_passenger.c>
         PassengerRoot /usr/local/rvm/gems/ruby-2.3.1/gems/passenger-5.0.30
         PassengerDefaultRuby /usr/local/rvm/gems/ruby-2.3.1/wrappers/ruby
       </IfModule>

**OBS: Innehållet kan skilja sig beroende på ruby version och rvm installation, korrekt innehåll beskrivs vid slutet av passenger installationen.**

Skapa config filen för dflow

    /etc/apache2config/sites-available/dflow.conf

Utgå från följande filinnehåll:

    <VirtualHost *:80>
      ServerName www.yourhost.com
      DocumentRoot /apps/dFlow/current/public
      PassengerRuby /usr/local/rvm/gems/ruby-2.3.1/wrappers/ruby
      SetEnv SECRET_KEY_BASE <nyckel från 'rake secret'>
      RailsEnv production
      <Directory /apps/dFlow/current/public>
         AllowOverride all
         Options -MultiViews
         Require all granted
      </Directory>
   </VirtualHost>

Byt ut följande information i filen:

1. ServerName - Domännamn för dFlow
2. PassengerRuby - Kan kopieras från 'which ruby'
4. Byt ut secret key base mot en genererad nyckel, kör ``rake secret`` från rails root för att skapa en sådan.


Stäng av standardsiten

    sudo a2dissite 000-default

Aktivera dflow

    sudo a2ensite dflow

Ladda om apache

    sudo service apache2 restart
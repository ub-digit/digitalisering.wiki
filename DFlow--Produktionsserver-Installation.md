Dokumentationen nedan går igenom steg för steg hur följande servermiljö installeras för att köra DFlow.
* Ubuntu 14.04.2
* PostgreSQL 9.3
* Apache 2.4.7
* Phusion Passenger 5.0.11
* RVM 1.26.11
* ruby 2.1.5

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

    rvm install 2.1.5
    rvm use 2.1.5 ++default

## Installera PostgreSQL

    sudo apt-get install postgresql postgresql-contrib

Om du får ett Locale error, lägg till följande i slutet på "/etc/environment":
    LC_ALL="en_US.utf-8"

Om du får meddelande om add kluster ej existerar, kör följande: 
    sudo pg_createcluster 9.3 main --start

### Skapa användare
    sudo su - postgres

createuser <username> --createdb --createrole --pwprompt``

### Skapa databas
    createdb dflow_production

Lägg till följande i /etc/postgresql/9.3/main/pg_hba.conf för att ge samtliga interna anslutningar tillgång till databasen. 
OBS: Detta är inte nödvändigtvis rekommenderad praxis, sätt upp produktionsdatabaser i samråd med systemarkitekt!

    ``
    host    all             all             127.0.0.1/32            trust
    ..
** OBS - trust kan krävas på ytterligare rader i konfigurationen, ska försöka reda ut vad som krävs exakt.**

Starta om postgresql

    sudo service postgresql restart


Installera extension som behövs för att köra postgres via rails

    sudo apt-get install libpq-dev

##Installera Apache

    sudo apt-get install apache2

Installera passenger

    gem install passenger

    sudo apt-get install libcurl4-openssl-dev

    sudo apt-get install apache2-threaded-dev

    passenger-install-apache2-module

Ifall du promptas att installera missing libraries, följ instruktionerna.

Skapa filen /etc/apache2/mods-available/passenger.load med följande innehåll:

    LoadModule passenger_module /usr/local/rvm/gems/ruby-2.1.5/gems/passenger-5.0.11/buildout/apache2/mod_passenger.so

**OBS: Innehållet kan skilja sig beroende på ruby version och rvm installation, korrekt innehåll beskrivs vid slutet av passenger installationen.**

Skapa filen /etc/apache2/mods-available/passenger.conf med följande innehåll:

    <IfModule mod_passenger.c>
     PassengerRoot /usr/local/rvm/gems/ruby-2.1.5/gems/passenger-5.0.11
     PassengerDefaultRuby /usr/local/rvm/gems/ruby-2.1.5/wrappers/ruby
    </IfModule>

Aktivera passenger

    sudo a2enmod passenger

**OBS: Innehållet kan skilja sig beroende på ruby version och rvm installation, korrekt innehåll beskrivs vid slutet av passenger installationen.**

Skapa config filen för dflow

    /etc/apache2config/sites-available/dflow.conf

Utgå från följande filinnehåll:

    <VirtualHost *:80>
      ServerName www.yourhost.com
      # !!! Be sure to point DocumentRoot to 'public'!
      DocumentRoot /somewhere/public
      PassengerRuby /usr/local/rvm/gems/ruby-2.1.5/wrappers/ruby
      SetEnv SECRET_KEY_BASE 10309218302180318203812038212109382108302198309811231b
      RailsEnv production
      <Directory /somewhere/public>
         # This relaxes Apache security settings.
         AllowOverride all
         # MultiViews must be turned off.
         Options -MultiViews
         # Uncomment this if you're on Apache >= 2.4:
         #Require all granted
      </Directory>
   </VirtualHost>

Byt ut följande information i filen:

1. ServerName - Domännamn för dFlow
2. PassengerRuby - Kan kopieras från 'which ruby'
3. DocumentRoot, Directory - Ska peka på <dflow-mappen>/current/public
4. Byt ut secret key base mot en genererad nyckel, kör ``rake secret`` från rails root för att skapa en sådan.


Stäng av standardsiten

    sudo a2dissite 000-default

Aktivera dflow

    sudo a2ensite dflow

Ladda om apache

    sudo service apache2 restart
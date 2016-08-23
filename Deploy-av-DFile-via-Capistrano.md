# Om Capistrano

Capistrano är ett ruby/rake baserat automatiseringsskript, byggt för att förenkla deploy-förfaranden. Då det finns färdigbyggda stöd för just Rails-applikationer, har vi valt detta verktyg för att uppgradera våra servrar med nya versioner av DFile.

Dokumentation om Capistrano hittar ni här: [http://capistranorb.com/](http://capistranorb.com/)

Deploy via Capistrano kan ske från en lokal utvecklingmaskin, eller direkt från en produktionsserver. Det är det senare som kommer att utgöra exemplet nedan, men går även bra att applicera på en lokal maskin. Tänk isåfall på att installera rvm och ruby enligt instruktionerna för serverinstallation på den lokala maskinen.

# Förbered filer
## Skapa katalogen /apps
    sudo mkdir /apps
    sudo chown <användarnamn> /apps

## Gå till hemkatalogen

    cd ~

## Klona dFile från github
 
    git clone https://github.com/ub-digit/dFile.git
    cd dFile

## Installera gemset

    bundle install

## Skapa konfigurationsfil för capistrano

Kopiera filen config/deploy.yml.sample till config/deploy.yml

    cp config/deploy.yml.sample config/deploy.yml

Öppna config/deploy.yml och gör följande ändringar:
    host: localhost <ifall deploy sker från en annan dator än produktionsservern, ange serverns hostnamn>
    user: <användarnamn>
    port: <SSH port, 22 är default>
    path: <Sökväg till appen, lämna oförändrad som "/apps/dFile" för att följa denna dokumentation>

## Skapa Capistrano mappstruktur

    cap production deploy:check (Kommer att misslyckas, vilket är förväntat)

## Skapa konfigurationsfil för redis

1. Kopiera filen config/redis.yml.sample till config/redis.yml

    cp config/redis.yml.sample config/redis.yml

2. Kopiera filen till app-katalogen

    ``cp config/redis.yml /apps/dFile/shared/config/redis.yml``

## Skapa konfigurationsfil

1. Kopiera filen config/initializers/config.rb.sample till config/initializers/config.rb

    cp config/initializers/config.rb.sample config/initializers/config.rb``

2. Ändra följande uppgifter i konfig-filen:
    Sökvägar till prefix som kommer att användas via dFlow (ex. PROCESSING, PACKAGING, STORE)
    api_key : vilken nyckel som ska användas vid kommunikation med dFile.

3. Kopiera filen till app-katalogen

    ``cp config/initializers/config.rb /apps/dFlow/shared/config/initializers/config.rb``

# Testa ifall capistrano är fullt och korrekt konfigurerat

För att testa konfigurationen kör deploy kommandot följt av ':check'. Detta utför ingenting, utan testar bara att git repositoriet går att komma åt, mappar går att skapa och att delade filer finns tillgängliga på servern.

    cap production deploy:check

# Produktionssätt DFile

Kommandot 'cap production deploy' kommer att genomföra en produktionssättning enligt regelverket som är definierat i config/deploy.rb. Ifall santliga steg går igenom har scriptet fungerat, vissa felmeddelanden kan uppstå under scriptets gång, detta är normalt och inte kritiskt.

    cap production deploy

# Skapa Apache config
Skapa config filen för dFile

    /etc/apache2config/sites-available/dfile.conf

Utgå från följande filinnehåll:

    <VirtualHost *:80>
      ServerName www.yourhost.com
      DocumentRoot /apps/dFile/current/public
      PassengerRuby /usr/local/rvm/gems/ruby-2.3.1/wrappers/ruby
      SetEnv SECRET_KEY_BASE <nyckel från 'rake secret'>
      RailsEnv production
      <Directory /apps/dFile/current/public>
         AllowOverride all
         Options -MultiViews
         Require all granted
      </Directory>
   </VirtualHost>

Byt ut följande information i filen:

1. ServerName - Domännamn för dFile
2. PassengerRuby - Kan kopieras från 'which ruby'
4. Byt ut secret key base mot en genererad nyckel, kör ``rake secret`` från repositoriets root för att skapa en sådan.


Aktivera dflow

    sudo a2ensite dfile

Ladda om apache

    sudo service apache2 reload
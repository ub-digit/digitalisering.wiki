# Om Capistrano

Capistrano är ett ruby/rake baserat automatiseringsskript, byggt för att förenkla deploy-förfaranden. Då det finns färdigbyggda stöd för just Rails-applikationer, har vi valt detta verktyg för att uppgradera våra servrar med nya versioner av DFlow.

Dokumentation om Capistrano hittar ni här: [http://capistranorb.com/](http://capistranorb.com/)

Deploy via Capistrano kan ske från en lokal utvecklingmaskin, eller direkt från en produktionsserver. Det är det senare som kommer att utgöra exemplet nedan, men går även bra att applicera på en lokal maskin. TÄnk isåfall på att installera rvm och ruby enligt instruktionerna för serverinstallation på den lokala maskinen.

# Förbered filer
## Skapa katalogen /apps
    sudo mkdir /apps
    sudo chown <användarnamn> /apps

## Gå till hemkatalogen

    cd ~

## Klona dFlow från github
 
    git clone https://github.com/ub-digit/dFlow.git
    cd dFlow

## Installera gemset

    bundle install



## Skapa konfigurationsfil för capistrano

Kopiera filen config/deploy.yml.sample till config/deploy.yml

    cp config/deploy.yml.sample config/deploy.yml

Öppna config/deploy.yml och gör följande ändringar:
    host: localhost <ifall deploy sker från en annan dator än produktionsservern, ange serverns hostnamn>
    user: <användarnamn>
    port: <SSH port, 22 är default>
    path: <Sökväg till appen, lämna oförändrad som "/apps/dFlow" för att följa denna dokumentation>
    nvm_path: "/home/<användarnamn>/.nvm/versions/node/v6.3.1/bin/"

## Skapa Capistrano mappstruktur

    cap production deploy:check (Kommer att misslyckas, vilket är förväntat)

## Skapa konfigurationsfil för databaskoppling

1. Kopiera filen config/database.yml.sample till config/database.yml

    cp config/database.yml.sample config/database.yml

2. Öppna config/database.yml och gör följande ändringar under delen som heter 'production':
 1. Byt ut värdet för nyckeln 'database' till databasnamnet för dFlow (enligt instruktion dflow_production).
 2. Byt ut värdet för nyckeln 'username' till användarnamnet för databaskopplingen (enligt instruktion <användarnamn>)
 3. Byt ut värdet för nyckeln 'password' till lösenordet för angiven användare (enligt instruktion: tomt)

3. Kopiera filen till app-katalogen

    ``cp config/database.yml /apps/dFlow/shared/config/database.yml``

## Skapa konfigurationsfil

1. Kopiera filen config/config_full.yml.sample till config/config_full.yml

    cp config/config_full.yml.sample config/config_full.yml``

3. Kopiera filen till app-katalogen

    ``cp config/config_secret.yml /apps/dFlow/shared/config/config_secret.yml``

# Testa ifall capistrano är fullt och korrekt konfigurerat

För att testa konfigurationen kör deploy kommandot följt av ':check'. Detta utför ingenting, utan testar bara att git repositoriet går att komma åt, mappar går att skapa och att delade filer finns tillgängliga på servern.

    cap production deploy:check

# Produktionssätt DFlow

Kommandot 'cap production deploy' kommer att genomföra en produktionssättning enligt regelverket som är definierat i config/deploy/production.rb. Ifall santliga steg går igenom har scriptet fungerat, vissa felmeddelanden kan uppstå under scriptets gång, detta är normalt och inte kritiskt.

    cap production deploy

# Skapa Apache config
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
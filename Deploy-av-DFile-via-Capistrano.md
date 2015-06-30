# Om DFile

DFile är en ruby-on-rails applikation byggd för att kunna ta hand om all filhantering som behövs i samband med DFlow och ex. DScript eller andra skriptbibliotek. 

En fördel med att använda DFile är att endast en applikation behöver ha tillgång till, och finnas nära lagringsytan. Det finns dock inget krav från DFlows sida att använda DFile.

# Om Capistrano

Capistrano är ett ruby/rake baserat automatiseringsskript, byggt för att förenkla deploy-förfaranden. Då det finns färdigbyggda stöd för just Rails-applikationer, har vi valt detta verktyg för att uppgradera våra servrar med nya versioner av DFile.

Dokumentation om Capistrano hittar ni här: [http://capistranorb.com/](http://capistranorb.com/)

Deploy via Capistrano sker normalt lokalt från en utvecklingsmaskin, så det är det förfarandet som jag kommer att gå igenom här. Det går säkerligen att använda Capistrano direkt från en produktionsserver också, men det låter jag er laborera med själva ifall intresse finns (och gärna tillföra erfarenheterna till denna delen av wikin!).

# Förbered lokala filer
## Hämta hem DFile från github
På din **lokala** maskin (förutsätter linux/mac, har inte testat att genomföra en deploy från Windows)
1. Öppna en terminal
2. Gå till lämplig mapp
3. Klona repositoryt från git, via SSH eller HTTPS

    SSH: 
    git clone git@github.com:ub-digit/dFile.git

    HTTPS: 
    git clone https://github.com/ub-digit/dFile.git


## Skapa konfigurationsfil för capistrano
1. Gå till dFile mappen

    cd dFile

2. Kopiera filen config/deploy/production.rb.sample till production.rb

    cp config/deploy/production.rb.sample config/deploy/production.rb


3. Öppna config/deploy/production.rb och gör följande ändringar:
 1. Byt ut 'stagingserver.com' till den domän/IP som DFile ska köras ifrån
 2. Byt ut 'user' till den användare som kör DFile (Samma som under serverinstallationen lämpligen)
 3. Byt ut '/remote/path/to/app' till den absoluta sökvägen på servern där appen ska placeras.
 4. Byt ut 'user' i '/home/user/tmp' till den användare som ska köra DFile.

## Skapa konfigurationsfil för api-nycklar och liknande

1. Kopiera filen config/initializers/config.rb.sample till config/initializers/config.rb

    cp config/initializers/config.rb.sample config/initializers/config.rb

2. Ändra värden i filen (Komplett dokumentation om den här konfigurationsfilen skrivs separat från installationsdokumentationen.)
 1. Ange sökvägar där applikationen kan skapa/finna paket inom olika kategorier:
   1. PROCESSING -> Jobb som för tillfället är under arbete, inklusive work-filer som ej ska sparas. (Används ej för tillfället)
   2. PACKAGING -> Ofärdiga paket där filer läggs kontinuerligt till dess att paketet är komplett
   3. STORE -> Här hamnar färdiga paket för slutlagring.
   4. TRASH -> Här hamnar paket för jobb som startats om eller raderats.
 2. Ange vilke api-nyckel som ska gälla för DFile, för åtkomst från ex. DFlow, script, andra applikationer et c.

3. Kopiera filen till produktionsservern

    ``scp config/config_secret.yml <remote-user>@<server-adress/ip>:/<sökväg till dFlow på servern>/shared/config/config_secret.yml``

## Definiera användare via passwd fil

Då användare skapas via DFlow gränssnittet, förutsätts att användaren redan finns registrerad och autentisieras via den externa tjänst som hänvisas till i config/config_secret.yml

För att skapa användare som ska kunna logga in utan att behöva logga in via en sådan tjänst, läggs användarna in i config/passwd. 

1. Kopiera filen config/passwd.sample till config/passwd

    cp config/passwd.sample config/passwd
2. Skapa användare genom att anropa scriptet add_user.rb

    ./add_user.rb
3. Kopiera filen till produktionsservern

    scp config/passwd <remote-user>@<server-adress/ip>:/<sökväg till dFlow på servern>/shared/config/passwd

# Testa ifall capistrano är fullt och korrekt konfigurerat

För att testa konfigurationen kör deploy kommandot följt av ':check'. Detta utför ingenting, utan testar bara att git repositoriet går att komma åt, mappar går att skapa och att delade filer finns tillgängliga på servern.

    cap production deploy:check

# Produktionssätt DFlow

Kommandot 'cap production deploy' kommer att genomföra en produktionssättning enligt regelverket som är definierat i config/deploy/production.rb. Ifall santliga steg går igenom har scriptet fungerat, vissa felmeddelanden kan uppstå under scriptets gång, detta är normalt och inte kritiskt.

    cap production deploy

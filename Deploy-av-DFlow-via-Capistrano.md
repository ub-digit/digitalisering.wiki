# Om Capistrano

Capistrano är ett ruby/rake baserat automatiseringsskript, byggt för att förenkla deploy-förfaranden. Då det finns färdigbyggda stöd för just Rails-applikationer, har vi valt detta verktyg för att uppgradera våra servrar med nya versioner av DFlow.

Dokumentation om Capistrano hittar ni här: [http://capistranorb.com/](http://capistranorb.com/)

Deploy via Capistrano sker normalt lokalt från en utvecklingsmaskin, så det är det förfarandet som jag kommer att gå igenom här. Det går säkerligen att använda Capistrano direkt från en produktionsserver också, men det låter jag er laborera med själva ifall intresse finns (och gärna tillföra erfarenheterna till denna delen av wikin!).

# Förbered lokala filer
## Hämta hem dFlow från github
På din **lokala** maskin (förutsätter linux/mac, har inte testat att genomföra en deploy från Windows)
1. Öppna en terminal
2. Gå till lämplig mapp
3. Klona repositoryt från git, via SSH eller HTTPS

    SSH: 
    git clone git@github.com:ub-digit/dFlow.git

    HTTPS: 
    git clone https://github.com/ub-digit/dFlow.git


## Skapa konfigurationsfil för capistrano
1. Gå till dFlow mappen

    cd dFlow

2. Kopiera filen config/deploy/production.rb.sample till production.rb

    cp config/deploy/production.rb.sample config/deploy/production.rb


3. Öppna config/deploy/production.rb och gör följande ändringar:
 1. Byt ut 'stagingserver.com' till den domän/IP som dFlow ska köras ifrån
 2. Byt ut 'user' till den användare som kör dFlow (Samma som under serverinstallationen lämpligen)
 3. Byt ut '/remote/path/to/app' till den absoluta sökvägen på servern där appen ska placeras.
 4. Byt ut 'user' i '/home/user/tmp' till den användare som ska köra dFlow.


## Skapa konfigurationsfil för databaskoppling

1. Kopiera filen config/database.yml.sample till config/database.yml

    cp config/database.yml.sample config/database.yml

2. Öppna config/database.yml och gör följande ändringar under delen som heter 'production':
 1. Byt ut värdet för nyckeln 'database' till databasnamnet för dFlow (enligt instruktion dflow_production).
 2. Byt ut värdet för nyckeln 'username' till användarnamnet för databaskopplingen (enligt instruktion postgres)
 3. Byt ut värdet för nyckeln 'password' till lösenordet för angiven användare (enligt instruktion: tomt)

2. Kopiera filen till produktionsservern

    ``scp config/database.yml remote-user@server-address:/sökväg till dFlow på servern/shared/config/database.yml``

## Skapa konfigurationsfil för api-nycklar och liknande

1. Kopiera filen config/config_secret.yml.sample till config/config_secret.yml

    cp config/config_secret.yml.sample config/config_secret.yml``

2. Ändra värden i filen (Komplett dokumentation om den här konfigurationsfilen skrivs separat från installationsdokumentationen.)
 1. Ange en external_auth_url, om sådan finns (Länk till en tjänst som tar parameterar 'username' och 'password', och därefter returnerar true eller false beroende på om inloggning lyckades.) Finns ingen sådan tjänst att tillgå måste användare skapas via passwd filen (Beskrivs separat).
 2. Ange adress samt api nyckel till dFile, ifall den applikationen används som filhanterare. Uppsättning av dFile dokumenteras separat.
 3. Ange vilka api-användare som ska finnas (api_key_users). Värdet består av en lista av api_keys, som vardera kan ha ett eget användarnamn och en egen roll med olika rättigheter (Rättigheter specificeras i config.yml). För att få igång applikationen kan ursprungsvärdet användas.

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

    ``scp config/passwd <remote-user>@<server-adress/ip>:/<sökväg till dFlow på servern>/shared/config/passwd``

# Testa ifall capistrano är fullt och korrekt konfigurerat

För att testa konfigurationen kör deploy kommandot följt av ':check'. Detta utför ingenting, utan testar bara att git repositoriet går att komma åt, mappar går att skapa och att delade filer finns tillgängliga på servern.

    cap production deploy:check

# Produktionssätt DFlow

Kommandot 'cap production deploy' kommer att genomföra en produktionssättning enligt regelverket som är definierat i config/deploy/production.rb. Ifall santliga steg går igenom har scriptet fungerat, vissa felmeddelanden kan uppstå under scriptets gång, detta är normalt och inte kritiskt.

    cap production deploy


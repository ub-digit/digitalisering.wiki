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
``git clone git@github.com:ub-digit/dFlow.git``

HTTPS: 
``git clone https://github.com/ub-digit/dFlow.git``


## Skapa konfigurationsfil för capistrano
1. Gå till dFlow mappen

``cd dFlow``

2. Kopiera filen config/deploy/production.rb.sample till production.rb

``cp config/deploy/production.rb.sample config/deploy/production.rb``


3. Öppna filen och gör följande ändringar:
 1. Byt ut 'stagingserver.com' till den domän/IP som dFlow ska köras ifrån
 2. Byt ut 'user' till den användare som kör dFlow (Samma som under serverinstallationen lämpligen)
 3. Byt ut '/remote/path/to/app' till den absoluta sökvägen på servern där appen ska placeras.
 4. Byt ut 'user' i '/home/user/tmp' till den användare som ska köra dFlow.


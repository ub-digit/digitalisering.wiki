# Om DFlow_ember

Dflow_ember är en applikation som är utvecklad med javascipt-ramverket EmberJS. All kommunikation med DFlow sker via DFlows api, vilket innebär att det är fullt möjligt att bygga separata gränssnitt mot DFlow helt skilda från DFlow_ember.

# Deploy av DFlow_ember

För att kunna deploya DFlow_ember, behöver repositoriet klonas och kompileras, antingen på en lokal maskin eller på servern. Filerna som blir resultatet av kompileringen läggs sedan på produktionsservern, precis som en vanlig webbsida.

**Förutsättningar**

För att kompilera dFlow_ember behövs:

Node.js
NPM
Bower

**Installera Node.js**

Använd med fördel NVM (Node Version Manager)

Goda instruktioner finns här:

[https://www.digitalocean.com/community/tutorials/how-to-install-node-js-with-nvm-node-version-manager-on-a-vps#installation](https://www.digitalocean.com/community/tutorials/how-to-install-node-js-with-nvm-node-version-manager-on-a-vps#installation)

**OBS** Nedanstående instrultioner är för närvarande enbart testat med Node v0.12.4 , installera denna via nvm mha **nvm install 0.12.4** för att göra samma sak.

**Installera NPM**

    npm install -g npm

**Installera bower**

    npm install -g bower

**Installera ember-cli**

    npm install -g ember-cli

**Klona repositoriet**

1. Öppna en terminal
2. Gå till lämplig mapp
3. Klona repositoryt från git, via SSH eller HTTPS

    SSH: 
    git clone git@github.com:ub-digit/dFlow_ember.git

    HTTPS: 
    git clone https://github.com/ub-digit/dFlow_ember.git

**Installera dependencies**

    cd dFlow_ember
    npm install
    bower install

**Skapa konfigurationsfil**

    cp config/environment.js.sample config/environment.js

**Uppdatera konfigurationsfil**

I konfigurationsfilens 'production'-block ( if (environment === 'production') {), byt ut 'production-server.example.com' mot DFlows domännamn.

**Kompilera applikationen**

ember build --environment production

**Kopiera /dist katalogen**

Samtliga filer som nehövs för DFlow_ember finns nu i mappen /dist . Kopiera mappen till lämplig plats på servern, och konfigurera en apache-site att gå mot den katalogen.

**Skapa site**

Skapa filen /etc/apache2/sites-available/dflow_ember.conf

Mall-data:

    <VirtualHost *:80>
     ServerName dflow.jc.ub.gu.se       
     DocumentRoot /data/dFlow_ember               
     <Directory /data/dFlow_ember>         
       # This relaxes Apache security settings.
       AllowOverride all
       # MultiViews must be turned off.
       Options -MultiViews
       # Uncomment this if you're on Apache >= 2.4:
       Require all granted
     </Directory>
    </VirtualHost>

Byt ut ServerName(domännamn), DocumentRoot(innehållet i dist katalogen) och Directory(innehållet i dist katalogen) så det matchar era förutsättningar.

**Aktivera siten**

    sudo a2ensite dflow_ember.conf

**Ladda om apache**

    sudo service apache2 reload

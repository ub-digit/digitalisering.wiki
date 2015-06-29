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

**Installera NPM**

    npm install -g npm

**Installera bower**

    npm install -g bower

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
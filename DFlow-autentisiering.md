Autentisieringen i DFlow bygger på vissa definierade rättigheter som via konfigurationsfil knyts till en roll. Rollen kan sedan kopplas mot en enskild användare, eller en api-nyckel. På så vis separeras olika behörighetsnivåer.

# Rättigheter
De rättigheter som är specificerade i DFlow i nuläget är följande:

* view_users - Rätt att se användare samt användarinformation
* manage_users - Rätt att skapa, redigera och radera användare
* view_tree - Rätt att se trädstrukturen
* manage_tree - Rätt att skapa, redigera och radera trädstrukturen
* manage_tree_root - Rätt att skapa redigera och radera kataloger under trädstrukturens topp.
* manage_jobs - Rätt att skapa, redigera och radera jobb.

# Roller
Roller anges i config/config.yml

Standarduppsättningen ser ut enligt följande:

    user_roles:
    7   -
    8     name: ADMIN
    9     rights:
    10       - view_users
    11       - manage_users
    12       - view_tree
    13       - manage_tree
    14       - manage_tree_root
    15       - manage_jobs
    16   -
    17     name: GUEST
    18     rights:
    19       - view_tree
    20     unassignable: true
    21   -
    22     name: OPERATOR
    23     rights:
    24       - view_tree
    25       - manage_tree
    26       - manage_jobs

För att skapa en ny roll, lägg helt enkelt till en i listan med ett antal rättigheter.

**PS** Unassignable betyder i konfigurationen att rollen inte går att ange för exempelvis en användare. Detta för att kunna generera en lista på giltiga roller i ett gränssnitt t.ex.

# Användare

Ifall en autentisieringstjänst finns tillgänglig, kan existerande användare skapas via gränssnitt eller api. I annat fall måste användaren läggas till i config/passwd. Default-värdet ger inloggningmöjlighet för admin/admin.

För att lägga till en användare i passwd, kör scriptet add_user.rb `ruby add_user.rb` från utvecklingmiljön. Därefter ges möjlighet att ange namn, användarnamn, roll, epost och lösenord. Informationen struktureras därefter i config/passwd så att filen kan läggas på servern. När DFlow startas om kommer eventuella borttagna användare att försvinna från databasen, samt nya läggas till.

# API-nycklar
DFlow kan konfigureras mot valfritt antal API-nycklar, vardera knuten till en behörighetsroll samt ett användarnamn. Även ifall samma behörighet ska användas kan det vara lämpligt att använda olika nycklar för olika applikationer, dels för den dagen då en applikation ska ha annan access, men även för att kunna se i loggarna vilken applikation som anropat systemet.

Konfigurationen finns i `config/config_secret.yml`, och ser till en början ut så här:

    2 api_key_users:
    3   -
    4     username: test_key_user
    5     name: Test key User
    6     role: API_KEY
    7     api_key: test_key
    8   -
    9     username: dscript_user
    10     name: Script User
    11     role: API_KEY
    12     api_key: script_user_key

För att skapa en ny api-nyckel, lägg bara till ett objekt i listan. 

För att göra anrop med api-nyckel skickas nyckeln med på formatet: `api-key=<nyckel>`
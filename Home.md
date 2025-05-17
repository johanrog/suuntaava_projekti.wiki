# Tehtävät 4 ja 5

Tehtävissä 4 ja 5 oli tarkoitus tehdä sovellus joka syöttää mittausdataa tietokantaan ja julkaista se pilvipalveluun. Lisäksi tuli tehdä CI/CD pipeline ja ylläpito sekä dokumentaatio esim. GitHubiin.

## Johdanto

Tein Rust-sovelluksen joka kirjoittaa mqtt-dataa InfluxDB-tietokantaan. Lisäksi se sisältää pienen HTTP-palvelimen, joka ilmoittaa tietokanta-kirjoituksen statuksen (päällä tai pois), linkin Grafanan dashboardiin ja näyttää viimeisimmän vastaanotetun mittauksen tiedot. Tietokantaan kirjoituksen voi estää tai sallia HTTP POST-pyynnöllä. Sovelluksen tarvitsemat tiedot kuten mqtt-brokerin URL, tietokannan URL ja API-token jne. määritellään config.json tiedostossa, jota ilman sovellus ei toimi. Kuvakaappaus sovelluksen tuottamasta HTTP-dokumentista:

![Kuvakaappaus sovelluksen tuottamasta sivusta](https://github.com/user-attachments/assets/4aef17e7-7b0e-40b1-9f9a-772ddcc1264f)

Tein sovelluksen Rust-kielellä, koska olen opetellut sitä omalla ajallani ja ajattelin että voisin hieman tutustua async-Rustiin. Käytin DigitalOceania PaaS-alustana koska halusin opintojakson jälkeen testata jotain alustaa omiin projekteihini, ja DigitalOceanilta sai jonkin verran ilmaista käyttöaikaa. 


## Sovellus

Sovelluksen lähdekoodi on kahdessa tiedostossa, joista request_handler.rs sisältää HTTP-pyyntöjen käsittelyn ja main.rs kaiken muun eli mqtt-clientin ja HTTP-palvelimen luonnin ja käynnistyksen.

Mqtt-clientinä käytettiin [rumqttc](https://crates.io/crates/rumqttc)-kirjastoa. Alunperin kokeilin mqrstt-kirjastoa, mutta brokerin vaihdon jälkeen se ei enää jostain syystä vastaanottanut viestejä. Luulen että se johtuu siitä että mqrstt tukee ainoastaan MQTT v5:ttä, kun rumqttc tukee sekä v3:a ja v5:ttä. Nykyinen implementaationi vaatisi vielä testausta, vaikuttaa siltä että yhteyden katketessa topicin tilaus ei aina uudelleenaktivoidu.

InfluxDB-tietokantaan kirjoittaminen tapahtuu [influxdb2](https://crates.io/crates/influxdb2)-kirjastolla. Tässäkin jouduin kokeilemaan kahta kirjastoa, kun ensimmäinen ei jostain syystä toiminut. Ongelmana on ainakin osittain että InfluxDB:n pilvi-versio käyttää InfluxDB:n versiota 3, kun taas Rust-kirjastot tukevat versiota 2. Periaatteessa on olemassa myös 'virallinen' Rust InfluxDB-client, koska InfluxDB Core on nykyisin kirjoitettu Rustilla, mutta sitä ei ole julkaistu crates.io-sivustolle enkä nopeasti kokeilemalla saanut [GitHub-versiota](https://github.com/influxdata/influxdb/tree/main/influxdb3_client) käännettyä, joten en kokeillut sitä sen enempää.

HTTP-palvelinkirjastona käytin [hyperiä](https://crates.io/crates/hyper). Käytin tahallani hieman vanhempaa versiota, koska influxdb2-kirjastolla oli se riippuvuutena ja tällä tavoin vältyin sisällyttämästä kahta eri versiota.

JSON-datan deserialisointiin käytettiin [serde](https://crates.io/crates/serde) ja [serde-json](https://crates.io/crates/serde_json)-kirjastoja ja async-runtimena [tokio](https://crates.io/crates/tokio)-kirjastoa.

Sovelluksen vaatimat tiedot määritellään config.json-tiedostossa, joka on seuraavan muotoinen:
```json
{
  "mqtt_broker": "",
  "mqtt_topic": "",
  "mqtt_user": "",
  "mqtt_password": "",
  "db_url": "",
  "db_org": "",
  "db_bucket": "",
  "db_token": "",
  "db_measurement": "",
  "graph_url": "",
  "write_password": ""
}
```

Linkki visualisointeihin annetaan graph\_url:lla. write\_password määrittelee salasanan joka pitää antaa POST-pyynnön yhteydessä kun tietokannan kirjoitus-statusta haluaa muuttaa. POST-komennossa tieto annetaan myös JSON-muodossa:
```json
{
  "writes_enabled":true, 
  "password":""
}
```

GitHub-arkisto sisältää Node-RED flows.json-tiedoston, jonka ajamalla voidaan tietokannan kirjoitus-statusta vaihdella. 

![Node-RED remote control flow](https://github.com/user-attachments/assets/b71dbe1c-5e5b-48d1-85dd-d8ffe8a10d84)

Flow vaatii node-red-dashboard -paketin. POST-pyyntöjä voi tietysti myös lähettää muilla tavoin, esim. `curl`illa
```
curl -d '{"writes_enabled":true, "password":""}' -H "Content-Type: application/json" -X POST http://****.com/
```
Jos pyyntö meni onnistuneesti läpi, palvelin vastaa kirjoitus-statuksen tilalla.

## GitHub

GitHubiin luotiin tili ja uusi arkisto (repository). Rustin `cargo new`-komento, jolla tyypillisesti uusi Rust-projekti luodaan tekee git-arkiston, joten erillistä `git init`-komentoa ei tarvittu. Paikallinen git-arkisto ladattiin GitHubiin komennoilla
```
git config user.name johanrog
git config user.email ****
git add -A
git commit -m 'Initial commit'
git branch -M main
git remote add origin https://github.com/johanrog/suuntaava_projekti.git
git push -u -f origin main
```
Tässä vaiheessa huomattiin että autentikointi GitHub-salasanalla ei enää toimi, vaan pitää käyttää tokenia. Sellainen luotiin, jonka jälkeen arkiston päivitys onnistui.

## Dockerfile

Dockerfilen rakenne perustuu [tähän](https://dev.to/rogertorres/first-steps-with-docker-rust-30oi) esimerkkiin. Rustin docker-imageista tulee helposti gigatavujen kokoisia, mihin auttaa monivaiheinen rakenne, eli sovellus käännetään yhdessä vaiheessa, josta käännetty sovellus kopioidaan lopulliseen imageen, joka käyttää mahdollisimman 'laihaa' käyttöjärjestelmää, ilman Rustin toolchainia tai muita työkaluja.

Huomasin että perus rust:1.86-image ei toiminut yhdessä viimeisen vaiheen debian:bullseye-slim -imagen kanssa, vaan oli käytettävä rust:1.86.0-slim-bullseye -imagea. Lisäksi kumpaankin imageen piti asentaa niistä puuttuvia, SSL:ään liittyviä paketteja, käännösvaiheessa libssl-dev ja pkg-config ja viimeisessä vaiheessa ca-certificates. Lopullisen docker-imagen koko on alle 100 megatavua, verrattuna yksivaiheisen Dockerfilen n. 1,9 gigatavuun.

Sovelluksen tarvitsema config.json-tiedosto luetaan build argumenttina, jossa se on base64-muodossa. Argumentista tiedosto dekoodataan JSON-muotoon, ja kirjoitetaan tiedostoon. En ole varma onko base64-koodaus tässä tarpeen, vai voisiko argumentin antaa suoraan JSON-muodossa, mutta ainakin se toimii näin.

Testasin ensiksi että Dockerfile ja sen tuottama image toimivat omalla koneella, tosin siinä vaiheessa minulla oli vielä config.json oikeana tiedostona, ei build argumenttina. Config.json-tiedoston muuttaminen build argumentiksi oli oikeastaan ainoa muutos jonka jouduin tekemään DigitalOceania-deploymentiä varten.

## Platform-as-a-Service

DigitalOceanin App Platformin käyttöönotto sujui helposti. Tilin luomisen jälkeen määriteltiin GitHub-tili ja -arkisto jota halutaan seurata, alustan tehokkuus (tässä tapauksessa pienin mahdollinen, 1 jaettu suoritin, 512 Mt muistia) ja dockerin tarvitsemat muuttujat. Sovelluksen voi myös määritellä YAML-tiedostona, tässä tapauksessa asetukset tehtiin kuitenkin DigitalOceanin verkkosivujen kautta. Sovelluksen määritelmä (CONFIG_JSON_KEY poistettu):

```yaml
alerts:
- rule: DEPLOYMENT_FAILED
- rule: DOMAIN_FAILED
envs:
- key: CONFIG_JSON_KEY
  scope: RUN_AND_BUILD_TIME
  value: ****
features:
- buildpack-stack=ubuntu-22
ingress:
  rules:
  - component:
      name: suuntaava-projekti
    match:
      path:
        prefix: /
name: suuntaava-projekti
region: ams
services:
- dockerfile_path: /Dockerfile
  github:
    branch: main
    deploy_on_push: true
    repo: johanrog/suuntaava_projekti
  http_port: 8080
  instance_count: 1
  instance_size_slug: apps-s-1vcpu-0.5gb
  name: suuntaava-projekti
  source_dir: /
```

Käynnistetyn sovelluksen voi tarvittaessa uudelleenkäynnistää, jos se esim. on kaatunut tai muuten joutunut toimimattomaan tilaan. Sovelluksen voi myös arkistoida, jolloin se poistetaan käytöstä ja sovelluksen URL:ssa näytetään sivu jonka asetuksissa voi määritellä. Sovelluksen voi tietysti myös poistaa kokonaan.

Uuden version julkaiseminen on yksinkertaista, uusi versio rakennetaan ja käynnistetään automaattisesti aina kun seurattuun GitHub-arkistoon julkaistaan. Eli esimerkiksi

```
git add -A
git commit -m 'Added a reconnection delay'
git push origin main
```

jonka jälkeen annetaan GitHub-tilin nimi ja token sopivilla oikeuksilla. DigitalOceanilla on myös komentorivisovellus `doctl` jolla voi etähallinnoida sovelluksia. Sen käyttöä varten pitää luoda token riittävillä oikeuksilla. `doctl` otettiin käyttöön komennoilla
```
doctl auth init --context suuntaava
doctl auth switch --context suuntaava
```
Sovelluksen ajonaikaisia lokeja voi tarkastella komennolla
```
doctl apps logs suuntaava-projekti --tail 10
```
![Run time log](https://github.com/user-attachments/assets/a500866b-ab0c-4fd8-af1c-406564f24161)

Sovelluksen voi tuhota komennolla `doctl apps delete \<app id\>` ja luoda uuden komennolla `doctl apps create`, jolle voi antaa sovelluksen määritelmän YAML-tiedostona.

## Yhteenveto

Rustin käyttö mqtt-viestien välittämiseen tietokantaan sujui kohtalaisen helposti, tosin tuntuu että mqtt- ja influxDB-kirjastoissa olisi vielä parantamisen varaa. Rust ei luultavasti ole kovinkaan yleinen kieli esim. kiinteistöautomaation alalla tai kotiautomaation harrastajien joukossa, joten kehittäjiä ei ole yhtä paljon kuin esim. Node.js-puolella.

Parannettavaa sovelluksessani olisi paljon, erityisesti liittyen erilaisista verkkovirheistä selviytymiseen ja tietoturvaan. Oikeaa käyttöä ajatellen tietokantaan kirjoituksen estäminen POST-pyynnöllä on ihan kätevää, mutta GET-pyyntöihin vastaaminen http-dokumentilla on ehkä hieman turhaa. Toisaalta sovelluksen tilan tarkastaminen ilman palvelutarjoajan sivuille kirjautumista on ihan kätevää. Voisi myös olla kätevää jos esim. brokerin topicia tai tietokannan taulukkoa voisi vaihtaa etänä POST-pyynnöllä.

Integraatiotestauksen lisääminen Rust-projektiin on periaatteessa [helppoa](https://doc.rust-lang.org/rust-by-example/testing/integration_testing.html). Projektiin tehdään tests-hakemisto, johon lisätään tiedosto joka sisältää halutut testi-funktiot, ja ajetaan `cargo test`. Tässä projektissa testaamista hankaloittaa se että olisi hyvä ajaa omaa mqtt-brokeria, jotta voisi testata erilaisia virhetilanteita.

Dockerin käyttö sujui loppujen lopuksi aika sujuvasti, kuvittelin aloittaessani että se vaatisi enemmän virittelyä. Build argumentin määrittely base64-muodossa DigitalOceanissa aiheutti hieman päänvaivaa, jostain syystä siihen tuli ylmääräisiä rivinvaihtoja, mistä syystä base64-dekoodaus ei toiminut. Echoamalla build argumentin Dockerfilessa huomasin kuitenkin virheen nopeasti.
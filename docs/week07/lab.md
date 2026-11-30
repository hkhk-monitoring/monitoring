---
tags:
  - Monitooring
  - Telegraf
  - InfluxDB
  - Grafana
  - Praktikum
---

# Praktikum: andurid saadavad andmed

N5-s ja N6-s küsis Prometheus serveritelt mõõdikuid, see on küsimise mudel (pull). Täna on andmed teistsugused: ilmajaamad ja andurid, mis saadavad väärtusi ise, see on saatmise mudel (push). Lisad `proxmox1` Compose'i projekti InfluxDB 3, MQTT vahendaja Mosquitto ja Telegrafi. Telegraf loeb Ilmateenistuse 150 ilmajaama vaatlusi ja võtab vastu `proxmox2` ja `proxmox3` andurite sõnumid. Grafanas on lõpus temperatuuri graafik ja Eesti kaart ilmajaamadega.

Telegrafi, InfluxDB ja Grafana komplekti nimi on TIG. Viimases osas peatad ühe anduri ja vaatad, kuidas saatmise mudelis vaikivat seadet märgata.

**Edenemine:** laboritahvel <http://192.168.125.187:8092/> (VPN-iga).

??? abstract "Õpiväljundid"
    Pärast loengut ja praktikumi oskad:

    1. käivitada InfluxDB 3 Compose'i projektis, luua tokeni ja andmebaasi säilitusajaga;
    2. kirjutada reaprotokolli rea käsitsi ja küsida andmeid SQL-iga;
    3. seadistada Telegrafi lugema avaandmeid veebist ja sõnumeid MQTT vahendajalt;
    4. saata andurite sõnumeid MQTT kaudu ja paigaldada saatja Ansible'iga;
    5. lisada Grafanasse InfluxDB andmeallika ning teha graafiku ja kaardi;
    6. leida SQL-iga seadme, mis on andmete saatmise lõpetanud.

??? note "Tabel 7.8. Sõnastik"
    | Eesti keeles | Inglise keeles | Praktikumis |
    |---|---|---|
    | küsimine, saatmine | pull, push | Prometheus küsib, andurid saadavad |
    | mõõtmine | measurement, point | üks rida InfluxDB-s; Prometheuse **mõõdik** (metric) on aegrida nimega, näiteks `node_memory_MemAvailable_bytes` |
    | tabel | table, measurement | `ilm`, `kliima`, `home`; SQL-is tabel, InfluxQL-is ja Grafanas measurement |
    | silt, väli | tag, field | silt `jaam`, `masin`; väljad `temperatuur`, `niiskus` |
    | reaprotokoll | line protocol | InfluxDB sisendi vorming, `tabel,sildid väljad aeg` |
    | säilitusaeg | retention period | käsu võti `--retention-period`, vanemaid ridu vastu ei võeta |
    | token | token | InfluxDB õigus, fail `saladus/influx.env` |
    | vahendaja | broker | Mosquitto, port 1883 |
    | teema | topic | `andurid/proxmox2/kliima` |
    | andmeköide | volume | Dockeri köide `influxdb-data` |
    | andur | sensor | seade, mis mõõdab; praktikumis jäljendab seda skript `saatja.sh` |

<figure markdown="span">
  ![Ilmateenistuse veebiserver internetis, sellelt loeb Telegraf XML-i iga 10 minuti järel. proxmox2 ja proxmox3 andurid saadavad sõnumi MQTT-ga Mosquittole pordil 1883 proxmox1-s. Telegraf tellib Mosquittolt teemad andurid ja kirjutab kõik InfluxDB-sse pordil 8181. Grafana pordil 3000 küsib InfluxDB-lt SQL-i ja InfluxQL-iga](../images/n07_topoloogia.svg)
  <figcaption>Joonis 7.16. Praktikumi andmete teekond (Talvik, 2026).</figcaption>
</figure>

Esimesed failid on näidatud tervikuna, järgmised kirjutad nõuete järgi ise. Näidislahendus on kokkuvolditud plokis. Kui tuleb veateade, ava plokk, mis algab sõnaga **Kui**.

## Osa 1 · Repositoorium ja algseis

Kasutatavad versioonid on InfluxDB 3.12.3 Core ja Telegraf 1.40. Prometheus ja Grafana jäävad N6 versioonidele.

Ava Classroom 50 link ([Praktikum 7 - Andurid saadavad andmed](https://classroom50.org/hkhk-monitoring/it24-monitooring/assignments)) ja klooni oma repositoorium:

```bash
git clone <sinu-repo-URL>
cd <repo-kaust>
ls -a konf
```

??? success "Oodatav tulemus"
    ```text
    .  ..  alus  .gitkeep
    ```

    Kaustas `konf/alus/` on Prometheuse ja Grafana näidisfailid neile, kelle N6 Grafana ei tööta. Fail `.gitignore` hoiab kausta `saladus/` repositooriumist väljas.

Kontrolli, et N6 tulemus töötab: Prometheus vastab, mõlemad node_exporterid on olekus `up` ja Grafana vastab.

```bash
ssh proxmox1 "cd ~/prometheus && docker compose ps"
ssh proxmox1 "curl -fsS localhost:9090/api/v1/targets" | grep -o '"health":"[a-z]*"'
ssh proxmox1 "curl -fsS localhost:3000/api/health"
```

??? success "Oodatav tulemus"
    Konteinerid `prometheus` ja `grafana` on olekus `Up`, väljundis on kolm rida `"health":"up"` ja Grafana vastus sisaldab `"database": "ok"`.

??? warning "Kui N6 Grafana ei tööta või kausta `~/prometheus` pole"
    Kui node_exporter puudub, paigalda see playbook'iga nagu N5 osas 4:

    ```bash
    ansible-galaxy collection install ansible.posix
    ansible-playbook -i proxmox2,proxmox3, konf/alus/node_exporter.yml
    ```

    Kopeeri näidisfailid kausta `konf/`. Asenda failis `konf/config/prometheus.yml` kohad `<proxmox2-IP>` ja `<proxmox3-IP>` masinate aadressidega (`ssh proxmox2 hostname -I`) ja käivita:

    ```bash
    cp -r konf/alus/compose.yaml konf/alus/config konf/alus/grafana konf/
    ssh proxmox1 "mkdir -p ~/prometheus"
    scp -r konf/compose.yaml konf/config konf/grafana proxmox1:prometheus/
    ssh proxmox1 "cd ~/prometheus && docker compose up -d"
    ```

    Jäta järgmise sammu kopeerimiskäsk vahele, sest failid on juba repositooriumis.

Kogu Compose'i projekt peab olema repositooriumis. Kopeeri N6 failid `proxmox1`-st kausta `konf/`:

```bash
scp proxmox1:prometheus/compose.yaml konf/
scp -r proxmox1:prometheus/config proxmox1:prometheus/grafana konf/
ls konf
```

??? success "Oodatav tulemus"
    Kaustas `konf/` on `compose.yaml` ning kaustad `config` ja `grafana`. Kui N6-s tegid ka Alertmanageri ja töölaua kaustad, kopeeri needki (`scp -r proxmox1:prometheus/alertmanager konf/`), et Compose'i fail ja kaustad oleksid koos.

InfluxDB, Mosquitto ja Telegraf vajavad kokku umbes 300 MB mälu. Kontrolli, et `proxmox1`-s on veerus `available` vähemalt 600 MB:

```bash
ssh proxmox1 "free -h"
```

Kui mälu on vähem, peata N2 Zabbix: `ssh proxmox1 "cd ~/zabbix && docker compose stop"`.

## Osa 2 · InfluxDB

InfluxDB töötab samas Compose'i projektis. Andmed hoiab see andmeköites, et need jääksid alles ka siis, kui konteiner luuakse uuesti ([Install InfluxDB 3 Core](https://docs.influxdata.com/influxdb3/core/install/)).

### 2.1 Teenus

Lisa faili `konf/compose.yaml` teenus `influxdb3`:

???+ example "Failiosa: teenus influxdb3"
    ```yaml
      influxdb3:
        image: influxdb:3.12.3-core
        command:
          - influxdb3
          - serve
          - --node-id=proxmox1
          - --object-store=file
          - --data-dir=/var/lib/influxdb3
        ports:
          - "127.0.0.1:8181:8181"
        volumes:
          - influxdb-data:/var/lib/influxdb3
        restart: unless-stopped
    ```

Lisa `influxdb-data` ka faili lõpus olevasse plokki `volumes:`. Port on esialgu avatud ainult `proxmox1` sees (`127.0.0.1`). Kuni administraatori tokenit pole, annab InfluxDB selle igaühele, kes tokenit küsib. Kes selle saab, saab Processing Engine'i kaudu serveris koodi käivitada ([Set up InfluxDB 3 Core](https://docs.influxdata.com/influxdb3/core/get-started/setup/)). Võrku avad pordi pärast tokeni loomist. Võti `--object-store=file` tähendab, et andmed on kettal kaustas `--data-dir`. Suures paigalduses võivad need olla S3-sarnases objektihoidlas.

Kopeeri failid `proxmox1`-sse ja käivita:

```bash
scp konf/compose.yaml proxmox1:prometheus/
ssh proxmox1 "cd ~/prometheus && docker compose up -d && docker compose ps"
ssh proxmox1 "cd ~/prometheus && docker compose logs influxdb3 | tail -5"
```

??? success "Oodatav tulemus"
    Konteiner `prometheus-influxdb3-1` on olekus `Up` ja veerus `PORTS` on `127.0.0.1:8181->8181/tcp`.

??? warning "Kui konteiner taaskäivitub korduvalt"
    Vaata logi tervikuna: `ssh proxmox1 "cd ~/prometheus && docker compose logs influxdb3"`. Kui logis on `permission denied`, kontrolli, et andmeköide on nimega köide (`influxdb-data:`), mitte kaust (`./influxdb-data:`).

### 2.2 Token

InfluxDB 3 vastab ainult tokeniga päringutele. Esimene token on administraatori token, mida näidatakse ainult üks kord ([Admin token](https://docs.influxdata.com/influxdb3/core/admin/tokens/admin/)). Järgmine käsk loob tokeni ja kirjutab selle kohe `proxmox1` faili `~/prometheus/saladus/influx.env`, nii et see ei jõua sinu ekraanile ega käsuajalukku:

```bash
ssh proxmox1 'cd ~/prometheus && mkdir -p saladus && umask 077 && t=$(docker compose exec -T influxdb3 influxdb3 create token --admin | grep -o "apiv3_[^ ]*" | head -1) && echo "INFLUX_TOKEN=$t" > saladus/influx.env && wc -c saladus/influx.env'
```

??? success "Oodatav tulemus"
    Väljundis on number umbes 100 ja faili nimi. Kui number on 13, jäi token tühjaks.

??? warning "Kui number on 13 või käsk annab vea"
    Vaata, mida InfluxDB vastas: `ssh proxmox1 "cd ~/prometheus && docker compose exec -T influxdb3 influxdb3 create token --admin"`. Kui vastus on, et administraatori token on juba olemas, siis on see varem loodud ja kadunud. Kustuta InfluxDB andmed ja alusta osast 2.1 uuesti:

    ```bash
    ssh proxmox1 "cd ~/prometheus && docker compose rm -sf influxdb3 && docker volume rm prometheus_influxdb-data && docker compose up -d influxdb3"
    ```

Kõik järgmised käsurea päringud kasutavad sama tokenit. InfluxDB käsurida loeb tokeni keskkonnamuutujast `INFLUXDB3_AUTH_TOKEN`. Et seda ei peaks iga kord kirjutama, tee `proxmox1`-sse väike skript `~/prometheus/iq`:

???+ example "Fail `konf/iq`"
    ```bash
    #!/bin/bash
    # InfluxDB käsurida proxmox1 konteineris, token failist saladus/influx.env
    cd ~/prometheus || exit 1
    . saladus/influx.env
    exec docker compose exec -T -e INFLUXDB3_AUTH_TOKEN="$INFLUX_TOKEN" influxdb3 influxdb3 "$@"
    ```

```bash
scp konf/iq proxmox1:prometheus/
ssh proxmox1 "chmod +x ~/prometheus/iq && ~/prometheus/iq show databases"
```

??? success "Oodatav tulemus"
    Tabel, kus on üks rida `_internal`. Sinu andmebaasi veel ei ole.

Nüüd on token olemas ja ilma selleta InfluxDB päringutele ei vasta. Muuda failis `konf/compose.yaml` teenuse `influxdb3` port kujule `"8181:8181"`, et Telegraf saaks `proxmox2`-st ja `proxmox3`-st andmeid saata. Kopeeri fail ja loo konteiner uuesti:

```bash
scp konf/compose.yaml proxmox1:prometheus/
ssh proxmox1 "cd ~/prometheus && docker compose up -d influxdb3 && docker compose ps influxdb3"
```

??? success "Oodatav tulemus"
    Veerus `PORTS` on `0.0.0.0:8181->8181/tcp`. Token jääb kehtima, sest see on andmeköites.

### 2.3 Andmebaas säilitusajaga

Loo andmebaas `seire`, mille andmeid hoitakse 30 päeva ([Create a database](https://docs.influxdata.com/influxdb3/core/reference/cli/influxdb3/create/database/)):

```bash
ssh proxmox1 "~/prometheus/iq create database --retention-period 30d seire"
ssh proxmox1 "~/prometheus/iq show databases"
```

??? success "Oodatav tulemus"
    Loendis on `_internal` ja `seire`.

## Osa 3 · Üks rida käsitsi

Enne Telegrafi kirjuta üks rida ise. Nii näed, mida Telegraf ja andurid hiljem pidevalt teevad. Rea saadab `curl` InfluxDB kirjutamise aadressile, token on päises `Authorization` ([Write line protocol](https://docs.influxdata.com/influxdb3/core/write-data/http-api/v3-write-lp/)):

```bash
ssh proxmox1 '. ~/prometheus/saladus/influx.env && curl -sS -w "%{http_code}\n" -X POST "localhost:8181/api/v3/write_lp?db=seire" -H "Authorization: Bearer $INFLUX_TOKEN" --data-raw "katse,ruum=PH-301 temperatuur=21.5"'
```

**Ennusta:** reas ei ole aega. Mis aja saab rida andmebaasis?

??? success "Oodatav tulemus"
    Vastus on `204`, mis tähendab, et rida on kirjutatud ja sisu vastuses ei ole. Aeg on see hetk, kui InfluxDB rea vastu võttis.

Küsi rida SQL-iga tagasi:

```bash
ssh proxmox1 "~/prometheus/iq query --database seire 'SELECT * FROM katse'"
```

??? success "Oodatav tulemus"
    Tabelis on veerud `ruum`, `temperatuur` ja `time` ning üks rida. Tabelit `katse` sa ei loonud, see tekkis esimese reaga.

??? warning "Kui vastus on 401"
    Token puudub või on vale. Kontrolli, et fail `saladus/influx.env` on olemas ja rida algab `INFLUX_TOKEN=apiv3_`: `ssh proxmox1 "cut -c1-20 ~/prometheus/saladus/influx.env"`.

Kirjuta käsitsi veel kaks rida: üks sama sildiga ja teine sildiga `ruum=serveriruum`. Küsi siis keskmine temperatuur iga ruumi kohta.

??? example "Näidislahendus"
    Mitu rida võib saata ühe päringuga, iga rida eraldi real (`$'...\n...'`) või mitme `curl` käsuga.

    ```sql
    SELECT ruum, avg(temperatuur) AS keskmine FROM katse GROUP BY ruum
    ```

## Osa 4 · Näidisandmed

Enne tegelike andmete kogumist kasuta valmis andmeid. InfluxData pakub näidisandmeid reaprotokolli failidena ([Sample data](https://docs.influxdata.com/influxdb3/core/reference/sample-data/)). Kaks neist on andurite andmed:

- `home-sensor-data.lp`: köögi ja elutoa andurid, iga tunni temperatuur (`temp`), niiskus (`hum`) ja vingugaasi (CO) tase (`co`) ühe päeva jooksul;
- `bay-area-weather.lp`: kolme San Francisco lahe ääres asuva lennujaama ilmajaama päevased andmed aastatest 2020–2022, temperatuur Fahrenheiti kraadides.

### 4.1 Andmebaas ilma säilitusajata

Andmed on aastatest 2020–2022. Andmebaasi `seire` säilitusaeg on 30 päeva.

**Ennusta:** mis juhtub, kui kirjutad 2022. aasta rea andmebaasi `seire`?

```bash
ssh proxmox1 '. ~/prometheus/saladus/influx.env && curl -sS -w "\n%{http_code}\n" -X POST "localhost:8181/api/v3/write_lp?db=seire" -H "Authorization: Bearer $INFLUX_TOKEN" --data-raw "katse,ruum=PH-301 temperatuur=20 1641024000000000000"'
```

??? success "Oodatav tulemus"
    Vastuses on veateade ja kood ei ole `204`: rida on vanem kui säilitusaeg ja InfluxDB ei võta seda vastu. Säilitusaeg ei kustuta ainult vanu andmeid, vaid ei lase neid ka kirjutada.

Näidisandmete jaoks loo andmebaas `naidis`, kus säilitusaega ei ole. Andmebaasi nimes on ainult ladina tähed ilma täppideta, sest neid kirjutatakse käskudes ja aadressides:

```bash
ssh proxmox1 "~/prometheus/iq create database --retention-period none naidis"
```

### 4.2 Andmed sisse

Laadi failid `proxmox1`-sse ja saada need InfluxDB-le. Võti `precision=auto` tähendab, et InfluxDB tunneb ajatempli täpsuse ise ära: kodu andurite failis on sekundid, ilmaandmete failis nanosekundid.

```bash
ssh proxmox1 'cd /tmp && for f in home-sensor-data bay-area-weather; do curl -sSO https://docs.influxdata.com/downloads/$f.lp; done && wc -l home-sensor-data.lp bay-area-weather.lp'
ssh proxmox1 '. ~/prometheus/saladus/influx.env && for f in home-sensor-data bay-area-weather; do curl -sS -w "$f %{http_code}\n" -X POST "localhost:8181/api/v3/write_lp?db=naidis&precision=auto" -H "Authorization: Bearer $INFLUX_TOKEN" --data-binary @/tmp/$f.lp; done'
```

??? success "Oodatav tulemus"
    Failides on 26 ja umbes 3300 rida. Mõlema faili kood on `204`.

```bash
ssh proxmox1 "~/prometheus/iq query --database naidis 'SELECT count(*) FROM home'"
ssh proxmox1 "~/prometheus/iq query --database naidis 'SELECT count(*) FROM weather'"
```

### 4.3 Päringud

Kirjuta kolm päringut. Esimene on näidatud, kaks järgmist kirjuta ise.

1. Millal oli köögis vingugaasi tase kõige kõrgem?

    ```sql
    SELECT time, room, co FROM home ORDER BY co DESC LIMIT 3
    ```

2. Iga lennujaama keskmine temperatuur Celsiuse kraadides kogu perioodi kohta, ühe komakohaga. Fahrenheitist saad Celsiuse valemiga `(F - 32) * 5 / 9`.
3. San Francisco iga kuu keskmine temperatuur Celsiuse kraadides 2022. aastal, järjestatud kuu järgi. Funktsioon `date_bin(INTERVAL '1 month', time)` ei sobi, sest kuud on eri pikkusega. Kasuta funktsiooni `date_trunc('month', time)` ([SQL time functions](https://docs.influxdata.com/influxdb3/core/reference/sql/functions/time-and-date/)).

??? example "Näidislahendus"
    ```sql
    SELECT location, round(avg((temp_avg - 32) * 5 / 9), 1) AS keskmine
    FROM weather GROUP BY location
    ```

    ```sql
    SELECT date_trunc('month', time) AS kuu, round(avg((temp_avg - 32) * 5 / 9), 1) AS keskmine
    FROM weather
    WHERE location = 'San Francisco' AND time >= '2022-01-01' AND time < '2023-01-01'
    GROUP BY kuu ORDER BY kuu
    ```

Salvesta kolmanda päringu tulemus:

```bash
ssh proxmox1 "~/prometheus/iq query --database naidis \"<päring 3>\"" > logid/n7-naidis.txt
cat logid/n7-naidis.txt
```

??? success "Oodatav tulemus"
    12 rida, iga kuu kohta üks. Kõige soojem on sügis, mitte suvi: San Franciscos on suvel jahe udu.

## Osa 5 · Ilmajaamad

Keskkonnaagentuur avaldab Eesti ilmajaamade viimased vaatlused XML-failina ([Ilmateenistuse avaandmed](https://www.ilmateenistus.ee/teenused/ilmainfo/eesti-vaatlusandmed-xml/)). Iga jaama kohta on seal nimi, asukoht, temperatuur, niiskus, tuul ja rõhk. Vaatlused uuenevad kord tunnis. Need on tegelike andurite andmed ja just selliste andmete jaoks on InfluxDB tehtud.

### 5.1 Andmed käsitsi

Vaata enne Telegrafi, mis kujul andmed on:

```bash
curl -s https://www.ilmateenistus.ee/ilma_andmed/xml/observations.php | head -25
```

??? success "Oodatav tulemus"
    Juurelement `<observations timestamp="...">`, mille sees on iga jaama kohta plokk `<station>`. Ajatempel on Unixi aeg sekundites. Mõnel jaamal on osa välju tühjad, näiteks `<airtemperature></airtemperature>`, sest seal seda andurit ei ole.

**Ennusta:** mis juhtuks, kui tühja temperatuuri tahaks salvestada arvuna?

??? success "Vastus"
    Tühjast tekstist ei saa arvu. Telegraf annaks väärtuse NaN (not a number) ja InfluxDB lükkaks rea tagasi. Seepärast valitakse järgmises sammus ainult jaamad, kus temperatuur ja niiskus on olemas.

### 5.2 Telegrafi seadistusfail

Telegraf töötab `proxmox1`-s samas Compose'i projektis ja kirjutab InfluxDB-sse konteinerite võrgu kaudu. XML-ist väärtuste võtmiseks kasutab Telegraf XPath-avaldisi ([XML input data format](https://docs.influxdata.com/telegraf/v1/data_formats/input/xml/)).

Loo fail `konf/telegraf/telegraf.conf`:

???+ example "Fail `konf/telegraf/telegraf.conf`"
    ```toml
    [agent]
      interval = "10s"
      omit_hostname = true

    [[outputs.influxdb_v3]]
      urls = ["http://influxdb3:8181"]
      token = "${INFLUX_TOKEN}"
      database = "seire"

    # Ilmateenistuse vaatlused, uuenevad kord tunnis
    [[inputs.http]]
      urls = ["https://www.ilmateenistus.ee/ilma_andmed/xml/observations.php"]
      interval = "10m"
      data_format = "xml"

      [[inputs.http.xpath]]
        metric_name = "'ilm'"
        metric_selection = "//station[airtemperature != '' and relativehumidity != '']"
        timestamp = "/observations/@timestamp"
        timestamp_format = "unix"

        [inputs.http.xpath.tags]
          jaam = "name"

        [inputs.http.xpath.fields]
          temperatuur = "number(airtemperature)"
          niiskus = "number(relativehumidity)"
          laius = "number(latitude)"
          pikkus = "number(longitude)"
    ```

Võti `metric_selection` valib jaamad, kus temperatuur ja niiskus ei ole tühjad. Iga valitud jaamast tuleb üks rida tabelisse `ilm`, jaama nimi on silt `jaam`. Võti `omit_hostname` jätab ära sildi `host`, sest konteineri nimi ei ütle andmete kohta midagi.

### 5.3 Teenus ja proov

Lisa faili `konf/compose.yaml` teenus `telegraf`. Nõuded:

- image `telegraf:1.40`, `restart: unless-stopped`;
- fail `./telegraf/telegraf.conf` on konteineris `/etc/telegraf/telegraf.conf`, ainult lugemiseks;
- token tuleb keskkonnamuutujana failist `./saladus/influx.env` (`env_file`);
- teenus käivitub pärast teenust `influxdb3` (`depends_on`).

??? example "Näidislahendus: teenus telegraf"
    ```yaml
      telegraf:
        image: telegraf:1.40
        env_file: ./saladus/influx.env
        volumes:
          - ./telegraf/telegraf.conf:/etc/telegraf/telegraf.conf:ro
        depends_on:
          - influxdb3
        restart: unless-stopped
    ```

Enne käivitamist proovi seadistust. Võti `--test` loeb sisendid üks kord ja trükib read ekraanile, InfluxDB-sse midagi ei kirjutata:

```bash
scp -r konf/compose.yaml konf/telegraf proxmox1:prometheus/
ssh proxmox1 "cd ~/prometheus && docker compose run --rm telegraf telegraf --test --input-filter http | head -5"
```

??? success "Oodatav tulemus"
    Read kujul `ilm,jaam=Tallinn-Harku laius=59.39,niiskus=96.7,pikkus=24.6,temperatuur=0.8 1796057730000000000`. See on reaprotokoll, sama mis osas 3.

??? warning "Kui ridu ei tule või on viga `xpath`"
    Kontrolli, et `proxmox1` pääseb internetti: `ssh proxmox1 "curl -sI https://www.ilmateenistus.ee | head -1"`. Kui vastus on olemas, võrdle oma XPath-avaldisi näidisega. Tühjad väärtused annavad vea `NaN`, kui `metric_selection` ei jäta tühje jaamu välja.

Käivita Telegraf ja kontrolli InfluxDB-s:

```bash
ssh proxmox1 "cd ~/prometheus && docker compose up -d telegraf"
ssh proxmox1 "~/prometheus/iq query --database seire 'SELECT count(*) FROM ilm'"
```

??? success "Oodatav tulemus"
    Mõne sekundi pärast on tabelis `ilm` umbes 80–100 rida, iga jaama kohta üks. Järgmised read tulevad iga 10 minuti järel, aga sama vaatluse ajatempliga rida kirjutatakse üle.

## Osa 6 · MQTT

Andurid ei kirjuta tavaliselt otse andmebaasi. Need saadavad sõnumi **MQTT vahendajale** (broker) ja sealt loeb sõnumeid see, kes on teema tellinud ([MQTT](https://mqtt.org/)). Seade ei pea teadma, kes andmeid kasutab, ja andmebaasi võib vahetada ilma seadmeid muutmata.

### 6.1 Mosquitto

Mosquitto on avatud lähtekoodiga MQTT vahendaja ([Eclipse Mosquitto](https://mosquitto.org/)). Versioon 2 võtab vaikimisi vastu ainult sama masina ühendusi. Seadistusfail lubab ühendused teistest masinatest.

Loo fail `konf/mosquitto/mosquitto.conf`:

???+ example "Fail `konf/mosquitto/mosquitto.conf`"
    ```text
    listener 1883
    allow_anonymous true
    ```

Lisa faili `konf/compose.yaml` teenus `mosquitto`: image `eclipse-mosquitto:2`, port `1883:1883`, fail `./mosquitto/mosquitto.conf` konteineris `/mosquitto/config/mosquitto.conf` ainult lugemiseks, `restart: unless-stopped`.

??? example "Näidislahendus: teenus mosquitto"
    ```yaml
      mosquitto:
        image: eclipse-mosquitto:2
        ports:
          - "1883:1883"
        volumes:
          - ./mosquitto/mosquitto.conf:/mosquitto/config/mosquitto.conf:ro
        restart: unless-stopped
    ```

!!! warning "Laborivõrgus ilma paroolita"
    `allow_anonymous true` tähendab, et iga seade laborivõrgus saab sõnumeid saata ja lugeda. Töökohas lisatakse kasutajad ja paroolid ning TLS ([Authentication methods](https://mosquitto.org/documentation/authentication-methods/)).

```bash
scp -r konf/compose.yaml konf/mosquitto proxmox1:prometheus/
ssh proxmox1 "cd ~/prometheus && docker compose up -d mosquitto && docker compose ps mosquitto"
```

### 6.2 Üks sõnum käsitsi

Ava kaks terminali. Esimeses telli kõik teemad, mis algavad `andurid/`. Märk `#` tähendab kõiki alamteemasid:

```bash
ssh proxmox1 "cd ~/prometheus && docker compose exec mosquitto mosquitto_sub -v -t 'andurid/#'"
```

Teises terminalis saada üks sõnum, nagu saadaks seda andur:

```bash
ssh proxmox1 "cd ~/prometheus && docker compose exec mosquitto mosquitto_pub -t andurid/katse/kliima -m '{\"temperatuur\": 21.5, \"niiskus\": 40}'"
```

??? success "Oodatav tulemus"
    Esimeses terminalis on rida `andurid/katse/kliima {"temperatuur": 21.5, "niiskus": 40}`. Saatja ja tellija ei tea teineteisest, mõlemad on ühendatud ainult vahendajaga.

Peata tellimine klahvidega ++ctrl+c++.

### 6.3 Telegraf tellib teemad

Lisa faili `konf/telegraf/telegraf.conf` sisendplugin `inputs.mqtt_consumer` ([MQTT Consumer](https://docs.influxdata.com/telegraf/v1/input-plugins/mqtt_consumer/)). Nõuded:

- vahendaja `tcp://mosquitto:1883`, teema `andurid/+/kliima` (märk `+` tähendab üht suvalist taset);
- sõnum on JSON (`data_format = "json"`), tabeli nimi on `kliima` (`name_override`);
- teema keskmine osa on silt `masin` (plokk `topic_parsing`).

??? tip "Vihje"
    Teema `andurid/proxmox2/kliima` jaguneb kaldkriipsu järgi kolmeks. Plokis `topic_parsing` tähendab `_` osa, mida ei kasutata. Dokumentatsiooni lõigus „Topic Parsing Example“ on sama kujuga näide.

??? example "Näidislahendus: MQTT sisend"
    ```toml
    # Andurite sõnumid MQTT vahendajalt
    [[inputs.mqtt_consumer]]
      servers = ["tcp://mosquitto:1883"]
      topics = ["andurid/+/kliima"]
      data_format = "json"
      name_override = "kliima"

      [[inputs.mqtt_consumer.topic_parsing]]
        topic = "andurid/+/kliima"
        tags = "_/masin/_"
    ```

Kopeeri fail ja taaskäivita Telegraf. Saada uuesti sõnum osast 6.2 ja kontrolli:

```bash
scp -r konf/telegraf proxmox1:prometheus/
ssh proxmox1 "cd ~/prometheus && docker compose restart telegraf"
ssh proxmox1 "cd ~/prometheus && docker compose exec mosquitto mosquitto_pub -t andurid/katse/kliima -m '{\"temperatuur\": 22, \"niiskus\": 41}'"
ssh proxmox1 "~/prometheus/iq query --database seire 'SELECT * FROM kliima'"
```

??? success "Oodatav tulemus"
    Tabelis `kliima` on rida, kus `masin` on `katse`, väljad `temperatuur` ja `niiskus` ning lisaks silt `topic`.

??? warning "Kui tabelit `kliima` pole"
    Vaata Telegrafi logi: `ssh proxmox1 "cd ~/prometheus && docker compose logs telegraf | tail -20"`. Rida `E! [inputs.mqtt_consumer]` ütleb põhjuse: `connection refused` tähendab, et Mosquitto ei tööta, `invalid character` tähendab, et sõnum ei olnud JSON.

## Osa 7 · Andurid masinates

`proxmox2` ja `proxmox3` on nüüd andurid. Skript saadab iga 10 sekundi järel temperatuuri ja niiskuse, mis kõiguvad väikestes piirides nagu serveriruumi anduril. Kõigepealt teed seda ühes masinas käsitsi, siis paigaldad sama Ansible'iga mõlemasse.

### 7.1 Käsitsi

`mosquitto_pub` on paketis `mosquitto`, mis on AlmaLinuxis EPEL-i hoidlas:

```bash
ssh proxmox2 "sudo dnf install -y epel-release && sudo dnf install -y mosquitto"
ssh proxmox2 "mosquitto_pub -h <proxmox1-IP> -t andurid/proxmox2/kliima -m '{\"temperatuur\": 22.1, \"niiskus\": 38}'"
```

??? success "Oodatav tulemus"
    Käsk lõpeb ilma väljundita. Osa 6.3 päringus on nüüd rida, kus `masin` on `proxmox2`.

??? warning "Kui tuleb `Connection refused` või `No route to host`"
    `proxmox2` ei pääse `proxmox1` pordile 1883. Kontrolli, et Mosquitto töötab (`docker compose ps mosquitto`) ja et port on Compose'i failis `1883:1883`.

### 7.2 Skript

Loo fail `konf/saatja/saatja.sh`, mis saadab iga 10 sekundi järel sõnumi. Masina nimi tuleb käsust `hostname -s`, väärtused on juhuslikud.

???+ example "Fail `konf/saatja/saatja.sh`"
    ```bash
    #!/bin/bash
    # Serveriruumi anduri jäljendus: temperatuur 20-24 °C, niiskus 35-45%
    VAHENDAJA="$1"
    MASIN=$(hostname -s)
    while true; do
      T=$(( 200 + RANDOM % 40 ))
      N=$(( 35 + RANDOM % 11 ))
      mosquitto_pub -h "$VAHENDAJA" -t "andurid/$MASIN/kliima" \
        -m "{\"temperatuur\": ${T:0:2}.${T:2:1}, \"niiskus\": $N}"
      sleep 10
    done
    ```

Arv `T` on kümnendikes (näiteks 223) ja `${T:0:2}.${T:2:1}` teeb sellest `22.3`. Bash ei oska komakohtadega arvutada, seepärast arvutatakse täisarvudes.

### 7.3 Playbook

Skript peab töötama ka pärast masina taaskäivitust, seega teeb playbook sellest systemd teenuse. Loo fail `konf/saatja.yml`. Nõuded:

- masinad `proxmox2` ja `proxmox3`, `become: true`;
- paketid `epel-release` ja `mosquitto` (kaks `dnf` ülesannet, sest EPEL peab olema enne);
- `saatja/saatja.sh` kopeeritud kohta `/usr/local/bin/saatja.sh`, õigused `0755`;
- unit-fail `/etc/systemd/system/saatja.service`, mis käivitab `/usr/local/bin/saatja.sh <proxmox1-IP>` kasutajana `nobody` ja taaskäivitab selle vea korral;
- teenus `saatja` töötab ja käivitub koos masinaga, muutuse korral taaskäivitatakse.

??? tip "Vihje"
    N5 node_exporteri playbook'is oli sama kujuga unit-fail ja `systemd_service` ülesanne. Muuda `Description`, `User` ja `ExecStart`.

??? example "Näidislahendus: `konf/saatja.yml`"
    ```yaml
    - name: Andurid proxmox2 ja proxmox3
      hosts: proxmox2,proxmox3
      become: true
      vars:
        vahendaja: "<proxmox1-IP>"
      tasks:
        - name: EPEL hoidla
          ansible.builtin.dnf:
            name: epel-release
            state: present

        - name: MQTT klient
          ansible.builtin.dnf:
            name: mosquitto
            state: present

        - name: Anduri skript
          ansible.builtin.copy:
            src: saatja/saatja.sh
            dest: /usr/local/bin/saatja.sh
            mode: "0755"
          notify: saatja uuesti

        - name: Unit-fail
          ansible.builtin.copy:
            dest: /etc/systemd/system/saatja.service
            mode: "0644"
            content: |
              [Unit]
              Description=Serveriruumi anduri jäljendus
              After=network-online.target

              [Service]
              User=nobody
              ExecStart=/usr/local/bin/saatja.sh {{ vahendaja }}
              Restart=on-failure

              [Install]
              WantedBy=multi-user.target
          notify: saatja uuesti

        - name: Teenus töötab
          ansible.builtin.systemd_service:
            name: saatja
            state: started
            enabled: true
            daemon_reload: true

      handlers:
        - name: saatja uuesti
          ansible.builtin.systemd_service:
            name: saatja
            state: restarted
            daemon_reload: true
    ```

```bash
cd konf
ansible-playbook -i proxmox2,proxmox3, saatja.yml
cd ..
ssh proxmox1 "cd ~/prometheus && timeout 25 docker compose exec -T mosquitto mosquitto_sub -v -t 'andurid/#'"
```

??? success "Oodatav tulemus"
    `failed=0` mõlemas masinas ja 25 sekundi jooksul umbes viis sõnumit kummastki masinast. Teisel käivitusel on `changed=0`.

## Osa 8 · SQL-päringud

Andmebaasis on kaks tabelit tegelike andmetega. Kirjuta päringud ja salvesta tulemused.

1. Viis kõige külmemat ilmajaama viimase vaatluse järgi. Tulemuses on jaam ja temperatuur, külmem eespool.
2. Iga anduri keskmine temperatuur viimase 5 minuti jooksul, ühe komakohaga.

??? tip "Vihje"
    Viimase vaatluse saad tingimusega `time = (SELECT max(time) FROM ilm)`. Sorteerimine on `ORDER BY temperatuur`, piiramine `LIMIT 5`. Teine päring on sama kujuga nagu loengus mälukasutuse päring.

```bash
ssh proxmox1 "~/prometheus/iq query --database seire \"<päring 1>\"" > logid/n7-ilm.txt
ssh proxmox1 "~/prometheus/iq query --database seire \"<päring 2>\"" > logid/n7-kliima.txt
cat logid/n7-ilm.txt logid/n7-kliima.txt
```

??? example "Näidislahendus"
    ```sql
    SELECT jaam, temperatuur FROM ilm
    WHERE time = (SELECT max(time) FROM ilm)
    ORDER BY temperatuur LIMIT 5
    ```

    ```sql
    SELECT masin, round(avg(temperatuur), 1) AS keskmine FROM kliima
    WHERE time > now() - INTERVAL '5 minutes'
    GROUP BY masin
    ```

??? success "Oodatav tulemus"
    Esimeses failis on viis jaama ja nende temperatuur. Teises failis on `proxmox2` ja `proxmox3`, mõlema keskmine on umbes 22.

## Osa 9 · Grafana

### 9.1 Andmeallikad

Grafana ühendub InfluxDB 3-ga kahel viisil ([Use Grafana to query and visualize data](https://docs.influxdata.com/influxdb3/core/visualize-data/grafana/)). **SQL** kasutab gRPC protokolli ja ilma TLS-ita on vaja seadet `insecureGrpc`. **InfluxQL** kasutab tavalist HTTP-d ja token on parooli väljal. Mõlemal on päringu koostamine klikkides.

Grafana uus InfluxDB andmeallika liides on lipu `newInfluxDSConfigPageDesign` taga. Lisa failis `konf/compose.yaml` teenusele `grafana` keskkonnamuutuja ja tokeni fail:

```yaml
    environment:
      GF_FEATURE_TOGGLES_ENABLE: newInfluxDSConfigPageDesign
    env_file: ./saladus/influx.env
```

Loo fail `konf/grafana/influxdb.yml`, kus on kaks andmeallikat:

???+ example "Fail `konf/grafana/influxdb.yml`"
    ```yaml
    apiVersion: 1

    datasources:
      - name: InfluxDB SQL
        type: influxdb
        access: proxy
        url: http://influxdb3:8181
        jsonData:
          version: SQL
          dbName: seire
          insecureGrpc: true
        secureJsonData:
          token: ${INFLUX_TOKEN}

      - name: InfluxDB InfluxQL
        type: influxdb
        access: proxy
        url: http://influxdb3:8181
        user: grafana
        jsonData:
          version: InfluxQL
          dbName: seire
          httpMode: POST
        secureJsonData:
          password: ${INFLUX_TOKEN}
    ```

```bash
scp -r konf/compose.yaml konf/grafana proxmox1:prometheus/
ssh proxmox1 "cd ~/prometheus && docker compose up -d grafana"
```

Ava Grafanas **Connections → Data sources**, vali kumbki InfluxDB andmeallikas ja vajuta **Test**.

??? success "Oodatav tulemus"
    Mõlemal on roheline teade, et andmeallikas töötab.

??? warning "Kui test annab vea"
    Vaata logi: `ssh proxmox1 "cd ~/prometheus && docker compose logs grafana | grep -i influx | tail"`. `Unauthenticated` või `401` tähendab, et token ei jõudnud Grafanasse: kontrolli `env_file` rida ja loo konteiner uuesti. Kui SQL ei tööta, aga InfluxQL töötab, on põhjus gRPC ühenduses: kontrolli `insecureGrpc: true`.

### 9.2 Temperatuuri graafik klikkides

Ava **Explore**, vali **InfluxDB InfluxQL** ja koosta päring klikkides ([InfluxQL query editor](https://grafana.com/docs/grafana/latest/datasources/influxdb/query-editor/)):

1. **FROM**: `ilm`, **WHERE**: `jaam = Tallinn-Harku`;
2. **SELECT**: `field(temperatuur)` ja `mean()`;
3. **GROUP BY**: `time($__interval)`.

Vali ajavahemikuks viimased 6 tundi. Lülita päringuväli tekstirežiimi (pliiatsi ikoon) ja vaata, mis InfluxQL-i päring klikkidest tekkis.

Tee töölaud `N7` ja sinna paneel `Temperatuur`, kus on kaks päringut: Tallinn-Harku temperatuur andmeallikast **InfluxDB InfluxQL** ja anduri `proxmox2` temperatuur andmeallikast **InfluxDB SQL**. Ühik **Celsius (°C)**.

??? example "Näidislahendus: SQL-päring paneelis"
    ```sql
    SELECT time, temperatuur FROM kliima
    WHERE masin = 'proxmox2' AND $__timeFilter(time)
    ORDER BY time
    ```

??? success "Oodatav tulemus"
    Paneelil on kaks joont. Ilmajaama joonel on punkt kord tunnis, anduri joonel iga 10 sekundi järel.

### 9.3 Eesti kaart

Lisa töölauale paneel visualiseeringuga **Geomap** ([Geomap](https://grafana.com/docs/grafana/latest/panels-visualizations/visualizations/geomap/)). Andmeallikas on **InfluxDB SQL**, vorming **Table**:

```sql
SELECT jaam, temperatuur, laius, pikkus FROM ilm
WHERE time = (SELECT max(time) FROM ilm)
```

Paneeli seadetes:

1. **Map view → View**: Eesti kohal, suum umbes 6;
2. **Data layer → Location mode**: **Coords**, **Latitude field** `laius`, **Longitude field** `pikkus`;
3. **Styles → Color**: väli `temperatuur`, **Text label**: väli `temperatuur`;
4. **Standard options → Color scheme**: **Green-Yellow-Red (by value)**.

??? success "Oodatav tulemus"
    Eesti kaardil on punktid ilmajaamade kohal, värv ja number näitavad temperatuuri.

Salvesta töölaud ja ekspordi see faili `konf/toolaud-n7.json` samamoodi nagu N6 osas 3.4 (**Export → Export as code**, **Model** väärtus **Classic**).

## Osa 10 · Andur vaikib

Peata `proxmox3` andur:

```bash
ssh proxmox3 "sudo systemctl stop saatja"
```

**Ennusta:** mis näitab InfluxDB-s, et `proxmox3` enam ei saada?

Oota üks minut ja salvesta iga seadme viimase sõnumi aeg:

```bash
ssh proxmox1 "~/prometheus/iq query --database seire 'SELECT masin, max(time) AS viimane FROM kliima GROUP BY masin'" > logid/n7-rike.txt
cat logid/n7-rike.txt
```

??? success "Oodatav tulemus"
    Viga ei ole kuskil. `proxmox3` viimane aeg on lihtsalt umbes minuti võrra vanem kui `proxmox2` oma. Grafana paneelil `proxmox3` joon lõpeb. Prometheus märkaks node_exporteri peatumist mõõdikuga `up`, aga InfluxDB ei tea, et `proxmox3` peaks andmeid saatma.

Käivita saatja uuesti:

```bash
ssh proxmox3 "sudo systemctl start saatja"
```

## Osa 11 · Kokkuvõte

Vasta README jaotises **Osa 11**:

1. Miks saadavad andurid sõnumi MQTT vahendajale, mitte otse InfluxDB-sse?
2. Kuidas said osas 10 teada, et `proxmox3` enam ei saada? Kuidas teeks selle kohta alarmi?
3. Miks on ilmajaama joonel punkt kord tunnis, kuigi Telegraf loeb andmeid iga 10 minuti järel?

Teenused võivad pärast praktikumi seisma jääda: `ssh proxmox1 "cd ~/prometheus && docker compose stop telegraf mosquitto influxdb3"` ja `ssh proxmox2 "sudo systemctl stop saatja"`, sama `proxmox3`-s.

??? note "Kontrollnimekiri"
    - [ ] InfluxDB töötab, token on failis `saladus/influx.env` ainult `proxmox1`-s, andmebaas `seire` on 30-päevase säilitusajaga.
    - [ ] Andmebaasis `naidis` on kodu andurite ja ilmajaamade näidisandmed, fail `logid/n7-naidis.txt`.
    - [ ] Telegraf kirjutab tabelisse `ilm` ilmajaamade vaatlused.
    - [ ] Mosquitto töötab ja Telegraf kirjutab sõnumid tabelisse `kliima`.
    - [ ] `proxmox2` ja `proxmox3` teenus `saatja` töötab, paigaldatud playbook'iga.
    - [ ] Grafanas on kaks InfluxDB andmeallikat, töölaual temperatuuri graafik ja kaart, töölaud on failis `konf/toolaud-n7.json`.
    - [ ] Failides `logid/n7-ilm.txt`, `logid/n7-kliima.txt` ja `logid/n7-rike.txt` on päringute väljundid.
    - [ ] Tokenit ei ole repositooriumis.

## Töö esitamine

Repositooriumis on Compose'i projekt, Telegrafi ja Mosquitto seaded, anduri skript ja playbook, Grafana andmeallikad ja töölaud, tõendid ja README vastused. Kontrolli enne lisamist, et tokenit ei ole ühelgi failil:

```bash
grep -rl "apiv3_" . --exclude-dir=.git || echo "tokenit pole"
git add README.md konf logid
git commit -m "Praktikum 7: andurid saadavad andmed"
git push
```

Tulemuse näed Classroom 50-s.

## Lisaülesanded

??? example "1 · Tuul ja rõhk"
    Ilmajaamade XML-is on ka tuule kiirus (`windspeed`) ja õhurõhk (`airpressure`), aga mitte igas jaamas. Lisa need väljad nii, et tühjad väärtused ei tekita viga. Üks võimalus on teine plokk `[[inputs.http.xpath]]` teise tabeli nime ja oma `metric_selection` tingimusega.

??? example "2 · Serveri mõõdikud Telegrafiga"
    Telegraf kogub ka serveri mõõdikuid nagu node_exporter. Paigalda Telegraf InfluxData pakihoidlast `proxmox2`-sse ([Install Telegraf](https://docs.influxdata.com/telegraf/v1/install/)) sisenditega `cpu`, `mem` ja `disk` ning väljundiga `outputs.influxdb_v3` aadressile `http://<proxmox1-IP>:8181`. Token pane faili `/etc/default/telegraf` (`INFLUX_TOKEN=...`), seadistusfailis on `${INFLUX_TOKEN}`. Võrdle Grafanas `proxmox2` saadaval mälu Prometheusest ja InfluxDB-st.

??? example "3 · Explorer"
    InfluxDB 3 veebiliides on **Explorer** ([InfluxDB 3 Explorer](https://docs.influxdata.com/influxdb3/explorer/)). Leia paigaldusjuhendist ([Install Explorer](https://docs.influxdata.com/influxdb3/explorer/install/)), kuidas see Dockeris käivitada, ja lisa see teenusena faili `konf/compose.yaml`. Ühenda Explorer InfluxDB-ga ja käivita seal osa 8 päringud. Mida saab Exploreris teha, mida Grafanas ei saa?

??? example "4 · Processing Engine"
    InfluxDB 3 saab käivitada Pythoni pluginaid andmebaasi sees ([Processing Engine](https://docs.influxdata.com/influxdb3/core/plugins/), [Get started: Process data](https://docs.influxdata.com/influxdb3/core/get-started/process/)). Ametlikus Dockeri image'is on pluginate kaust keskkonnamuutujaga `INFLUXDB3_PLUGIN_DIR=/plugins` juba määratud. Vali InfluxData [pluginate kogust](https://github.com/influxdata/influxdb3_plugins) tihendamise (downsampling) plugin ja seadista trigger ajakavaga ([create trigger](https://docs.influxdata.com/influxdb3/core/reference/cli/influxdb3/create/trigger/)), mis kirjutab tabeli `kliima` minutikeskmised andmebaasi `seire_minut`. Kontrolli SQL-iga, mitu rida on mõlemas tabelis 10 minuti kohta.

??? example "5 · Alarm vaikivale andurile"
    Tee Grafanas alarmireegel andmeallikaga **InfluxDB SQL** ([Grafana Alerting](https://grafana.com/docs/grafana/latest/alerting/)), mis kontrollib iga anduri viimast sõnumit. Seadista olek **No data** nii, et see annab teate ([No data and error handling](https://grafana.com/docs/grafana/latest/alerting/fundamentals/alert-rule-evaluation/nodata-and-error-states/)). Peata `proxmox3` andur ja vaata, millal reegel muutub.

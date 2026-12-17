---
tags:
  - Monitooring
  - Telegraf
  - InfluxDB
  - Grafana
  - Praktikum
---

# Praktikum: andurid saadavad andmed

Täna lisad `proxmox1` Compose'i projekti aegrea andmebaasi InfluxDB 3. Kõigepealt kirjutad sinna serveriruumi temperatuuri käsitsi, sama rea, mis on loengus, siis laadid näidisandmed kodu anduritest. Lõpus loeb Telegraf Eesti ilmajaamade vaatlusi ja Grafanas on temperatuuri graafik.

**Edenemine:** laboritahvel <http://192.168.125.187:8092/> (VPN-iga).

??? abstract "Õpiväljundid"
    Pärast loengut ja praktikumi oskad:

    1. selgitada, mis on aegrida ja milleks seda vaja on;
    2. eristada, kas andmeid küsitakse (pull) või saadetakse (push);
    3. kirjutada InfluxDB-sse ühe rea ja lugeda see SQL-päringuga tagasi;
    4. selgitada, mis on silt ja väli;
    5. teha Grafanas graafiku.

??? note "Tabel 7.3. Sõnastik"
    | Mõiste | Inglise keeles | Tähendus |
    |---|---|---|
    | aegrida | time series | väärtused koos ajaga, ridu ainult lisatakse |
    | aegrea andmebaas | time series database | hoiab aegridu, näiteks InfluxDB ja Prometheus |
    | küsimine, saatmine | pull, push | Prometheus küsib, andur ja Telegraf saadavad |
    | tabel | table | ühte liiki mõõtmised, näiteks `kliima` |
    | silt | tag | mida mõõdeti, näiteks `ruum=serveriruum` |
    | väli | field | mõõdetud väärtus, näiteks `temperatuur=21.5` |
    | punkt | point | üks rida, graafikul üks täpp |
    | seeria | series | sama tabeli ja sama sildiga read, graafikul üks joon |
    | reaprotokoll | line protocol | `tabel,silt väljad` |
    | säilitusaeg | retention period | kui kaua andmeid hoitakse |
    | token | token | salajane võti, millega InfluxDB lubab lugeda ja kirjutada |

<figure markdown="span">
  ![Ilmateenistuse veebiserver internetis, sellelt loeb Telegraf proxmox1-s XML-i iga 10 minuti järel ja kirjutab InfluxDB-sse. Grafana küsib InfluxDB-lt andmeid. Hallilt lisaülesanne: proxmox2 ja proxmox3 saadavad sõnumi Mosquittole](../images/n07_topoloogia.svg)
  <figcaption>Joonis 7.8. Praktikumi andmete teekond (Talvik, 2026).</figcaption>
</figure>

Failid on näidatud tervikuna. Kui tuleb veateade, ava plokk, mis algab sõnaga **Kui**.

## Osa 1 · Repositoorium ja algseis

InfluxDB läheb samasse Compose'i projekti, kus N6-s töötasid Prometheus ja Grafana. Ava Classroom 50 link ([Praktikum 7 - Andurid saadavad andmed](https://classroom50.org/hkhk-monitoring/it24-monitooring/assignments)), klooni oma repositoorium ja kopeeri sinna N6 projekt `proxmox1`-st:

```bash
git clone <sinu-repo-URL>
cd <repo-kaust>
scp proxmox1:prometheus/compose.yaml konf/
scp -r proxmox1:prometheus/config proxmox1:prometheus/grafana konf/
ls konf
```

??? success "Oodatav tulemus"
    Kaustas `konf/` on `compose.yaml` ning kaustad `config` ja `grafana`.

??? warning "Kui `proxmox1`-s pole kausta `~/prometheus`"
    N6 Grafana ei ole sul tehtud. Kasuta starteri näidisfaile kaustas `konf/alus/`: asenda failis `konf/alus/config/prometheus.yml` kohad `<proxmox2-IP>` ja `<proxmox3-IP>` masinate aadressidega (`ssh proxmox2 hostname -I`) ja käivita:

    ```bash
    cp -r konf/alus/compose.yaml konf/alus/config konf/alus/grafana konf/
    ssh proxmox1 "mkdir -p ~/prometheus"
    scp -r konf/compose.yaml konf/config konf/grafana proxmox1:prometheus/
    ssh proxmox1 "cd ~/prometheus && docker compose up -d"
    ```

InfluxDB ja Telegraf vajavad kokku umbes 250 MB mälu. Kontrolli, et `proxmox1`-s on veerus `available` vähemalt 500 MB (`ssh proxmox1 "free -h"`). Kui mälu on vähem, peata N2 Zabbix: `ssh proxmox1 "cd ~/zabbix && docker compose stop"`.

## Osa 2 · InfluxDB

### 2.1 Teenus

Taust: [loengu osa 2](lecture.md#2-aegrea-andmebaas). Osa lõpuks töötab InfluxDB ja sul on token. Selles sammus käivitad aegrea andmebaasi. Lisa faili `konf/compose.yaml` teenus `influxdb3` ([Install InfluxDB 3 Core](https://docs.influxdata.com/influxdb3/core/install/)):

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

Lisa `influxdb-data` ka faili lõpus olevasse plokki `volumes:`, et andmed jääksid alles ka siis, kui konteiner luuakse uuesti. Port on avatud ainult `proxmox1` sees (`127.0.0.1`), sest Telegraf ja Grafana on samas Compose'i projektis.

```bash
scp konf/compose.yaml proxmox1:prometheus/
ssh proxmox1 "cd ~/prometheus && docker compose up -d && docker compose ps influxdb3"
```

??? success "Oodatav tulemus"
    Konteiner `prometheus-influxdb3-1` on olekus `Up`.

??? warning "Kui konteiner taaskäivitub korduvalt"
    Vaata logi: `ssh proxmox1 "cd ~/prometheus && docker compose logs influxdb3"`. Kui logis on `permission denied`, kontrolli, et andmeköide on nimega köide (`influxdb-data:`), mitte kaust (`./influxdb-data:`).

??? warning "Kui konteiner peatub koodiga 132"
    Käsk `docker compose ps -a influxdb3` näitab olekut `Exited (132)` ja logi on tühi. Kood 132 tähendab `Illegal instruction`: InfluxDB 3 vajab protsessori käske AVX2, mida virtuaalmasina protsessoritüüp ei paku. Kontrolli: `ssh proxmox1 "grep -c avx2 /proc/cpuinfo"`. Kui vastus on 0, tuleb Proxmoxis muuta masina protsessoritüübiks (**Hardware → Processors → Type**) `x86-64-v3` või `host`, seejärel masin välja lülitada ja uuesti käivitada. Kooli laboris teeb seda õpetaja.

### 2.2 Token

InfluxDB 3 lubab lugeda ja kirjutada ainult **tokeniga**. Token on salajane võti nagu parool. Esimest tokenit näidatakse ainult üks kord ([Admin token](https://docs.influxdata.com/influxdb3/core/admin/tokens/admin/)). Järgmine käsk loob tokeni ja kirjutab selle `proxmox1` faili `~/prometheus/saladus/influx.env`, nii et see ei jõua ekraanile ega Giti:

```bash
ssh proxmox1 'cd ~/prometheus && mkdir -p saladus && umask 077 && t=$(docker compose exec -T influxdb3 influxdb3 create token --admin | grep -o "apiv3_[^ ]*" | head -1) && echo "INFLUX_TOKEN=$t" > saladus/influx.env && wc -c saladus/influx.env'
```

??? success "Oodatav tulemus"
    Väljundis on number umbes 100. Kui number on 13, jäi token tühjaks.

??? warning "Kui number on 13"
    Token on juba varem loodud ja kadunud. Kustuta InfluxDB andmed ja korda käsku:

    ```bash
    ssh proxmox1 "cd ~/prometheus && docker compose rm -sf influxdb3 && docker volume rm prometheus_influxdb-data && docker compose up -d influxdb3"
    ```

Et tokenit ei peaks iga käsuga kirjutama, tee `proxmox1`-sse väike skript `iq`, mis käivitab InfluxDB käsurea koos tokeniga:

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

**Ennusta:** mis juhtub, kui küsid sama ilma tokenita?

```bash
ssh proxmox1 "cd ~/prometheus && docker compose exec -T influxdb3 influxdb3 show databases"
```

??? success "Oodatav tulemus"
    Veateade, et päring ei ole lubatud (`401` või `Unauthorized`). Ilma tokenita InfluxDB ei vasta.

### 2.3 Andmebaas

Taust: [loengu osa 5](lecture.md#5-sailitusaeg). Loo andmebaas `seire`, kus andmeid hoitakse 30 päeva. Seda nimetatakse **säilitusajaks**: vanemad andmed kustuvad ise.

```bash
ssh proxmox1 "~/prometheus/iq create database --retention-period 30d seire"
```

## Osa 3 · Üks rida käsitsi

Taust: [loengu osad 1 ja 4](lecture.md#4-tabel-silt-ja-vali). Osa lõpuks oled kirjutanud ühe rea ja saanud selle tagasi. See on praktikumi kõige tähtsam samm: näed, mis kujul andmed aegrea andmebaasi jõuavad. Kirjuta serveriruumi temperatuur ja niiskus ühe reana. Tabelit `kliima` ei pea ette looma, see tekib esimese reaga:

**Ennusta:** reas ei ole aega. Mis aja saab rida andmebaasis?

```bash
ssh proxmox1 "~/prometheus/iq write --database seire 'kliima,ruum=serveriruum temperatuur=21.5,niiskus=40'"
ssh proxmox1 "~/prometheus/iq query --database seire 'SELECT * FROM kliima'"
```

??? success "Oodatav tulemus"
    Tabelis on veerud `niiskus`, `ruum`, `temperatuur` ja `time` ning üks rida. `ruum` on silt, `temperatuur` ja `niiskus` on väljad. Aja pani InfluxDB ise: see on hetk, kui rida vastu võeti.

Kirjuta veel kaks rida: üks sama ruumiga ja teine `ruum=PH-301`. Tee siis päring, mis näitab iga ruumi keskmist temperatuuri.

??? example "Näidislahendus"
    ```bash
    ssh proxmox1 "~/prometheus/iq write --database seire 'kliima,ruum=serveriruum temperatuur=22.0,niiskus=41'"
    ssh proxmox1 "~/prometheus/iq write --database seire 'kliima,ruum=PH-301 temperatuur=20.5,niiskus=35'"
    ```

    ```sql
    SELECT ruum, avg(temperatuur) AS keskmine FROM kliima GROUP BY ruum
    ```

    Kolm rida on kolm punkti. Kaks ruumi on kaks seeriat: graafikul oleks kaks joont.

**Ennusta:** kirjutad kaks rida sama sildi ja sama ajaga, aga eri temperatuuriga. Mitu rida jääb tabelisse ja milline temperatuur?

```bash
T=$(date +%s)000000000
ssh proxmox1 "~/prometheus/iq write --database seire 'kliima,ruum=PH-301 temperatuur=20,niiskus=35 $T'"
ssh proxmox1 "~/prometheus/iq write --database seire 'kliima,ruum=PH-301 temperatuur=25,niiskus=35 $T'"
ssh proxmox1 "~/prometheus/iq query --database seire \"SELECT * FROM kliima WHERE ruum = 'PH-301'\""
```

Muutuja `T` on praegune aeg nanosekundites, et mõlemal real oleks täpselt sama aeg.

??? success "Oodatav tulemus"
    Selle ajaga on üks rida ja temperatuur on 25. Sama sildi ja sama ajaga rida kirjutatakse üle, sest see on sama punkt. Osas 6 selgitab see, miks ilmajaama joonel on punkt kord tunnis.

**Ennusta:** andmebaasi `seire` säilitusaeg on 30 päeva. Mis juhtub, kui kirjutad rea, mille aeg on 2022. aastast?

```bash
ssh proxmox1 "~/prometheus/iq write --database seire 'kliima,ruum=serveriruum temperatuur=20,niiskus=40 1641024000000000000'"
```

??? success "Oodatav tulemus"
    Käsk annab vea: rida on vanem kui säilitusaeg ja InfluxDB ei võta seda vastu.

## Osa 4 · Näidisandmed

Taust: [loengu osa 5](lecture.md#5-sailitusaeg). Osa lõpuks tead, millal köögis oli vingugaasi tase kõige kõrgem. InfluxData pakub näidisandmeid reaprotokolli failidena ([Sample data](https://docs.influxdata.com/influxdb3/core/reference/sample-data/)). Fail `home-sensor-data.lp` on kodu andurite andmed ühe päeva kohta: köögi ja elutoa temperatuur (`temp`), niiskus (`hum`) ja vingugaasi tase (`co`) iga tunni järel.

Andmed on 2022. aastast, seega loo nende jaoks andmebaas `naidis`, kus säilitusaega ei ole. Siis laadi fail `proxmox1`-sse ja saada see InfluxDB-le:

```bash
ssh proxmox1 "~/prometheus/iq create database --retention-period none naidis"
ssh proxmox1 'cd /tmp && curl -sSO https://docs.influxdata.com/downloads/home-sensor-data.lp && wc -l home-sensor-data.lp'
ssh proxmox1 '. ~/prometheus/saladus/influx.env && curl -sS -w "%{http_code}\n" -X POST "localhost:8181/api/v3/write_lp?db=naidis&precision=auto" -H "Authorization: Bearer $INFLUX_TOKEN" --data-binary @/tmp/home-sensor-data.lp'
```

??? success "Oodatav tulemus"
    Failis on 26 rida ja vastus on `204`: read on kirjutatud.

Tee kaks päringut. Esimene: millal oli köögis vingugaasi tase kõige kõrgem? Salvesta tulemus:

```bash
ssh proxmox1 "~/prometheus/iq query --database naidis 'SELECT time, room, co FROM home ORDER BY co DESC LIMIT 3'" > logid/n7-naidis.txt
cat logid/n7-naidis.txt
```

??? success "Oodatav tulemus"
    Kolm rida, kõige kõrgem väärtus on köögis õhtul. Sellise tõusu peale tehakse töökohas alarm.

Teine päring kirjuta ise: iga ruumi keskmine temperatuur kogu päeva kohta.

??? example "Näidislahendus"
    ```sql
    SELECT room, round(avg(temp), 1) AS keskmine FROM home GROUP BY room
    ```

## Osa 5 · Ilmajaamad

Taust: [loengu osad 3 ja 6](lecture.md#6-telegraf-ja-grafana). Osa lõpuks kirjutab Telegraf tabelisse `ilm` Eesti ilmajaamade vaatlusi. Siiani kirjutasid andmeid ise, nüüd teeb seda agent: **Telegraf** loeb andmeid ja saadab need InfluxDB-sse. Keskkonnaagentuur avaldab Eesti ilmajaamade vaatlused XML-failina ([Ilmateenistuse avaandmed](https://www.ilmateenistus.ee/teenused/ilmainfo/eesti-vaatlusandmed-xml/)) ja Telegraf loeb seda iga 10 minuti järel.

Loo fail `konf/telegraf/telegraf.conf`:

???+ example "Fail `konf/telegraf/telegraf.conf`"
    ```toml
    [agent]
      omit_hostname = true

    # Kuhu andmed lähevad
    [[outputs.influxdb_v3]]
      urls = ["http://influxdb3:8181"]
      token = "${INFLUX_TOKEN}"
      database = "seire"

    # Kust andmed tulevad: Ilmateenistuse vaatlused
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

Iga jaam on üks rida tabelis `ilm`. Jaama nimi on silt `jaam`, temperatuur ja niiskus on väljad. Jaamad, kus temperatuur või niiskus puudub, jäetakse välja.

Lisa faili `konf/compose.yaml` teenus `telegraf`:

???+ example "Failiosa: teenus telegraf"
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

```bash
scp -r konf/compose.yaml konf/telegraf proxmox1:prometheus/
ssh proxmox1 "cd ~/prometheus && docker compose up -d telegraf"
ssh proxmox1 "~/prometheus/iq query --database seire 'SELECT count(*) FROM ilm'"
```

??? success "Oodatav tulemus"
    Mõne sekundi pärast on tabelis `ilm` umbes 80–100 rida, iga jaama kohta üks.

??? warning "Kui tabelit `ilm` pole"
    Vaata Telegrafi logi: `ssh proxmox1 "cd ~/prometheus && docker compose logs telegraf | tail -20"`. `401` tähendab, et token ei jõudnud Telegrafini (kontrolli `env_file` rida). `no such host` tähendab, et `proxmox1` ei pääse internetti.

Viis kõige külmemat jaama viimase vaatluse järgi, salvesta tulemus:

```bash
ssh proxmox1 "~/prometheus/iq query --database seire \"SELECT jaam, temperatuur FROM ilm WHERE time = (SELECT max(time) FROM ilm) ORDER BY temperatuur LIMIT 5\"" > logid/n7-ilm.txt
cat logid/n7-ilm.txt
```

## Osa 6 · Grafana

Taust: [loengu osa 6](lecture.md#6-telegraf-ja-grafana). Osa lõpuks on Grafanas graafik kahe ilmajaama temperatuuriga, nagu N6-s Prometheuse andmed. Grafana vajab InfluxDB lugemiseks sama tokenit. Lisa failis `konf/compose.yaml` teenusele `grafana` rida:

```yaml
    env_file: ./saladus/influx.env
```

Loo andmeallika fail `konf/grafana/influxdb.yml` ([Use Grafana with InfluxDB 3 Core](https://docs.influxdata.com/influxdb3/core/visualize-data/grafana/)). Päringukeel on InfluxQL, sest sellega saab Grafanas päringu koostada klikkides:

???+ example "Fail `konf/grafana/influxdb.yml`"
    ```yaml
    apiVersion: 1

    datasources:
      - name: InfluxDB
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

Ava Grafanas **Connections → Data sources → InfluxDB** ja vajuta **Test**.

??? success "Oodatav tulemus"
    Roheline teade, et andmeallikas töötab.

??? warning "Kui test annab vea"
    `401` tähendab, et token ei jõudnud Grafanasse: kontrolli `env_file` rida teenuse `grafana` all ja loo konteiner uuesti (`docker compose up -d grafana`).

Tee uus töölaud `N7` ja paneel `Temperatuur`. Andmeallikas on **InfluxDB**, päring klikkides:

1. **FROM**: `ilm`, **WHERE**: `jaam = Tallinn-Harku`;
2. **SELECT**: `field(temperatuur)` ja `mean()`;
3. paremal **Standard options → Unit**: **Celsius (°C)**.

Lisa teine päring (**Add query**) jaamaga, mille valid ise, näiteks oma kodukoha lähedal. Jaamade nimed näed osa 5 päringust või **WHERE** valikust. Salvesta töölaud.

**Ennusta:** mitu joont tuleb, kui lisad kolmanda jaama?

??? success "Oodatav tulemus"
    Paneelil on kaks joont, iga jaam on oma seeria. Kolmas jaam annaks kolmanda joone. Ilmajaamad mõõdavad kord tunnis. Telegraf loeb faili iga 10 minuti järel, aga sama jaama ja sama ajaga rida kirjutatakse üle nagu osas 3, seega tuleb uus punkt kord tunnis.

## Osa 7 · Kokkuvõte

Vasta README jaotises **Osa 7**:

1. Mis juhtus, kui kirjutasid 2022. aasta rea andmebaasi `seire`, ja miks?
2. Kumb on ilmajaamade andmetes silt ja kumb väli: jaama nimi või temperatuur?
3. Kas Telegraf küsib andmeid InfluxDB-lt või saadab neid? Kes alustab ühendust?

??? note "Kontrollnimekiri"
    - [ ] InfluxDB töötab, token on failis `saladus/influx.env` ainult `proxmox1`-s.
    - [ ] Andmebaasid `seire` ja `naidis` on olemas, failis `logid/n7-naidis.txt` on päringu tulemus.
    - [ ] Telegraf kirjutab tabelisse `ilm`, failis `logid/n7-ilm.txt` on päringu tulemus.
    - [ ] Grafanas on InfluxDB andmeallikas ja töölaual temperatuuri graafik.

## Töö esitamine

Repositooriumis on Compose'i projekt, Telegrafi seaded, Grafana andmeallikas, tõendid ja README vastused. Kontrolli enne lisamist, et tokenit ei ole ühelgi failil:

```bash
grep -rl "apiv3_" . --exclude-dir=.git || echo "tokenit pole"
git add README.md konf logid
git commit -m "Praktikum 7: andurid saadavad andmed"
git push
```

Tulemuse näed Classroom 50-s.

## Lisaülesanded

??? example "1 · Eesti kaart"
    Grafana paneel **Geomap** näitab jaamu kaardil ([Geomap](https://grafana.com/docs/grafana/latest/panels-visualizations/visualizations/geomap/)). Tee uus paneel visualiseeringuga **Geomap**, andmeallikas **InfluxDB**, lülita päring tekstirežiimi ja kirjuta:

    ```text
    SELECT last(temperatuur), last(laius), last(pikkus) FROM ilm WHERE $timeFilter GROUP BY jaam
    ```

    Vali vorminguks **Table**, seadetes **Location mode: Coords**, laiuse ja pikkuse väljad ning värvi järgi temperatuur.

??? example "2 · ISS kaardil"
    Rahvusvaheline kosmosejaam ISS tiirleb ümber Maa umbes 90 minutiga. Avalik teenus [wheretheiss.at](https://wheretheiss.at/w/developer) annab selle praeguse asukoha JSON-ina: laius, pikkus, kõrgus, kiirus ja aeg. Lisa faili `konf/telegraf/telegraf.conf` teine sisend:

    ```toml
    # ISS-i asukoht iga 10 sekundi järel
    [[inputs.http]]
      urls = ["https://api.wheretheiss.at/v1/satellites/25544"]
      interval = "10s"
      data_format = "json"
      json_time_key = "timestamp"
      json_time_format = "unix"
      name_override = "iss"
      fieldinclude = ["latitude", "longitude", "altitude", "velocity"]
    ```

    Kopeeri fail ja taaskäivita Telegraf (`docker compose restart telegraf`).

    **Ennusta:** tabelil `iss` ei ole ühtki silti. Mitu seeriat on tabelis ja mitu joont tuleb kõrguse graafikule?

    ??? success "Vastus"
        Üks seeria ja üks joon, sest kõigil ridadel on sama tabel ja sama (tühi) siltide kogum.

    Tee Grafanas paneel **Geomap** nagu lisaülesandes 1, päringuga `SELECT latitude, longitude FROM iss WHERE $timeFilter` ja ajavahemikuga viimased 30 minutit.

    **Ennusta:** mida näed kaardil: ühte punkti, hajutatud punkte või joont?

    ??? success "Vastus"
        Punktide rida, mis moodustab ISS-i teekonna. Iga rida tabelis on üks punkt kaardil.

    **Ennusta:** peatad Telegrafi kaheks minutiks (`docker compose stop telegraf`). Mida näed kaardil ja kas InfluxDB annab veateate?

    ??? success "Vastus"
        Teekonnas tekib auk ja viga ei teki kuskil, sama mis loengus vaikiva anduri puhul. Käivita Telegraf uuesti: `docker compose start telegraf`.

??? example "3 · MQTT ja oma andurid"
    Andurid saadavad sõnumi tavaliselt MQTT vahendajale, kust Telegraf selle loeb. Lisa Compose'i teenus `mosquitto` (image `eclipse-mosquitto:2`, port `1883:1883`, seadistusfailis read `listener 1883` ja `allow_anonymous true`) ja Telegrafile sisend ([MQTT Consumer](https://docs.influxdata.com/telegraf/v1/input-plugins/mqtt_consumer/)):

    ```toml
    [[inputs.mqtt_consumer]]
      servers = ["tcp://mosquitto:1883"]
      topics = ["andurid/+/kliima"]
      data_format = "json"
      name_override = "andur"

      [[inputs.mqtt_consumer.topic_parsing]]
        topic = "andurid/+/kliima"
        tags = "_/masin/_"
    ```

    Saada `proxmox2`-st sõnum (pakett `mosquitto` EPEL-i hoidlast):

    ```bash
    ssh proxmox2 "mosquitto_pub -h <proxmox1-IP> -t andurid/proxmox2/kliima -m '{\"temperatuur\": 22.1, \"niiskus\": 38}'"
    ```

    Kontrolli tabelit `andur`. Kui andur peatub, uusi ridu ei tule: päring `SELECT masin, max(time) FROM andur GROUP BY masin` näitab, millal masin viimati saatis.

??? example "4 · Explorer"
    InfluxDB 3 veebiliides on **Explorer** ([Install Explorer](https://docs.influxdata.com/influxdb3/explorer/install/)). Lisa see Compose'i teenusena, ühenda InfluxDB-ga ja käivita seal osa 5 päring.

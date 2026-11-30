---
tags:
  - Monitooring
  - Telegraf
  - InfluxDB
  - Grafana
  - Praktikum
---

# Praktikum: agent saadab mõõdikud

N6-s töötasid `proxmox1`-s Prometheus ja Grafana. Täna lisad samasse Compose'i projekti InfluxDB 3 ja paigaldad Ansible'iga `proxmox2`-sse ja `proxmox3`-sse Telegrafi, mis saadab mõõdikud InfluxDB-sse. Lõpus on Grafanas sama masina mälu kahest allikast kõrvuti. Telegrafi, InfluxDB ja Grafana komplekti nimi on TIG.

Viimases osas peatad ühes masinas nii node_exporteri kui ka Telegrafi ja võrdled, kuidas kumbki süsteem seda näitab.

**Edenemine:** laboritahvel <http://192.168.125.187:8092/> (VPN-iga).

??? abstract "Õpiväljundid"
    Pärast loengut ja praktikumi oskad:

    1. käivitada InfluxDB 3 Compose'i projektis, luua tokeni ja andmebaasi säilitusajaga;
    2. kirjutada reaprotokolli rea käsitsi ja küsida andmeid SQL-iga;
    3. paigaldada Telegrafi Ansible'iga nii, et token ei ole repositooriumis;
    4. lisada Grafanasse InfluxDB andmeallika failiga ja teha paneeli SQL-päringuga;
    5. võrrelda, kuidas küsimise ja saatmise mudel näitavad masinat, mis ei saada andmeid.

Esimesed failid on näidatud tervikuna, järgmised kirjutad nõuete järgi ise. Näidislahendus on kokkuvolditud plokis. Kui tuleb veateade, ava plokk, mis algab sõnaga **Kui**.

## Osa 1 · Repositoorium ja algseis

Kasutatavad versioonid on InfluxDB 3.12.3 Core ja Telegraf 1.40. Prometheus ja Grafana jäävad N6 versioonidele.

Ava Classroom 50 link ([Praktikum 7 - Agent saadab mõõdikud](https://classroom50.org/hkhk-monitoring/it24-monitooring/assignments)) ja klooni oma repositoorium:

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

InfluxDB vajab umbes 200 MB mälu. Kontrolli, et `proxmox1`-s on veerus `available` vähemalt 500 MB:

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

Enne Telegrafi kirjuta üks rida ise. Nii näed, mida Telegraf hiljem iga 15 sekundi järel teeb. Rea saadab `curl` InfluxDB kirjutamise aadressile, token on päises `Authorization` ([Write line protocol](https://docs.influxdata.com/influxdb3/core/write-data/http-api/v3-write-lp/)):

```bash
ssh proxmox1 '. ~/prometheus/saladus/influx.env && curl -sS -w "%{http_code}\n" -X POST "localhost:8181/api/v3/write_lp?db=seire" -H "Authorization: Bearer $INFLUX_TOKEN" --data-raw "katse,host=proxmox1 temperatuur=21.5"'
```

**Ennusta:** reas ei ole aega. Mis aja saab rida andmebaasis?

??? success "Oodatav tulemus"
    Vastus on `204`, mis tähendab, et rida on kirjutatud ja sisu vastuses ei ole. Aeg on see hetk, kui InfluxDB rea vastu võttis.

Küsi rida SQL-iga tagasi:

```bash
ssh proxmox1 "~/prometheus/iq query --database seire 'SELECT * FROM katse'"
```

??? success "Oodatav tulemus"
    Tabelis on veerud `host`, `temperatuur` ja `time` ning üks rida. Tabelit `katse` sa ei loonud, see tekkis esimese reaga.

??? warning "Kui vastus on 401"
    Token puudub või on vale. Kontrolli, et fail `saladus/influx.env` on olemas ja rida algab `INFLUX_TOKEN=apiv3_`: `ssh proxmox1 "cut -c1-20 ~/prometheus/saladus/influx.env"`.

Kirjuta käsitsi veel kaks rida: üks sama sildiga ja teine sildiga `host=proxmox9`. Küsi siis keskmine temperatuur iga hosti kohta.

??? example "Näidislahendus"
    Mitu rida võib saata ühe päringuga, iga rida eraldi real (`$'...\n...'`) või mitme `curl` käsuga.

    ```sql
    SELECT host, avg(temperatuur) AS keskmine FROM katse GROUP BY host
    ```

## Osa 4 · Telegraf

### 4.1 Seadistusfail

Telegraf kogub protsessori, mälu ja juurfailisüsteemi andmed ning saadab need andmebaasi `seire`. Aadress ja token tulevad keskkonnamuutujatest, seega on fail mõlemas masinas sama ([influxdb_v3 output](https://docs.influxdata.com/telegraf/v1/output-plugins/influxdb_v3/)).

Loo fail `konf/telegraf.conf`. Nõuded:

- plokk `[agent]`, intervall `15s` nagu Prometheusel;
- väljundplugin `outputs.influxdb_v3`: `urls` on `${INFLUX_URL}`, `token` on `${INFLUX_TOKEN}`, `database` on `seire`;
- sisendplugin `inputs.cpu`: ainult kogu masina protsessor (`percpu = false`, `totalcpu = true`);
- sisendplugin `inputs.mem` ilma lisavõtmeteta;
- sisendplugin `inputs.disk`, ainult juurfailisüsteem (`mount_points = ["/"]`).

??? tip "Vihje"
    Loengu osa 3 näites on `[agent]`, `[[inputs.mem]]` ja `[[outputs.influxdb_v3]]`. Plugina võtmed on dokumentatsioonis: [cpu](https://docs.influxdata.com/telegraf/v1/input-plugins/cpu/), [disk](https://docs.influxdata.com/telegraf/v1/input-plugins/disk/). Muutujad on jutumärkides.

??? example "Näidislahendus: `konf/telegraf.conf`"
    ```toml
    [agent]
      interval = "15s"

    [[outputs.influxdb_v3]]
      urls = ["${INFLUX_URL}"]
      token = "${INFLUX_TOKEN}"
      database = "seire"

    [[inputs.cpu]]
      percpu = false
      totalcpu = true

    [[inputs.mem]]

    [[inputs.disk]]
      mount_points = ["/"]
    ```

### 4.2 Playbook

Playbook teeb kahte asja. Esimene play loeb tokeni `proxmox1` failist, teine paigaldab Telegrafi InfluxData pakihoidlast ([Install Telegraf](https://docs.influxdata.com/telegraf/v1/install/)) ja kirjutab tokeni faili `/etc/default/telegraf`. Token liigub nii masinast masinasse ega jõua repositooriumi.

???+ example "Fail `konf/telegraf.yml`, esimene osa"
    ```yaml
    - name: Token proxmox1-st
      hosts: proxmox1
      tasks:
        - name: Loe saladus/influx.env
          ansible.builtin.slurp:
            src: "{{ ansible_env.HOME }}/prometheus/saladus/influx.env"
          register: influx_env

    - name: Telegraf jälgitavatesse masinatesse
      hosts: proxmox2,proxmox3
      become: true
      vars:
        influx_token: "{{ (hostvars['proxmox1'].influx_env.content | b64decode).split('=', 1)[1] | trim }}"
        influx_url: "http://{{ hostvars['proxmox1'].ansible_default_ipv4.address }}:8181"
      tasks:
        - name: InfluxData pakihoidla
          ansible.builtin.yum_repository:
            name: influxdata
            description: InfluxData Repository - Stable
            baseurl: "https://repos.influxdata.com/stable/$basearch/main"
            gpgkey: https://repos.influxdata.com/influxdata-archive.key
            gpgcheck: true

        # >>> Osa 4.2: pakett, seadistusfail, keskkonnafail, teenus
    ```

Lisa märgise asemele neli ülesannet:

1. pakett `telegraf` on paigaldatud (`ansible.builtin.dnf`);
2. fail `konf/telegraf.conf` on kopeeritud kohta `/etc/telegraf/telegraf.conf` (`ansible.builtin.copy`, `src: telegraf.conf`, õigused `0644`), muutuse korral taaskäivitatakse teenus;
3. fail `/etc/default/telegraf` sisaldab kahte rida `INFLUX_URL=...` ja `INFLUX_TOKEN=...` (`copy` võtmega `content`), õigused `0600`, muutuse korral taaskäivitatakse teenus;
4. teenus `telegraf` töötab ja käivitub koos masinaga.

Lisa faili lõppu handler, mis taaskäivitab teenuse. Ülesandele 3 lisa `no_log: true`, et token ei jõuaks Ansible'i väljundisse.

??? tip "Vihje"
    N5 node_exporteri playbook'is olid samasugused ülesanded: `copy` koos `notify`, `systemd_service` ja handler. Muutujad `influx_url` ja `influx_token` on juba olemas, kasuta neid `content` sees.

??? example "Näidislahendus: neli ülesannet ja handler"
    ```yaml
        - name: Telegrafi pakett
          ansible.builtin.dnf:
            name: telegraf
            state: present

        - name: Seadistusfail
          ansible.builtin.copy:
            src: telegraf.conf
            dest: /etc/telegraf/telegraf.conf
            mode: "0644"
          notify: telegraf uuesti

        - name: Aadress ja token keskkonnafaili
          ansible.builtin.copy:
            dest: /etc/default/telegraf
            mode: "0600"
            content: |
              INFLUX_URL={{ influx_url }}
              INFLUX_TOKEN={{ influx_token }}
          no_log: true
          notify: telegraf uuesti

        - name: Teenus töötab
          ansible.builtin.systemd_service:
            name: telegraf
            state: started
            enabled: true

      handlers:
        - name: telegraf uuesti
          ansible.builtin.systemd_service:
            name: telegraf
            state: restarted
    ```

Käivita playbook. Inventar on kolm masinat, sest esimene play loeb faili `proxmox1`-st:

```bash
cd konf
ansible-playbook -i proxmox1,proxmox2,proxmox3, telegraf.yml
cd ..
```

??? success "Oodatav tulemus"
    `PLAY RECAP` all on `proxmox2` ja `proxmox3` `failed=0`. Teisel käivitusel on `changed=0`.

??? warning "Kui `influx_env` on määramata või `hostvars` annab vea"
    Esimene play peab olema käivitatud samas käsus. Kontrolli, et inventaris on `proxmox1` ja et fail `~/prometheus/saladus/influx.env` on olemas.

Kontrolli teenust ja logi:

```bash
ssh proxmox2 "systemctl is-active telegraf && sudo journalctl -u telegraf -n 5 --no-pager"
```

??? success "Oodatav tulemus"
    `active` ja logis on rida `Loaded outputs: influxdb_v3`. Veateateid `E!` ei ole.

??? warning "Kui logis on `connection refused` või `timeout`"
    Telegraf ei pääse `proxmox1` pordile 8181. Kontrolli `proxmox2`-st: `ssh proxmox2 "curl -s -o /dev/null -w '%{http_code}\n' http://<proxmox1-IP>:8181/health"`. Iga kolmekohaline vastus, näiteks `401`, tähendab, et port on lahti. Kui vastust ei tule, ava port `proxmox1` tulemüüris samamoodi nagu N5 osas 4.5 pordi 9100 puhul.

## Osa 5 · SQL-päringud

Mõne sekundi pärast on andmebaasis Telegrafi tabelid. Vaata, mis tabelid on tekkinud ja millised veerud on tabelis `mem`:

```bash
ssh proxmox1 "~/prometheus/iq query --database seire 'SHOW TABLES' | grep -v system"
ssh proxmox1 "~/prometheus/iq query --database seire 'SHOW COLUMNS FROM mem' | head -20"
```

??? success "Oodatav tulemus"
    Tabelid `cpu`, `disk`, `mem` ja `katse`. Tabelis `mem` on veerud `host`, `time`, `available`, `used_percent` ja teised mäluväljad.

Kirjuta päring, mis näitab iga masina keskmist mälukasutust protsentides viimase 5 minuti jooksul, ümardatult ühe komakohani. Salvesta tulemus:

```bash
ssh proxmox1 "~/prometheus/iq query --database seire '<sinu päring>'" > logid/n7-mem.txt
cat logid/n7-mem.txt
```

??? tip "Vihje"
    Loengu osas 5 on sama päring.

??? success "Oodatav tulemus"
    Kaks rida, kummagi masina hostinimi ja arv.

## Osa 6 · Grafana

### 6.1 Andmeallikas

Grafana vajab InfluxDB lugemiseks tokenit. Compose annab selle konteinerile keskkonnamuutujana failist `saladus/influx.env`, Grafana seadistusfail viitab muutujale `${INFLUX_TOKEN}` ([Provisioning](https://grafana.com/docs/grafana/latest/administration/provisioning/#using-environment-variables)).

Lisa failis `konf/compose.yaml` teenusele `grafana` rida:

```yaml
    env_file: ./saladus/influx.env
```

Loo fail `konf/grafana/influxdb.yml`:

???+ example "Fail `konf/grafana/influxdb.yml`"
    ```yaml
    apiVersion: 1

    datasources:
      - name: InfluxDB
        type: influxdb
        access: proxy
        url: http://influxdb3:8181
        jsonData:
          version: SQL
          dbName: seire
          insecureGrpc: true
        secureJsonData:
          token: ${INFLUX_TOKEN}
    ```

Võti `insecureGrpc: true` tähendab, et ühendus on ilma TLS-ita. SQL-päringud käivad üle gRPC protokolli, mitte tavalise HTTP kaudu.

```bash
scp -r konf/compose.yaml konf/grafana proxmox1:prometheus/
ssh proxmox1 "cd ~/prometheus && docker compose up -d grafana"
```

Ava Grafanas **Connections → Data sources → InfluxDB** ja vajuta **Test**.

??? success "Oodatav tulemus"
    Teade, et andmeallikas töötab, ja tabelite arv.

??? warning "Kui test annab vea"
    Vaata logi: `ssh proxmox1 "cd ~/prometheus && docker compose logs grafana | grep -i influx | tail"`. `Unauthenticated` tähendab, et token ei jõudnud Grafanasse: kontrolli, et `env_file` rida on teenuse `grafana` all ja konteiner on uuesti loodud (`docker compose up -d grafana`). `connection refused` tähendab valet aadressi: see peab olema `http://influxdb3:8181`.

### 6.2 Kaks paneeli kõrvuti

Tee uus töölaud `N7` ja sinna kaks paneeli sama masina saadaval mäluga. Mõlemal paneelil on ühik **bytes(IEC)**.

1. Paneel `Prometheus`, andmeallikas **Prometheus**: `node_memory_MemAvailable_bytes{instance="<proxmox2-IP>:9100"}`.
2. Paneel `InfluxDB`, andmeallikas **InfluxDB**, režiim **Code**:

```sql
SELECT time, available FROM mem
WHERE host = '<proxmox2 hostinimi>' AND $__timeFilter(time)
ORDER BY time
```

Hostinime näed osa 5 väljundist. Vali töölaua ajavahemikuks viimased 15 minutit.

??? success "Oodatav tulemus"
    Mõlemal paneelil on üks joon ja väärtused on peaaegu samad. Kui suumid sisse, on näha, et punktid ei ole täpselt samal ajahetkel.

Salvesta mõlema allika viimane väärtus samasse faili:

```bash
ssh proxmox1 "curl -s localhost:9090/api/v1/query --data-urlencode 'query=node_memory_MemAvailable_bytes'" > logid/n7-vordlus.txt
ssh proxmox1 "~/prometheus/iq query --database seire \"SELECT host, available, time FROM mem WHERE time > now() - INTERVAL '30 seconds'\"" >> logid/n7-vordlus.txt
cat logid/n7-vordlus.txt
```

??? question "Miks ei ole väärtused täpselt samad?"
    Mõlemad loevad faili `/proc/meminfo` rida `MemAvailable`.

    ??? success "Vastus"
        Prometheus küsib oma ajakava järgi ja Telegraf saadab oma ajakava järgi. Mõõtmised on tehtud eri sekunditel ja mälu muutub pidevalt.

## Osa 7 · Masin vaikib

Peata `proxmox3`-s nii node_exporter kui ka Telegraf:

```bash
ssh proxmox3 "sudo systemctl stop node_exporter telegraf"
```

**Ennusta:** kumb süsteem näitab, et `proxmox3` andmed ei tule, ja kuidas?

Oota üks minut ja salvesta, mida kumbki näitab:

```bash
ssh proxmox1 "curl -s localhost:9090/api/v1/query --data-urlencode 'query=up{job=\"node\"}'" > logid/n7-rike.txt
ssh proxmox1 "~/prometheus/iq query --database seire 'SELECT host, max(time) AS viimane FROM mem GROUP BY host'" >> logid/n7-rike.txt
cat logid/n7-rike.txt
```

??? success "Oodatav tulemus"
    Prometheuse vastuses on `proxmox3` mõõdiku `up` väärtus `"0"`. InfluxDB-s ei ole viga: `proxmox3` viimane aeg on lihtsalt umbes minuti võrra vanem kui `proxmox2` oma. Grafana paneel InfluxDB andmetega lõpeb seal, kus Telegraf peatati.

Käivita teenused uuesti:

```bash
ssh proxmox3 "sudo systemctl start node_exporter telegraf"
```

Kui N6 Alertmanager töötab, tuli Discordi ka `MasinEiVasta` teade. Telegrafi peatamise kohta teadet ei tulnud.

## Osa 8 · Kokkuvõte

Vasta README jaotises **Osa 8**:

1. Kumb masin alustab andmete liikumist Prometheuse teel ja kumb Telegrafi teel?
2. Kuidas said osas 7 teada, et `proxmox3` andmed ei jõua InfluxDB-sse? Kuidas teeks selle kohta alarmi?
3. Mille poolest erinesid osas 6 kahe paneeli väärtused ja millest see tuleb?

InfluxDB ja Telegraf võivad pärast praktikumi seisma jääda: `ssh proxmox1 "cd ~/prometheus && docker compose stop influxdb3"` ja `ssh proxmox2 "sudo systemctl stop telegraf"`, sama `proxmox3`-s.

??? note "Kontrollnimekiri"
    - [ ] InfluxDB töötab Compose'i projektis, token on failis `saladus/influx.env` ainult `proxmox1`-s.
    - [ ] Andmebaas `seire` on loodud säilitusajaga 30 päeva.
    - [ ] Telegraf töötab `proxmox2`-s ja `proxmox3`-s, tabelid `cpu`, `mem` ja `disk` on olemas.
    - [ ] Grafanas on InfluxDB andmeallikas failist ja töölaual kaks paneeli sama mäluga.
    - [ ] Failides `logid/n7-mem.txt`, `logid/n7-vordlus.txt` ja `logid/n7-rike.txt` on päringute väljundid.
    - [ ] Tokenit ei ole repositooriumis.

## Töö esitamine

Repositooriumis on Compose'i projekt, Telegrafi seadistus, playbook, Grafana andmeallikas, tõendid ja README vastused. Kontrolli enne lisamist, et tokenit ei ole ühelgi failil:

```bash
grep -rl "apiv3_" . --exclude-dir=.git || echo "tokenit pole"
git add README.md konf logid
git commit -m "Praktikum 7: agent saadab mõõdikud"
git push
```

Tulemuse näed Classroom 50-s.

## Lisaülesanded

??? example "1 · Protsessor kahest allikast"
    Lisa töölauale protsessori kasutuse paneel mõlemast allikast. Telegrafi tabelis `cpu` on väli `usage_idle` ja silt `cpu` väärtusega `cpu-total`. Kirjuta SQL-päring, mis annab kasutuse protsentides (`100 - usage_idle`), ja võrdle seda N6 PromQL-i päringuga.

??? example "2 · Telegraf kontrollib veebilehte"
    Telegrafi plugin [http_response](https://docs.influxdata.com/telegraf/v1/input-plugins/http_response/) küsib veebiaadressi ja salvestab vastuse koodi ning aja. Lisa see `proxmox2` seadistusse nii, et see kontrollib `http://<proxmox1-IP>:3000/api/health`. Leia tabelist `http_response` vastuse aja keskmine viimase 10 minuti jooksul.

??? example "3 · Säilitusaeg"
    Loo andmebaas `luhike` säilitusajaga `1h` ja kirjuta sinna üks rida. Leia dokumentatsioonist ([Data retention](https://docs.influxdata.com/influxdb3/core/reference/internals/data-retention/)), millal täpselt rida kustub ja kas päring näeb seda pärast tunni möödumist.

??? example "4 · Alarm vaikivale masinale"
    Tee Grafanas alarmireegel andmeallikaga **InfluxDB** ([Grafana Alerting](https://grafana.com/docs/grafana/latest/alerting/)), mis kontrollib iga masina viimast mõõtmist. Seadista olek **No data** nii, et see annab teate. Peata `proxmox3` Telegraf ja vaata, millal reegel muutub.

??? example "5 · Explorer"
    InfluxDB 3 veebiliides on **Explorer** ([InfluxDB 3 Explorer](https://docs.influxdata.com/influxdb3/explorer/)). Leia paigaldusjuhendist ([Install Explorer](https://docs.influxdata.com/influxdb3/explorer/install/)), kuidas see Dockeris käivitada, ja lisa see teenusena faili `konf/compose.yaml`. Ühenda Explorer InfluxDB-ga (aadress `http://influxdb3:8181`, token, andmebaas `seire`) ja käivita seal osa 5 päring. Võrdle Grafanaga: mida saab Exploreris teha, mida Grafanas ei saa?

??? example "6 · Processing Engine"
    InfluxDB 3 saab käivitada Pythoni pluginaid andmebaasi sees ([Processing Engine](https://docs.influxdata.com/influxdb3/core/plugins/), [Get started: Process data](https://docs.influxdata.com/influxdb3/core/get-started/process/)). Processing Engine töötab ainult siis, kui serveril on pluginate kaust (`--plugin-dir`). Ametlikus Dockeri image'is on see keskkonnamuutujaga `INFLUXDB3_PLUGIN_DIR=/plugins` juba määratud. Vali InfluxData [pluginate kogust](https://github.com/influxdata/influxdb3_plugins) tihendamise (downsampling) plugin. Seadista trigger ajakavaga ([create trigger](https://docs.influxdata.com/influxdb3/core/reference/cli/influxdb3/create/trigger/)), mis kirjutab tabeli `mem` minutikeskmised andmebaasi `seire_minut`. Kontrolli SQL-iga, mitu rida on mõlemas tabelis 10 minuti kohta.


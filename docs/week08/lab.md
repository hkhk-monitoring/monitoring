---
tags:
  - Monitooring
  - Loki
  - Grafana
  - Praktikum
---

# Praktikum: logid sildi järgi

Täna lisad `proxmox1` Compose'i projekti logide andmebaasi Loki ja agendi Alloy. `proxmox2` ja `proxmox3` saadavad oma logid Alloyle ja Grafanas otsid neid siltide järgi. Lõpus teed ebaõnnestunud sisselogimistest graafiku.

**Edenemine:** laboritahvel <http://192.168.125.187:8092/> (VPN-iga).

## Algseis ja tulemus

Praktikum eeldab, et `proxmox1`-s on N6 Compose'i projekt `~/prometheus` Prometheuse ja Grafanaga. Kui seda pole, on osas 1 käsud, millega selle starteri näidisfailidest käivitad.

Sinu ülesanne:

- lisa Compose'i projekti teenused `loki` ja `alloy`;
- seadista `proxmox2` ja `proxmox3` saatma logid Alloyle;
- leia Grafanas oma testkirje ja ebaõnnestunud sisselogimised;
- salvesta päringute tulemused kausta `logid/` ja vasta README küsimustele.

Faile kontrollib GitHubis automaatkontroll, edenemist näed laboritahvlil.

??? abstract "Õpiväljundid"
    Pärast loengut ja praktikumi oskad:

    1. selgitada, miks logid kogutakse ühte kohta;
    2. eristada logikirje silte ja teksti;
    3. kirjeldada logi teekonda masinast Grafanasse: rsyslog, Alloy, Loki;
    4. kirjutada LogQL-päringu, mis valib logid sildi järgi ja filtreerib teksti;
    5. teha logidest graafiku, mis loeb kirjeid ajas.

??? note "Tabel 8.4. Sõnastik"
    | Mõiste | Inglise keeles | Tähendus |
    |---|---|---|
    | silt | label | kust kirje tuli, näiteks `host`, `app` |
    | voog | stream | sama siltidega kirjed |
    | Loki | | logide andmebaas, register ainult siltidest |
    | Alloy | | agent, mis võtab logid vastu ja saadab Lokisse |
    | LogQL | | Loki päringukeel |
    | sildivalik | stream selector | `{app="sshd"}` |
    | reafilter | line filter | <code>&#124;= "tekst"</code> |

```mermaid
flowchart LR
  subgraph p23["proxmox2 ja proxmox3"]
    R["rsyslog"]
  end
  subgraph p1["proxmox1, ~/prometheus"]
    A["alloy :1514"] --> K["loki :3100"]
    G["grafana :3000"] -->|päring| K
    P["prometheus :9090"]
  end
  R -->|"TCP 1514"| A
  B["sinu arvuti: brauser, ssh, ansible, git"] --> G
```

Joonis 8.8. Praktikumi masinad ja teenused (Talvik, 2026).

Failid on näidatud tervikuna. Kui tuleb veateade, ava plokk, mis algab sõnaga **Kui**. Rida **Ennusta** tähendab, et enne käsku mõtled läbi, mis juhtub.

## Abi ja taastamine

- Teenuse logi: `ssh proxmox1 "cd ~/prometheus && docker compose logs --tail 30 <teenus>"`.
- Teenuse uuesti loomine pärast faili muutmist: `ssh proxmox1 "cd ~/prometheus && docker compose up -d <teenus>"`.
- Loki algusest, kõik logid kustuvad: `ssh proxmox1 "cd ~/prometheus && docker compose rm -sf loki && docker volume rm prometheus_loki-data && docker compose up -d loki"`.
- Küsimused kirjuta Classroomi repositooriumis issue'na, õpetaja vastab seal.

??? warning "Kui VPN ei ühendu või `proxmox1` ei vasta"
    Kontrolli kõigepealt, kas VPN on ühendatud ja kas laboritahvel avaneb. Kui `ssh proxmox1` ei tööta ka 10 minuti pärast, tee osa 7 LogQL-päringud Grafana avalikus demos <https://play.grafana.org>: menüü **Explore**, andmeallikas, mille nimes on **Loki**. Kirjuta kasutatud päringud ja nende tulemus lühidalt faili `logid/n8-demo.txt` ning lisa issue, et `proxmox1` ei olnud kättesaadav. Masinatega osad teed järgmisel korral.

??? info "Testitud versioonid"
    Loki 3.7.9 (`grafana/loki:3.7.9`), Grafana Alloy 1.22.0 (`grafana/alloy:v1.22.0`), Grafana 13.2.6, rsyslog AlmaLinux 9 paketist.

## Osa 1 · Repositoorium ja algseis

Loki ja Alloy lähevad samasse Compose'i projekti, kus N6-s töötasid Prometheus ja Grafana. Ava Classroom 50 link ([Praktikum 8 - Logid sildi järgi](https://classroom50.org/hkhk-monitoring/it24-monitooring/assignments)), klooni oma repositoorium ja kopeeri sinna projekt `proxmox1`-st:

```bash
git clone <sinu-repo-URL>
cd <repo-kaust>
scp proxmox1:prometheus/compose.yaml konf/
scp -r proxmox1:prometheus/config proxmox1:prometheus/grafana konf/
ls konf
```

??? success "Oodatav tulemus"
    Kaustas `konf/` on `compose.yaml` ning kaustad `config` ja `grafana`. Kui tegid N7, on failis ka teenused `influxdb3` ja `telegraf`.

??? warning "Kui `proxmox1`-s pole kausta `~/prometheus`"
    N6 Grafana ei ole sul tehtud. Kasuta starteri näidisfaile kaustas `konf/alus/`. Asenda failis `konf/alus/config/prometheus.yml` kohad `<proxmox2-IP>` ja `<proxmox3-IP>` masinate aadressidega (`ssh proxmox2 hostname -I`) ja käivita:

    ```bash
    cp -r konf/alus/compose.yaml konf/alus/config konf/alus/grafana konf/
    ssh proxmox1 "mkdir -p ~/prometheus"
    scp -r konf/compose.yaml konf/config konf/grafana proxmox1:prometheus/
    ssh proxmox1 "cd ~/prometheus && docker compose up -d"
    ```

    Grafana esimene sisselogimine on `http://<proxmox1-IP>:3000`, kasutajanimi ja parool `admin`, siis küsitakse uut parooli.

Loki ja Alloy vajavad kokku umbes 300 MB mälu. Kontrolli, et `proxmox1`-s on veerus `available` vähemalt 600 MB:

```bash
ssh proxmox1 "free -h"
```

??? warning "Kui `available` on alla 600 MB"
    Peata teenused, mida täna vaja pole. N7 InfluxDB ja Telegraf: `ssh proxmox1 "cd ~/prometheus && docker compose stop influxdb3 telegraf"`. N2 Zabbix: `ssh proxmox1 "cd ~/zabbix && docker compose stop"`. Peatatud teenuste andmed jäävad alles ja `docker compose start` käivitab need uuesti.

## Osa 2 · Loki

Taust: [loengu osa 2](lecture.md#2-silt-ja-tekst). Osa lõpuks töötab Loki ja vastab päringutele. Lokil on konteineris vaikimisi seadistusfail, mis hoiab andmeid kaustas `/loki`, seega eraldi seadistusfaili pole vaja ([Install Loki with Docker](https://grafana.com/docs/loki/latest/setup/install/docker/)). Lisa faili `konf/compose.yaml` teenus `loki`:

???+ example "Failiosa: teenus loki"
    ```yaml
      loki:
        image: grafana/loki:3.7.9
        command: -config.file=/etc/loki/local-config.yaml
        ports:
          - "127.0.0.1:3100:3100"
        volumes:
          - loki-data:/loki
        restart: unless-stopped
    ```

Lisa `loki-data` ka faili lõpus olevasse plokki `volumes:`, et logid jääksid alles ka siis, kui konteiner luuakse uuesti. Port on avatud ainult `proxmox1` sees, sest Alloy ja Grafana on samas Compose'i projektis.

```bash
scp konf/compose.yaml proxmox1:prometheus/
ssh proxmox1 "cd ~/prometheus && docker compose up -d loki"
ssh proxmox1 "sleep 20; curl -s localhost:3100/ready"
```

??? success "Oodatav tulemus"
    Viimane käsk vastab `ready`. Kui vastus on `Ingester not ready`, oota veel 20 sekundit ja küsi uuesti.

??? warning "Kui konteiner taaskäivitub korduvalt"
    Vaata logi: `ssh proxmox1 "cd ~/prometheus && docker compose logs --tail 30 loki"`. `permission denied` tähendab, et andmeköide on kaust (`./loki-data:`), mitte nimega köide (`loki-data:`). `yaml: line …` tähendab taande viga: teenus `loki` peab olema samal taandel kui `prometheus`.

**Ennusta:** Lokis pole veel ühtegi logi. Mida vastab Loki küsimusele, mis sildid tal on?

```bash
ssh proxmox1 "curl -s localhost:3100/loki/api/v1/labels"
```

??? success "Oodatav tulemus"
    `{"status":"success"}` ilma andmeteta või tühja loendiga. Sildid tekivad alles koos esimese kirjega.

## Osa 3 · Alloy

Taust: [loengu osa 3](lecture.md#3-logi-teekond). Osa lõpuks ootab Alloy pordil 1514 syslogi kirjeid ja saadab need Lokisse. Alloy seadistusfailis on komponendid, mis on üksteisega ühendatud: üks võtab kirjed vastu, teine paneb sildid ja kolmas saadab need edasi ([loki.source.syslog](https://grafana.com/docs/alloy/latest/reference/components/loki/loki.source.syslog/)).

Failis on kolm komponenti. `loki.source.syslog` võtab kirje vastu ja paneb sildid reeglite järgi, mis on kirjas komponendis `loki.relabel`. Real `forward_to` on kirjas, kellele komponent kirje edasi annab:

```mermaid
flowchart LR
  R["rsyslog<br>proxmox2, proxmox3"] -->|"TCP 1514"| S["loki.source.syslog<br>võtab kirje vastu, paneb sildid"]
  L["loki.relabel<br>reeglid: host, app, level"] -.->|relabel_rules| S
  S -->|forward_to| W["loki.write<br>saadab edasi"]
  W -->|"HTTP 3100"| K["Loki"]
```

Joonis 8.9. Alloy komponendid failis `config.alloy` (Talvik, 2026).

Loo fail `konf/alloy/config.alloy`:

???+ example "Fail `konf/alloy/config.alloy`"
    ```alloy
    // Sildid syslogi päisest: masin, programm ja raskusaste
    loki.relabel "sildid" {
      forward_to = []

      rule {
        source_labels = ["__syslog_message_hostname"]
        target_label  = "host"
      }
      rule {
        source_labels = ["__syslog_message_app_name"]
        target_label  = "app"
      }
      rule {
        source_labels = ["__syslog_message_severity"]
        target_label  = "level"
      }
    }

    // Võtab vastu syslogi kirjed proxmox2-st ja proxmox3-st
    loki.source.syslog "masinad" {
      listener {
        address  = "0.0.0.0:1514"
        protocol = "tcp"
        labels   = { job = "syslog" }
      }
      relabel_rules = loki.relabel.sildid.rules
      forward_to    = [loki.write.loki.receiver]
    }

    // Saadab kirjed Lokisse
    loki.write "loki" {
      endpoint {
        url = "http://loki:3100/loki/api/v1/push"
      }
    }
    ```

Syslogi päises on masina nimi, programmi nimi ja raskusaste. Alloy annab neile ajutised nimed `__syslog_message_…` ja `loki.relabel` teeb neist sildid `host`, `app` ja `level`. Kirjeldust, kasutajanime ega IP-aadressi sildiks ei tehta, need jäävad teksti.

Lisa faili `konf/compose.yaml` teenus `alloy` ([Run Alloy in a Docker container](https://grafana.com/docs/alloy/latest/set-up/install/docker/)):

???+ example "Failiosa: teenus alloy"
    ```yaml
      alloy:
        image: grafana/alloy:v1.22.0
        command:
          - run
          - --server.http.listen-addr=0.0.0.0:12345
          - --storage.path=/var/lib/alloy/data
          - /etc/alloy/config.alloy
        ports:
          - "1514:1514"
          - "12345:12345"
        volumes:
          - ./alloy/config.alloy:/etc/alloy/config.alloy:ro
        depends_on:
          - loki
        restart: unless-stopped
    ```

Port 1514 peab olema avatud kõigile masinatele, sest `proxmox2` ja `proxmox3` saadavad sinna logid. Port 12345 on Alloy veebiliides.

```bash
scp -r konf/compose.yaml konf/alloy proxmox1:prometheus/
ssh proxmox1 "cd ~/prometheus && docker compose up -d alloy && docker compose ps alloy"
```

Ava brauseris `http://<proxmox1-IP>:12345`.

??? success "Oodatav tulemus"
    Konteiner on olekus `Up`. Alloy veebiliideses on kolm komponenti, `loki.relabel.sildid`, `loki.source.syslog.masinad` ja `loki.write.loki`, ning kõik on rohelised (**healthy**). Vajuta **Graph**, et näha, kuidas komponendid on ühendatud.

??? warning "Kui komponent on punane või konteiner taaskäivitub"
    Vaata logi: `ssh proxmox1 "cd ~/prometheus && docker compose logs --tail 30 alloy"`. Rida `Error: … expected …` näitab faili `config.alloy` rea numbrit: tavaliselt puudub sulg `}` või jutumärk. Paranda fail, kopeeri see uuesti ja käivita `docker compose restart alloy`.

## Osa 4 · Masinad saadavad logid

Taust: [loengu osa 3](lecture.md#3-logi-teekond). Osa lõpuks saadavad `proxmox2` ja `proxmox3` kõik oma logid Alloyle. rsyslog on mõlemas masinas olemas. Sellele lisatakse üks reegel failis `/etc/rsyslog.d/loki.conf`, mis saadab kõik kirjed (`*.*`) `proxmox1` pordile 1514 ([rsyslog omfwd](https://www.rsyslog.com/doc/configuration/modules/omfwd.html)):

<figure markdown="span">
  ![proxmox2 ja proxmox3 programmid kirjutavad logi, rsyslog saadab kirjed TCP pordile 1514, kus Alloy võtab need vastu, paneb sildid host, app ja level ning saadab pordile 3100 Lokisse.](../images/n08_teekond_loki.png){ width="760" }
  <figcaption>Joonis 8.10. Selle osa lõpuks liigub kirje masinast Lokisse (Talvik, 2026).</figcaption>
</figure>

- `template="RSYSLOG_SyslogProtocol23Format"` saadab kirje kujul, kus päises on masina ja programmi nimi eraldi väljadena (RFC 5424);
- `TCP_Framing="octet-counted"` paneb iga kirje ette selle pikkuse, nii et Alloy teab, kus kirje lõpeb;
- `queue.type="LinkedList"` hoiab kirjeid järjekorras, kui `proxmox1` ei vasta, ja saadab need hiljem.

Kui tegid N1, saadab rsyslog logid ka keskserverisse. See reegel jääb alles, uus reegel lisatakse selle kõrvale.

Loo playbook `konf/loki-saatja.yml`. Asenda `PROXMOX1-IP` `proxmox1` aadressiga (`ssh proxmox1 hostname -I`, esimene aadress):

???+ example "Fail `konf/loki-saatja.yml`"
    ```yaml
    - name: rsyslog saadab logid Alloyle
      hosts: all
      become: true
      tasks:
        - name: Saatmise reegel
          ansible.builtin.copy:
            dest: /etc/rsyslog.d/loki.conf
            mode: "0644"
            content: |
              *.* action(type="omfwd" target="PROXMOX1-IP" port="1514" protocol="tcp"
                         template="RSYSLOG_SyslogProtocol23Format" TCP_Framing="octet-counted"
                         queue.type="LinkedList" action.resumeRetryCount="-1")
          notify: Taaskäivita rsyslog

      handlers:
        - name: Taaskäivita rsyslog
          ansible.builtin.service:
            name: rsyslog
            state: restarted
    ```

```bash
ansible-playbook -i proxmox2,proxmox3, konf/loki-saatja.yml
ssh proxmox2 "sudo rsyslogd -N1"
```

??? success "Oodatav tulemus"
    Playbook näitab mõlemal masinal `changed` ja handler taaskäivitab rsyslogi. `rsyslogd -N1` lõpeb reaga `End of config validation run`, ilma `error` reata.

??? warning "Kui `rsyslogd -N1` näitab viga"
    Rea number on veateates. Tavaliselt on reeglis puudu jutumärk või sulg. Paranda playbook ja käivita uuesti: handler taaskäivitab rsyslogi ainult siis, kui fail muutus.

Nüüd saada testkirje. Programm `logger` kirjutab kirje süsteemi logisse, sealt saadab rsyslog selle edasi. Silt `-t n08test` on programmi nimi, sellest saab Lokis silt `app`:

Testkirjes peab olema sinu GitHubi kasutajanimi väikeste tähtedega. Asenda käskudes `SINU-KASUTAJANIMI`. Autograde otsib kirjetest just selle repositooriumi omaniku nime, seega teise õppija fail siia ei sobi.

**Ennusta:** kirje kirjutatakse `proxmox2` logisse. Mis sildid on sellel Lokis?

```bash
ssh proxmox2 'logger -t n08test "kontroll SINU-KASUTAJANIMI $(hostname) $(date +%s)"'
ssh proxmox3 'logger -t n08test "kontroll SINU-KASUTAJANIMI $(hostname) $(date +%s)"'
ssh proxmox1 'sleep 5; curl -sG localhost:3100/loki/api/v1/query_range --data-urlencode "query={app=\"n08test\"}" --data-urlencode "since=1h"' > logid/n8-test.txt
cat logid/n8-test.txt
```

??? success "Oodatav tulemus"
    Vastuses on `"status":"success"` ja kaks voogu (`stream`). Ühel on `"host":"<proxmox2 nimi>"`, teisel proxmox3 nimi. Mõlemal on `"app":"n08test"`, `"job":"syslog"` ja `"level":"notice"`, all on kirje tekst `kontroll <sinu kasutajanimi> …`.

??? warning "Kui `result` on tühi (`\"result\":[]`)"
    Kontrolli järjest:

    1. Kas `proxmox2` jõuab porti 1514: `ssh proxmox2 "timeout 3 bash -c '</dev/tcp/PROXMOX1-IP/1514' && echo lahti || echo kinni"`. Kui `kinni`, ava port `proxmox1` tulemüüris: `ssh proxmox1 "sudo firewall-cmd --permanent --add-port=1514/tcp && sudo firewall-cmd --reload"`.
    2. Kas rsyslog saadab: `ssh proxmox2 "sudo journalctl -u rsyslog --since '-10min' | tail"`. Rida `omfwd … suspended` tähendab, et ühendus ei õnnestunud, vaata punkti 1.
    3. Kas Alloy sai kirje: `ssh proxmox1 "cd ~/prometheus && docker compose logs --tail 20 alloy"`. Rida `error parsing syslog` tähendab, et rsyslogi reeglis on vale `template` või `TCP_Framing`.

    Kui oled vea parandanud, saada uus testkirje. rsyslog saadab järjekorras olnud kirjed minuti jooksul ise.

## Osa 5 · Grafana Explore

Taust: [loengu osad 2 ja 4](lecture.md#4-logql). Osa lõpuks on Grafanas Loki andmeallikas ja leiad oma testkirje. Grafana vajab Loki aadressi samamoodi nagu N6-s Prometheuse oma ([Loki data source](https://grafana.com/docs/grafana/latest/datasources/loki/)).

Loo fail `konf/grafana/loki.yml`:

???+ example "Fail `konf/grafana/loki.yml`"
    ```yaml
    apiVersion: 1

    datasources:
      - name: Loki
        type: loki
        access: proxy
        url: http://loki:3100
    ```

```bash
scp konf/grafana/loki.yml proxmox1:prometheus/grafana/
ssh proxmox1 "cd ~/prometheus && docker compose restart grafana"
```

Ava Grafanas **Connections → Data sources → Loki** ja vajuta lehe allosas **Test**.

??? success "Oodatav tulemus"
    Roheline teade, et andmeallikas on ühendatud ja sildid on leitud.

??? warning "Kui andmeallikat Loki ei ole"
    Grafana loeb andmeallikad ainult käivitumisel. Kontrolli, et fail on `proxmox1` kaustas `~/prometheus/grafana/` (`ssh proxmox1 "ls ~/prometheus/grafana"`), ja taaskäivita Grafana uuesti.

Ava **Explore** ja vali ülevalt andmeallikas **Loki**. Päringuväljas vali **Label browser** või kirjuta päring koodirežiimis (**Code**):

1. `{app="n08test"}`, ajavahemik **Last 1 hour**, vajuta **Run query**;
2. vajuta ühel kirjel, et näha selle silte.

??? success "Oodatav tulemus"
    Kaks kirjet tekstiga `kontroll …`, üks kummastki masinast. Kirje avamisel on näha sildid `host`, `app`, `job` ja `level`.

Nüüd vaata, milliseid programme masinates üldse on. Kirjuta päring, mis näitab `proxmox2` kõiki kirjeid viimase tunni jooksul, ja vaata **Label browser**-is sildi `app` väärtusi.

??? example "Näidislahendus"
    ```text
    {host="<proxmox2 nimi>"}
    ```

    Silt `app` on näiteks `sshd`, `systemd`, `sudo`, `CROND`, `n08test`. Iga programm on eraldi voog.

**Ennusta:** päring `{job="syslog"} |= "kontroll"` ja päring `{app="n08test"}` annavad sama tulemuse. Kumb loeb Lokis läbi rohkem teksti?

??? success "Oodatav tulemus"
    Esimene. Silt `job="syslog"` on kõigil kirjetel, seega loeb Loki läbi kõigi programmide kogu teksti ja otsib sealt sõna `kontroll`. Teine päring valib registri järgi ainult voo `n08test`.

## Osa 6 · Ebaõnnestunud sisselogimised

Taust: [loengu osa 4](lecture.md#4-logql). Osa lõpuks on sul päring ja graafik, mis näitavad ebaõnnestunud SSH-sisselogimisi. Seda vaadatakse töökohas iga päev: palju katseid olematute kasutajanimedega tähendab, et keegi proovib parooli ära arvata.

Päring koosneb kolmest osast, mis töötavad üksteise järel. Selles osas kirjutad need ükshaaval:

```mermaid
flowchart LR
  A["{app=&quot;sshd&quot;}<br>sildivalik: register leiab voo"] --> B["|= &quot;Invalid user&quot;<br>reafilter: loeb voo teksti"]
  B --> C["count_over_time(… [5m])<br>loeb kirjed kokku"]
  C --> D["sum by (host)<br>üks arv masina kohta"]
```

Joonis 8.11. LogQL-päringu osad (Talvik, 2026).

Tekita `proxmox3`-st kümme sisselogimiskatset `proxmox2`-sse kasutajatega, keda ei ole olemas. `BatchMode=yes` tähendab, et parooli ei küsita ja katse lõpeb kohe:

```bash
ssh proxmox3 'for u in admin test oracle guest ubuntu admin test SINU-KASUTAJANIMI SINU-KASUTAJANIMI SINU-KASUTAJANIMI; do ssh -o BatchMode=yes -o StrictHostKeyChecking=no -o ConnectTimeout=3 $u@PROXMOX2-IP true 2>/dev/null; done; echo valmis'
```

Asenda `PROXMOX2-IP` `proxmox2` aadressiga ja `SINU-KASUTAJANIMI` oma GitHubi kasutajanimega väikeste tähtedega, kolmes kohas. Autograde otsib tulemusest vähemalt kolme katset sinu nimega.

Kirjuta Explore'is päring, mis näitab ainult `sshd` kirjeid, kus on tekst `Invalid user`.

??? example "Näidislahendus"
    ```text
    {app="sshd"} |= "Invalid user"
    ```

    Kirjed on kujul `Invalid user oracle from 192.168.125.x port …`. Kasutajanimi ja IP-aadress on tekstis, mitte sildis.

Salvesta sama päringu tulemus:

```bash
ssh proxmox1 'curl -sG localhost:3100/loki/api/v1/query_range --data-urlencode "query={app=\"sshd\"} |= \"Invalid user\"" --data-urlencode "since=1h"' > logid/n8-sshd.txt
grep -o "Invalid user [a-zA-Z0-9-]*" logid/n8-sshd.txt | sort | uniq -c
```

??? success "Oodatav tulemus"
    Iga kasutajanimi koos arvuga, kokku vähemalt 10 katset. `admin` ja `test` on kaks korda, sinu kasutajanimi kolm korda.

Nüüd tee logidest graafik. Kui päring algab funktsiooniga, näitab Explore logide asemel graafikut. Järgmine päring loeb, mitu ebaõnnestunud katset tuli igas 5-minutilises vahemikus masinate kaupa:

```text
sum by (host) (count_over_time({app="sshd"} |= "Invalid user" [5m]))
```

??? success "Oodatav tulemus"
    Logide asemel on graafik, millel on joon `proxmox2` kohta. Joon tõuseb kümneni ja langeb 5 minuti pärast nulli.

Lisa see graafik töölauale: **Add to dashboard → New dashboard**, nimeta paneel `Ebaõnnestunud sisselogimised` ja töölaud `N8`, salvesta.

**Ennusta:** kordad sisselogimiskatseid `proxmox3`-st `proxmox3` enda vastu (`ssh proxmox3` ja sama tsükkel `PROXMOX3-IP`-ga). Mitu joont on graafikul?

??? success "Oodatav tulemus"
    Kaks joont: `proxmox2` ja `proxmox3`. `sum by (host)` teeb iga masina jaoks eraldi joone.

Grafana küsib kõike seda Loki API kaudu. Sama saab teha käsurealt, ja nii teeb seda ka skript või häirereegel. Küsi kõigepealt, mis väärtused on siltidel `host` ja `app`:

```bash
ssh proxmox1 'curl -s localhost:3100/loki/api/v1/label/host/values; echo; curl -s localhost:3100/loki/api/v1/label/app/values; echo' > logid/n8-sildid.txt
cat logid/n8-sildid.txt
```

??? success "Oodatav tulemus"
    Kaks rida JSON-it. Esimeses on `proxmox2` ja `proxmox3` nimed, teises programmide nimed, nende hulgas `sshd` ja `n08test`. Kasutajanimesid ega IP-aadresse siin ei ole, sest need ei ole sildid.

Nüüd küsi sama arv, mida graafik näitas: mitu ebaõnnestunud katset on viimase tunni jooksul kummaski masinas. Aadress `query` annab ühe arvu praeguse hetke kohta, `query_range` andis kirjed ajavahemiku kohta:

```bash
ssh proxmox1 'curl -sG localhost:3100/loki/api/v1/query --data-urlencode "query=sum by (host) (count_over_time({app=\"sshd\"} |= \"Invalid user\" [1h]))"' > logid/n8-arv.txt
cat logid/n8-arv.txt
```

??? success "Oodatav tulemus"
    Vastuses on `"resultType":"vector"` ja iga masina kohta üks rida, näiteks `{"metric":{"host":"proxmox2"},"value":[1796800000,"10"]}`. Arv on tekstina jutumärkides.

??? warning "Kui `result` on tühi"
    Viimase tunni jooksul ei ole katseid olnud. Käivita osa alguse tsükkel uuesti ja küsi arv uuesti.

## Osa 7 · Kokkuvõte

Vasta README jaotises **Osa 7**:

1. Miks ei sobi kasutajanimi Lokis sildiks?
2. Kumb osa päringust `{app="sshd"} |= "Invalid user"` kasutab registrit ja kumb loeb teksti?
3. Kas Alloy küsib logisid masinatelt või saadavad masinad need ise? Kes alustab ühendust?
4. Mitu ebaõnnestunud katset näitab fail `logid/n8-arv.txt` kummagi masina kohta ja mitu neist tehti sinu kasutajanimega?

??? note "Kontrollnimekiri"
    - [ ] Loki vastab `ready`, Alloy veebiliideses on kolm rohelist komponenti.
    - [ ] `proxmox2` ja `proxmox3` failis `/etc/rsyslog.d/loki.conf` on saatmise reegel.
    - [ ] Failis `logid/n8-test.txt` on testkirjed mõlemast masinast.
    - [ ] Failis `logid/n8-sshd.txt` on ebaõnnestunud sisselogimised, nende hulgas kolm sinu kasutajanimega.
    - [ ] Failides `logid/n8-sildid.txt` ja `logid/n8-arv.txt` on Loki API vastused.
    - [ ] Grafanas on Loki andmeallikas ja töölaual `N8` graafik.

## Töö esitamine

Repositooriumis on Compose'i projekt, Alloy seadistus, playbook, Grafana andmeallikas, päringute tulemused ja README vastused.

```bash
git add README.md konf logid
git commit -m "Praktikum 8: logid sildi järgi"
git push
```

Tulemuse näed Classroom 50-s.

## Lisaülesanded

??? example "1 · proxmox1 enda logid"
    Alloy oskab lugeda ka `proxmox1` journalit ([loki.source.journal](https://grafana.com/docs/alloy/latest/reference/components/loki/loki.source.journal/)). Lisa faili `config.alloy` komponent `loki.source.journal` ja teenusele `alloy` ühendused `/var/log/journal:/var/log/journal:ro` ning `/etc/machine-id:/etc/machine-id:ro`. Sildid `host` ja `app` tulevad journali väljadest `__journal__hostname` ja `__journal_syslog_identifier`. Kontrolli, et päring `{host="<proxmox1 nimi>"}` annab kirjeid.

??? example "2 · Alarm logist"
    Tee osa 6 päringu peale Grafana alarmireegel nagu N6-s: tingimus on, et viimase 5 minuti jooksul on rohkem kui 5 ebaõnnestunud katset. Tekita katsed uuesti ja vaata, kas reegel läheb olekusse **Firing**.

??? example "3 · Mõõdik ja logi kõrvuti"
    Tee töölauale `N8` teine paneel Prometheuse andmetega, näiteks `proxmox2` protsessori kasutus. Käivita `proxmox2`-s koormus (`stress-ng --cpu 2 --timeout 60s`) ja vaata, kas samal ajal tekib logikirjeid. Grafanas saab hiirega valitud ajavahemiku kanda kõigile paneelidele korraga.

??? example "4 · Raskusaste"
    Kirjuta päring, mis näitab kõigi masinate kirjeid raskusastmega `err` või `crit`. Saada `proxmox3`-st testkirje `logger -p user.err -t n08test "viga"` ja kontrolli, et see on tulemuses.

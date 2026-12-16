---
tags:
  - Monitooring
  - OpenSearch
  - Fluent Bit
  - Praktikum
---

# Praktikum: logid täisotsinguga

Täna paned `proxmox1`-s tööle OpenSearchi, OpenSearch Dashboardsi ja logide vastuvõtja Fluent Biti. `proxmox2` ja `proxmox3` saadavad oma logid Fluent Bitile ja see kirjutab need OpenSearchi.

OpenSearch teeb registri igast sõnast. Otsingut ei pea alustama masinast ega programmist, piisab sõnast. Lõpus teed ebaõnnestunud sisselogimistest tulpdiagrammi masinate kaupa.

**Edenemine:** laboritahvel <http://192.168.125.187:8092/> (VPN-iga).

## Algseis ja tulemus

Praktikum eeldab, et `proxmox1`-s on Docker ja Docker Compose ning `proxmox2` ja `proxmox3` on Ansible'iga kättesaadavad. N8 Lokit ei ole vaja. Kui tegid N8, jääb selle rsyslogi reegel alles ja uus reegel lisatakse selle kõrvale.

Sinu ülesanne:

- loo `proxmox1`-s Compose'i projekt `~/opensearch` teenustega `opensearch`, `fluent-bit` ja `dashboards`;
- seadista `proxmox2` ja `proxmox3` saatma logid Fluent Bitile;
- leia OpenSearch Dashboardsis oma testkirje ja ebaõnnestunud sisselogimised;
- salvesta OpenSearchi API vastused kausta `logid/` ja vasta README küsimustele.

Faile kontrollib GitHubis automaatkontroll, edenemist näed laboritahvlil.

??? abstract "Õpiväljundid"
    Pärast loengut ja praktikumi oskad:

    1. selgitada, mille poolest erineb täistekstiotsingu register Loki sildiregistrist;
    2. kirjeldada logi teekonda masinast OpenSearch Dashboardsi: rsyslog, Fluent Bit, OpenSearch;
    3. otsida logidest sõna ja välja järgi DQL-iga;
    4. küsida OpenSearchi API-st kirjeid ja agregatsiooni;
    5. teha logidest diagrammi, mis loeb kirjed masinate kaupa kokku.

??? note "Tabel 9.4. Sõnastik"
    | Mõiste | Inglise keeles | Tähendus |
    |---|---|---|
    | dokument | document | üks logikirje JSON-kujul, väljadega `host`, `ident`, `message` |
    | indeks | index | dokumentide kogum, praktikumis üks indeks päevas: `logid-2026.12.17` |
    | väli | field | dokumendi osa, näiteks `host` või `message` |
    | pöördregister | inverted index | sõnade loend, iga sõna juures dokumendid, kus see esineb |
    | `text` ja `keyword` | | `text` jagatakse sõnadeks otsimiseks, `keyword` hoitakse tervikuna loendamiseks |
    | DQL | Dashboards Query Language | OpenSearch Dashboardsi otsingukeel, näiteks `ident:sshd` |
    | agregatsioon | aggregation | kirjete kokkulugemine rühmade kaupa |
    | Fluent Bit | | logide vastuvõtja ja saatja |

```mermaid
flowchart LR
  subgraph p23["proxmox2 ja proxmox3"]
    R["rsyslog"]
  end
  subgraph p1["proxmox1, ~/opensearch"]
    F["fluent-bit :601"] --> O["opensearch :9200"]
    D["dashboards :5601"] -->|päring| O
  end
  R -->|"TCP 601"| F
  B["sinu arvuti: brauser, ssh, ansible, git"] --> D
```

Joonis 9.6. Praktikumi masinad ja teenused (Talvik, 2026).

Failid on näidatud tervikuna. Kui tuleb veateade, ava plokk, mis algab sõnaga **Kui**. Rida **Ennusta** tähendab, et enne käsku mõtled läbi, mis juhtub.

## Abi ja taastamine

- Teenuse logi: `ssh proxmox1 "cd ~/opensearch && docker compose logs --tail 30 <teenus>"`.
- Teenuse uuesti loomine pärast faili muutmist: `ssh proxmox1 "cd ~/opensearch && docker compose up -d <teenus>"`.
- OpenSearch algusest, kõik logid kustuvad: `ssh proxmox1 "cd ~/opensearch && docker compose down && docker volume rm opensearch_os-data && docker compose up -d"`.
- Pärast praktikumi saad mälu vabastada: `ssh proxmox1 "cd ~/opensearch && docker compose stop"`. Andmed jäävad alles ja `docker compose start` käivitab teenused uuesti.
- Küsimused kirjuta Classroomi repositooriumis issue'na, õpetaja vastab seal.

??? warning "Kui VPN ei ühendu või `proxmox1` ei vasta"
    Kontrolli kõigepealt, kas VPN on ühendatud ja kas laboritahvel avaneb. Kui `ssh proxmox1` ei tööta ka 10 minuti pärast, tee osade 5 ja 6 otsingud OpenSearchi avalikus demos <https://playground.opensearch.org>. Ava menüüst **Discover** ja vali näidisandmed, mille nimes on **logs**. Otsi sõna `firefox`, siis `response:404` ja vaata, mis väljad on kirjetel. Kirjuta kasutatud päringud ja nende tulemus lühidalt faili `logid/n9-demo.txt` ning lisa issue, et `proxmox1` ei olnud kättesaadav. Masinatega osad teed järgmisel korral.

??? info "Versioonid"
    OpenSearch 3.10.0 (`opensearchproject/opensearch:3.10.0`), OpenSearch Dashboards 3.10.0 (`opensearchproject/opensearch-dashboards:3.10.0`), Fluent Bit 5.2.2 (`fluent/fluent-bit:5.2.2`), rsyslog AlmaLinux 9 paketist.

## Osa 1 · Repositoorium ja mälu

OpenSearch on Java programm ja vajab rohkem mälu kui Loki. Selle osa lõpuks on sul repositoorium kloonitud ja `proxmox1`-s piisavalt vaba mälu.

Ava Classroom 50 link ([Praktikum 9 - Logid täisotsinguga](https://classroom50.org/hkhk-monitoring/it24-monitooring/assignments)) ja klooni oma repositoorium:

```bash
git clone <sinu-repo-URL>
cd <repo-kaust>
mkdir -p konf/opensearch/fluent-bit konf/paringud
```

OpenSearch, Dashboards ja Fluent Bit vajavad kokku umbes 1,5 GB mälu. Kontrolli veergu `available`:

```bash
ssh proxmox1 "free -h"
```

??? warning "Kui `available` on alla 1,5 GB"
    Peata teenused, mida täna vaja pole. N7 InfluxDB ja Telegraf: `ssh proxmox1 "cd ~/prometheus && docker compose stop influxdb3 telegraf"`. N2 Zabbix: `ssh proxmox1 "cd ~/zabbix && docker compose stop"`. Kui ikka ei piisa, peata ka N8 Loki ja Alloy: `ssh proxmox1 "cd ~/prometheus && docker compose stop loki alloy"`. Peatatud teenuste andmed jäävad alles ja `docker compose start` käivitab need uuesti.

## Osa 2 · OpenSearch

Taust: [loengu osad 2 ja 3](lecture.md). Osa lõpuks töötab OpenSearch ja vastab `proxmox1` sees pordil 9200. OpenSearch töötab ühe sõlmena (`discovery.type=single-node`), sest praktikumis ei ole klastrit vaja. Turvamoodul on välja lülitatud, seepärast on port 9200 avatud ainult `proxmox1` sees ([Docker install](https://docs.opensearch.org/latest/install-and-configure/install-opensearch/docker/)).

Loo fail `konf/opensearch/compose.yaml`:

???+ example "Fail `konf/opensearch/compose.yaml`"
    ```yaml
    services:
      opensearch:
        image: opensearchproject/opensearch:3.10.0
        environment:
          - discovery.type=single-node
          - DISABLE_SECURITY_PLUGIN=true
          - DISABLE_INSTALL_DEMO_CONFIG=true
          - OPENSEARCH_JAVA_OPTS=-Xms512m -Xmx512m
        ports:
          - "127.0.0.1:9200:9200"
        volumes:
          - os-data:/usr/share/opensearch/data
        restart: unless-stopped

    volumes:
      os-data:
    ```

`OPENSEARCH_JAVA_OPTS` piirab Java mälu 512 MB-ga. Ilma selleta võtab OpenSearch pool masina mälust.

```bash
ssh proxmox1 "mkdir -p ~/opensearch"
scp konf/opensearch/compose.yaml proxmox1:opensearch/
ssh proxmox1 "cd ~/opensearch && docker compose up -d opensearch"
ssh proxmox1 "sleep 40; curl -s localhost:9200"
```

??? success "Oodatav tulemus"
    Viimane käsk vastab JSON-iga, kus on `"cluster_name"`, `"number" : "3.10.0"` ja `"tagline" : "The OpenSearch Project: https://opensearch.org/"`.

??? warning "Kui `curl` ei vasta või konteiner taaskäivitub"
    Vaata logi: `ssh proxmox1 "cd ~/opensearch && docker compose logs --tail 30 opensearch"`.

    - `max virtual memory areas vm.max_map_count [65530] is too low` tähendab, et Linuxi tuuma piirang on liiga väike. Tõsta see ja jäta muudatus alles ka pärast taaskäivitust:

        ```bash
        ssh proxmox1 "sudo sysctl -w vm.max_map_count=262144 && echo 'vm.max_map_count=262144' | sudo tee /etc/sysctl.d/90-opensearch.conf"
        ssh proxmox1 "cd ~/opensearch && docker compose up -d opensearch"
        ```

    - `docker compose ps` näitab `Exited (137)` tähendab, et mälu sai otsa. Tee osa 1 mälu kontroll uuesti.
    - Kui logis on ainult `starting` read ja viga pole, oota veel minut. Esimene käivitus on aeglane.

**Ennusta:** OpenSearchis pole veel ühtegi logi. Mis indeksid tal on?

```bash
ssh proxmox1 "curl -s 'localhost:9200/_cat/indices?v'"
```

??? success "Oodatav tulemus"
    Päise rida `health status index …` ja võib-olla mõni süsteemi indeks, mille nimi algab punktiga. Indeksit `logid-…` ei ole, see tekib koos esimese kirjega.

## Osa 3 · Fluent Bit

Taust: [loengu osa 4](lecture.md). Osa lõpuks ootab Fluent Bit pordil 601 syslogi kirjeid ja kirjutab need OpenSearchi. Fluent Biti seadistusfailis on kaks osa: sisend võtab kirjed vastu ja väljund saadab need edasi ([syslog sisend](https://docs.fluentbit.io/manual/pipeline/inputs/syslog), [OpenSearch väljund](https://docs.fluentbit.io/manual/pipeline/outputs/opensearch)).

Loo fail `konf/opensearch/fluent-bit/fluent-bit.yaml`:

???+ example "Fail `konf/opensearch/fluent-bit/fluent-bit.yaml`"
    ```yaml
    service:
      flush: 1
      parsers_file: /fluent-bit/etc/parsers.conf

    pipeline:
      inputs:
        # Võtab vastu syslogi kirjed proxmox2-st ja proxmox3-st
        - name: syslog
          mode: tcp
          listen: 0.0.0.0
          port: 601
          parser: syslog-rfc5424

      outputs:
        # Kirjutab kirjed OpenSearchi, iga päeva kohta oma indeks logid-AAAA.KK.PP
        - name: opensearch
          match: '*'
          host: opensearch
          port: 9200
          logstash_format: on
          logstash_prefix: logid
          suppress_type_name: on
          trace_error: on
    ```

Parser `syslog-rfc5424` jagab syslogi rea väljadeks. Iga kirje on OpenSearchis dokument:

??? note "Tabel 9.5. Syslogi rida ja dokumendi väljad"
    | Syslogi rea osa | Väli OpenSearchis | Näide |
    |---|---|---|
    | masina nimi | `host` | `proxmox2` |
    | programmi nimi | `ident` | `sshd` |
    | protsessi number | `pid` | `4512` |
    | tekst | `message` | `Invalid user oracle from 192.168.125.40 port 51234` |
    | aeg | `@timestamp` | `2026-12-17T08:31:05.500Z` |

`logstash_format: on` paneb igale kirjele välja `@timestamp` ja teeb iga päeva kohta eraldi indeksi. Vana päeva indeksi saab hiljem tervikuna kustutada. `suppress_type_name: on` on vajalik, sest OpenSearch 2 ja uuemad ei toeta enam dokumenditüüpe.

Lisa faili `konf/opensearch/compose.yaml` teenus `fluent-bit`:

???+ example "Failiosa: teenus fluent-bit"
    ```yaml
      fluent-bit:
        image: fluent/fluent-bit:5.2.2
        command: ["-c", "/fluent-bit/etc/fluent-bit.yaml"]
        ports:
          - "601:601"
        volumes:
          - ./fluent-bit/fluent-bit.yaml:/fluent-bit/etc/fluent-bit.yaml:ro
        depends_on:
          - opensearch
        restart: unless-stopped
    ```

Port 601 peab olema avatud kõigile masinatele, sest `proxmox2` ja `proxmox3` saadavad sinna logid. See on syslogi standardport TCP jaoks. AlmaLinuxi SELinux lubab rsyslogil saata ainult syslogi portidele, näiteks 601 ja 20514. Muu pordiga, näiteks 601, keelab SELinux ühenduse.

```bash
scp -r konf/opensearch/compose.yaml konf/opensearch/fluent-bit proxmox1:opensearch/
ssh proxmox1 "cd ~/opensearch && docker compose up -d fluent-bit && sleep 5 && docker compose logs --tail 15 fluent-bit"
```

??? success "Oodatav tulemus"
    Logis on rida `Fluent Bit v5.2.2`, rida `[in_syslog] TCP server binding 0.0.0.0:601` ja `[sp] stream processor started`. Ridu `[error]` ei ole.

??? warning "Kui logis on `[error]` või konteiner taaskäivitub"
    - `could not load parser` või `parser 'syslog-rfc5424' is not registered`: rida `parsers_file` on vale või puudub.
    - `error parsing` või `unknown key` koos rea numbriga: YAML-i taane on vale. Võtmed `name`, `mode`, `port` peavad olema sama taandega.
    - `no upstream connections available` või `connection refused` aadressile `opensearch:9200`: OpenSearch ei ole veel käivitunud. Tee osa 2 kontroll uuesti.

    Paranda fail, kopeeri see uuesti ja käivita `docker compose restart fluent-bit`.

## Osa 4 · Masinad saadavad logid

Taust: [loengu osa 4](lecture.md). Osa lõpuks saadavad `proxmox2` ja `proxmox3` kõik oma logid Fluent Bitile. rsyslogile lisatakse reegel failis `/etc/rsyslog.d/opensearch.conf`, mis saadab kõik kirjed (`*.*`) `proxmox1` pordile 601:

- `template="RSYSLOG_SyslogProtocol23Format"` saadab kirje kujul, kus päises on masina ja programmi nimi eraldi väljadena (RFC 5424);
- kirjed on eraldatud reavahetusega, nii nagu Fluent Biti syslogi sisend vaikimisi ootab;
- `queue.type="LinkedList"` hoiab kirjeid järjekorras, kui `proxmox1` ei vasta, ja saadab need hiljem.

Loo playbook `konf/opensearch-saatja.yml`. Asenda `PROXMOX1-IP` `proxmox1` aadressiga (`ssh proxmox1 hostname -I`, esimene aadress):

???+ example "Fail `konf/opensearch-saatja.yml`"
    ```yaml
    - name: rsyslog saadab logid Fluent Bitile
      hosts: all
      become: true
      tasks:
        - name: Saatmise reegel
          ansible.builtin.copy:
            dest: /etc/rsyslog.d/opensearch.conf
            mode: "0644"
            content: |
              *.* action(type="omfwd" target="PROXMOX1-IP" port="601" protocol="tcp"
                         template="RSYSLOG_SyslogProtocol23Format"
                         queue.type="LinkedList" action.resumeRetryCount="-1")
          notify: Taaskäivita rsyslog

      handlers:
        - name: Taaskäivita rsyslog
          ansible.builtin.service:
            name: rsyslog
            state: restarted
    ```

```bash
ansible-playbook -i proxmox2,proxmox3, konf/opensearch-saatja.yml
ssh proxmox2 "sudo rsyslogd -N1"
```

??? success "Oodatav tulemus"
    Playbook näitab mõlemal masinal `changed` ja handler taaskäivitab rsyslogi. `rsyslogd -N1` lõpeb reaga `End of config validation run`, ilma `error` reata.

??? warning "Kui `rsyslogd -N1` näitab viga"
    Rea number on veateates. Tavaliselt on reeglis puudu jutumärk või sulg. Paranda playbook ja käivita uuesti: handler taaskäivitab rsyslogi ainult siis, kui fail muutus.

Nüüd saada testkirje. Programm `logger` kirjutab kirje süsteemi logisse, sealt saadab rsyslog selle edasi. Silt `-t n09test` on programmi nimi, sellest saab OpenSearchis väli `ident`.

Testkirjes peab olema sinu GitHubi kasutajanimi väikeste tähtedega. Asenda käskudes `SINU-KASUTAJANIMI`. Autograde otsib kirjetest just selle repositooriumi omaniku nime.

**Ennusta:** kirje kirjutatakse `proxmox2` logisse. Mis väljad on sellel OpenSearchis?

```bash
ssh proxmox2 'logger -t n09test "kontroll SINU-KASUTAJANIMI $(hostname) $(date +%s)"'
ssh proxmox3 'logger -t n09test "kontroll SINU-KASUTAJANIMI $(hostname) $(date +%s)"'
ssh proxmox1 "sleep 5; curl -s 'localhost:9200/logid-*/_search?q=ident:n09test&size=20'" > logid/n9-test.txt
python3 -m json.tool logid/n9-test.txt | head -40
```

??? success "Oodatav tulemus"
    Vastuses on `"hits"` ja `"total": {"value": 2, …}` või rohkem. Iga kirje `_source` all on väljad `host` (masina nimi), `ident` (`n09test`), `message` (`kontroll <sinu kasutajanimi> …`) ja `@timestamp`. `_index` on `logid-` ja tänane kuupäev.

??? warning "Kui `hits` on tühi või indeksit `logid-*` ei ole"
    Kontrolli järjest:

    1. Kas `proxmox2` jõuab porti 601: `ssh proxmox2 "timeout 3 bash -c '</dev/tcp/PROXMOX1-IP/601' && echo lahti || echo kinni"`. Kui `kinni`, ava port `proxmox1` tulemüüris: `ssh proxmox1 "sudo firewall-cmd --permanent --add-port=601/tcp && sudo firewall-cmd --reload"`.
    2. Kas rsyslog saadab: `ssh proxmox2 "sudo journalctl -u rsyslog --since '-10min' | tail"`. `cannot connect to …: Permission denied` tähendab, et reeglis on muu port kui 601 ja SELinux keelab selle. Rida `omfwd … suspended` tähendab, et ühendus ei õnnestunud, vaata punkti 1.
    3. Kas Fluent Bit sai kirje ja kas OpenSearch võttis selle vastu: `ssh proxmox1 "cd ~/opensearch && docker compose logs --tail 20 fluent-bit"`. Rida `[error] [output:opensearch…]` koos OpenSearchi vastusega näitab, miks kirjet ei salvestatud.

    Kui oled vea parandanud, saada uus testkirje. rsyslog saadab järjekorras olnud kirjed minuti jooksul ise.

## Osa 5 · OpenSearch Dashboards

Taust: [loengu osad 3 ja 5](lecture.md). Osa lõpuks avaneb OpenSearch Dashboards ja leiad seal oma testkirje. Dashboards on OpenSearchi veebiliides, samamoodi nagu Grafana on Loki ja Prometheuse oma.

Lisa faili `konf/opensearch/compose.yaml` teenus `dashboards`:

???+ example "Failiosa: teenus dashboards"
    ```yaml
      dashboards:
        image: opensearchproject/opensearch-dashboards:3.10.0
        environment:
          - OPENSEARCH_HOSTS=["http://opensearch:9200"]
          - DISABLE_SECURITY_DASHBOARDS_PLUGIN=true
        ports:
          - "5601:5601"
        depends_on:
          - opensearch
        restart: unless-stopped
    ```

```bash
scp konf/opensearch/compose.yaml proxmox1:opensearch/
ssh proxmox1 "cd ~/opensearch && docker compose up -d dashboards"
```

Oota umbes minut ja ava brauseris `http://<proxmox1-IP>:5601`. Kasutajanime ega parooli ei küsita, sest turvamoodul on välja lülitatud.

??? warning "Kui leht ei avane või näitab `OpenSearch Dashboards server is not ready yet`"
    Oota veel minut. Kui viga jääb, vaata logi: `ssh proxmox1 "cd ~/opensearch && docker compose logs --tail 30 dashboards"`. `Unable to connect to OpenSearch` tähendab, et `OPENSEARCH_HOSTS` on vale või OpenSearch ei tööta. Kui leht ei avane üldse, ava port: `ssh proxmox1 "sudo firewall-cmd --permanent --add-port=5601/tcp && sudo firewall-cmd --reload"`.

Dashboards peab teadma, millistest indeksitest otsida. Selleks tehakse **indeksimuster** ([Index patterns](https://docs.opensearch.org/latest/dashboards/management/index-patterns/)):

1. ava menüü **Dashboards Management → Index patterns → Create index pattern**;
2. kirjuta mustriks `logid-*` ja vajuta **Next step**;
3. vali ajaväljaks `@timestamp` ja vajuta **Create index pattern**.

??? success "Oodatav tulemus"
    Mustri `logid-*` lehel on väljade loend, kus on `host`, `host.keyword`, `ident`, `ident.keyword`, `message` ja `@timestamp`. Veerg **Aggregatable** on märgitud väljadel `host.keyword` ja `ident.keyword`, aga mitte väljadel `host` ja `ident`.

??? tip "Rohkem andmeid harjutamiseks"
    Dashboardsis on näidisandmed. Avalehel vali **Add sample data → Sample web logs → Add data**. Tekib indeks `opensearch_dashboards_sample_data_logs` veebiserveri logidega ja valmis töölaud **[Logs] Web Traffic**. **Discover**is saad proovida päringuid, näiteks `response:404` või `machine.os:win*`. Näidisandmed võtavad mälu, seega kustuta need pärast proovimist samast kohast (**Remove**).

Ava menüü **Discover**, vali indeksimuster `logid-*` ja ajavahemik **Last 1 hour**. Otsingureal on DQL ([Dashboards Query Language](https://docs.opensearch.org/latest/dashboards/dql/)). Otsi järjest:

1. `ident:n09test`, välja `ident` väärtus;
2. oma kasutajanimi ilma välja nimeta.

??? success "Oodatav tulemus"
    Mõlemad otsingud leiavad samad kaks kirjet, üks kummastki masinast. Teine otsing leidis kirjed sõna järgi, mis on teksti sees. Lokis pidi päring alati algama sildivalikuga.

Nüüd vaata, milliseid programme masinates üldse on. Ava vasakul väljade loendis väli `ident` ja vaata selle väärtusi.

??? example "Näidislahendus"
    Väli `ident` näitab näiteks `sshd`, `systemd`, `sudo`, `CROND`, `n09test` ja iga väärtuse osakaalu. Otsing `host:<proxmox2 nimi> and ident:sshd` jätab alles ainult `proxmox2` SSH kirjed.

**Ennusta:** otsing `kontroll` ja otsing `message:kontroll` annavad sama tulemuse. Miks leiab otsing ilma välja nimeta ka sõna, mis on ainult väljal `message`?

??? success "Oodatav tulemus"
    Mõlemad leiavad samad kirjed. OpenSearch tegi registri iga välja igast sõnast, ka väljast `message`. Ilma välja nimeta otsing vaatab registrist kõiki välju.

## Osa 6 · Ebaõnnestunud sisselogimised

Taust: [loengu osad 5 ja 6](lecture.md). Osa lõpuks on sul otsing, API vastused ja tulpdiagramm, mis näitavad ebaõnnestunud SSH-sisselogimisi. N8-s tegid sama Lokiga, nüüd näed, kuidas sama küsimus käib täistekstiotsinguga.

Tekita `proxmox3`-st kümme sisselogimiskatset `proxmox2`-sse kasutajatega, keda ei ole olemas. `BatchMode=yes` tähendab, et parooli ei küsita ja katse lõpeb kohe:

```bash
ssh proxmox3 'for u in admin test oracle guest ubuntu admin test SINU-KASUTAJANIMI SINU-KASUTAJANIMI SINU-KASUTAJANIMI; do ssh -o BatchMode=yes -o StrictHostKeyChecking=no -o ConnectTimeout=3 $u@PROXMOX2-IP true 2>/dev/null; done; echo valmis'
```

Asenda `PROXMOX2-IP` `proxmox2` aadressiga ja `SINU-KASUTAJANIMI` oma GitHubi kasutajanimega väikeste tähtedega, kolmes kohas.

Otsi Discoveris sõna `oracle` ilma välja nimeta. Siis kirjuta otsing, mis näitab ainult `sshd` kirjeid, kus on fraas `Invalid user`.

??? example "Näidislahendus"
    ```text
    ident:sshd and message:"Invalid user"
    ```

    Otsing `oracle` leiab kirje `Invalid user oracle from 192.168.125.x port …`, kuigi sa ei öelnud, mis masinast või programmist otsida. Lokis oleks sama otsing olnud `{job="syslog"} |= "oracle"` ja see oleks lugenud läbi kõigi programmide teksti.

API-s kirjutatakse päring JSON-ina, seda nimetatakse **Query DSL**-iks. `match_phrase` otsib sõnu just selles järjekorras ([match_phrase](https://docs.opensearch.org/latest/query-dsl/full-text/match-phrase/)). Loo fail `konf/paringud/sshd.json`:

???+ example "Fail `konf/paringud/sshd.json`"
    ```json
    {
      "size": 50,
      "sort": [{ "@timestamp": "desc" }],
      "query": {
        "match_phrase": { "message": "Invalid user" }
      }
    }
    ```

```bash
ssh proxmox1 "curl -s -H 'Content-Type: application/json' 'localhost:9200/logid-*/_search' -d @-" < konf/paringud/sshd.json > logid/n9-sshd.txt
grep -o "Invalid user [a-zA-Z0-9-]*" logid/n9-sshd.txt | sort | uniq -c
```

??? success "Oodatav tulemus"
    Iga kasutajanimi koos arvuga, kokku vähemalt 10 katset. `admin` ja `test` on kaks korda, sinu kasutajanimi kolm korda.

**Ennusta:** failis on kirjeid rohkem kui 10. Ava `logid/n9-sshd.txt` ja leia, mis kirjed seal veel on.

??? success "Oodatav tulemus"
    Iga katse kohta on kaks kirjet: `Invalid user …` ja `Connection closed by invalid user …`. Analüsaator teeb registris kõik tähed väikeseks, seega leiab fraas `Invalid user` ka teksti `invalid user`. Lokis on reafilter `|= "Invalid user"` tõstutundlik ja leiab ainult esimesed.

Nüüd loe katsed masinate kaupa kokku. Seda nimetatakse **agregatsiooniks** ([terms](https://docs.opensearch.org/latest/aggregations/bucket/terms/)). `"size": 0` tähendab, et kirjeid endid ei näidata, ainult kokkuvõtet. Loo fail `konf/paringud/masinad.json`:

???+ example "Fail `konf/paringud/masinad.json`"
    ```json
    {
      "size": 0,
      "query": {
        "match_phrase": { "message": "Invalid user" }
      },
      "aggs": {
        "masinad": {
          "terms": { "field": "host.keyword" }
        }
      }
    }
    ```

**Ennusta:** mis juhtub, kui kirjutad `"field": "host"` ilma `.keyword`-ita?

```bash
ssh proxmox1 "curl -s -H 'Content-Type: application/json' 'localhost:9200/logid-*/_search' -d @-" < konf/paringud/masinad.json > logid/n9-agg.txt
python3 -m json.tool logid/n9-agg.txt | tail -15
```

??? success "Oodatav tulemus"
    Vastuse lõpus on `"aggregations"` ja `"masinad"` all `"buckets"`, näiteks `{"key": "proxmox2", "doc_count": 20}`: kümme katset, igaühe kohta kaks kirjet. Väljaga `host` tuleb viga `Text fields are not optimised for operations that require per-document field data`. Väli `host` on tüüpi `text` ja jagatud sõnadeks, `host.keyword` on hoitud tervikuna ja seda saab loendada ([keyword](https://docs.opensearch.org/latest/field-types/supported-field-types/keyword/)).

Sama kokkuvõte diagrammina: ava **Visualize → Create visualization → Vertical bar**, vali `logid-*`. Kirjuta otsingureale `message:"Invalid user"`. **Buckets** all vali **Add → X-axis**, agregatsioon **Terms**, väli `host.keyword`, ja vajuta **Update**. Salvesta nimega `Ebaõnnestunud sisselogimised` ([Visualize](https://docs.opensearch.org/latest/dashboards/visualize/viz-index/)).

??? success "Oodatav tulemus"
    Tulpdiagrammil on tulp `proxmox2` kohta kõrgusega 20, sama arv mis agregatsioonis. Kui tegid katseid ka teise masina vastu, on teine tulp.

Täistekstiotsingu register vajab ruumi. Vaata, kui palju dokumente ja ruumi on indeksis ([cat indices](https://docs.opensearch.org/latest/api-reference/cat/cat-indices/)):

```bash
ssh proxmox1 "curl -s 'localhost:9200/_cat/indices/logid-*?v&h=index,docs.count,store.size'" > logid/n9-indeksid.txt
cat logid/n9-indeksid.txt
```

??? success "Oodatav tulemus"
    Päise rida `index docs.count store.size` ja iga päeva kohta rida, näiteks `logid-2026.12.17 1532 1.1mb`.

Kui tegid N8, võrdle seda Loki andmeköitega. Mõlemas on samad logid samast ajast:

```bash
ssh proxmox1 "sudo du -sh /var/lib/docker/volumes/opensearch_os-data /var/lib/docker/volumes/prometheus_loki-data"
```

??? success "Oodatav tulemus"
    OpenSearchi köide on mitu korda suurem. Osa sellest on OpenSearchi enda süsteemi indeksid, osa sõnade register.

## Osa 7 · Kokkuvõte

Vasta README jaotises **Osa 7**:

1. Mille poolest erineb OpenSearchi register Loki registrist?
2. Miks saab OpenSearchis otsida sõna, näiteks `oracle`, ilma et teaksid masinat või programmi?
3. Mis vahe on väljadel `host` ja `host.keyword`?
4. Mitu ebaõnnestunud katset näitab fail `logid/n9-agg.txt` kummagi masina kohta?

??? note "Kontrollnimekiri"
    - [ ] OpenSearch vastab pordil 9200, Fluent Biti logis ei ole ridu `[error]`.
    - [ ] `proxmox2` ja `proxmox3` failis `/etc/rsyslog.d/opensearch.conf` on saatmise reegel.
    - [ ] Failis `logid/n9-test.txt` on testkirjed mõlemast masinast.
    - [ ] Failis `logid/n9-sshd.txt` on ebaõnnestunud sisselogimised, nende hulgas kolm sinu kasutajanimega.
    - [ ] Failides `logid/n9-agg.txt` ja `logid/n9-indeksid.txt` on OpenSearchi API vastused.
    - [ ] Dashboardsis on indeksimuster `logid-*` ja tulpdiagramm `Ebaõnnestunud sisselogimised`.

## Töö esitamine

Repositooriumis on Compose'i projekt, Fluent Biti seadistus, playbook, päringud, API vastused ja README vastused.

```bash
git add README.md konf logid
git commit -m "Praktikum 9: logid täisotsinguga"
git push
```

Tulemuse näed Classroom 50-s.

## Lisaülesanded

??? example "1 · Alarm logist"
    OpenSearchis on alarmide moodul **Alerting** ([Alerting](https://docs.opensearch.org/latest/observing-your-data/alerting/index/)). Ava **Alerting → Monitors → Create monitor**, vali **Per query monitor**, indeks `logid-*` ja päring `message:"Invalid user"` viimase 5 minuti kohta. Tee trigger tingimusega, et kirjeid on rohkem kui 5. Tekita katsed uuesti ja vaata, kas monitor läheb olekusse **Active**.

??? example "2 · Sama otsing Lokis ja OpenSearchis"
    Kui tegid N8, otsi sama sõna mõlemas. Grafana Explore'is `{job="syslog"} |= "oracle"` ja Discoveris `oracle`, ajavahemik **Last 24 hours**. Vaata, mitu kirjet kumbki leidis ja kui kaua päring kestis. Grafana näitab aega päringu inspektoris (**Query inspector**), Dashboards päringu teabes (**Inspect**).

??? example "3 · proxmox1 enda logid"
    Fluent Bit oskab lugeda systemd journalit ([systemd sisend](https://docs.fluentbit.io/manual/pipeline/inputs/systemd)). Lisa failis `fluent-bit.yaml` sisend `systemd` ja teenusele `fluent-bit` ühendused `/var/log/journal:/var/log/journal:ro` ning `/etc/machine-id:/etc/machine-id:ro`. Kontrolli, et Discoveris tekivad `proxmox1` kirjed. Journali väljade nimed on teised, näiteks `_HOSTNAME` ja `SYSLOG_IDENTIFIER`.

??? example "4 · Elasticsearch"
    OpenSearch on Elasticsearchi haru ja API on sama kujuga. Saada samad logid Elasticsearchi ja võrdle. Mälu mõlema jaoks korraga ei jätku, seega peata enne OpenSearch ja Dashboards: `docker compose stop opensearch dashboards`.

    Lisa faili `compose.yaml` teenused `elasticsearch` (image `docker.elastic.co/elasticsearch/elasticsearch:9.5.7`, keskkonnamuutujad `discovery.type=single-node`, `xpack.security.enabled=false`, `ES_JAVA_OPTS=-Xms512m -Xmx512m`, port `127.0.0.1:9201:9200`) ja `kibana` (image `docker.elastic.co/kibana/kibana:9.5.7`, `ELASTICSEARCH_HOSTS=http://elasticsearch:9200`, port `5602:5601`) ([Elasticsearch Docker](https://www.elastic.co/docs/deploy-manage/deploy/self-managed/install-elasticsearch-docker-basic)). Fluent Biti failis muuda väljundi `name: opensearch` → `name: es` ja `host: opensearch` → `host: elasticsearch` ([Elasticsearch väljund](https://docs.fluentbit.io/manual/data-pipeline/outputs/elasticsearch)). `proxmox2` ja `proxmox3` seadistust muuta ei ole vaja.

    Saada uus testkirje ja otsi seda sama päringuga pordilt 9201. Võrdle `docker stats --no-stream` väljundit OpenSearchi omaga. Pärast proovi peata Elasticsearch ja Kibana ning käivita OpenSearch uuesti.

??? example "5 · Python klient"
    Andmebaasiga saab suhelda ka programmist. Paigalda `proxmox1`-s teek `opensearch-py` (`python3 -m pip install --user opensearch-py`) ja kirjuta skript, mis otsib indeksist `logid-*` sõna `oracle` ja trükib iga leitud kirje välja `host` ja `message`. Näited on OpenSearchi õpetuses [Power up your Python apps with OpenSearch](https://opensearch.org/blog/power-up-your-python-apps-with-opensearch-a-complete-tutorial/).

??? example "6 · Turvamooduliga OpenSearch"
    Praktikumis oli turvamoodul välja lülitatud, töökohas see nii ei ole. Tee teine Compose'i projekt, kus OpenSearch käivitub turvamooduliga: muutuja `OPENSEARCH_INITIAL_ADMIN_PASSWORD` on tugev parool failist `.env` ja päring käib HTTPS-iga, `curl -k -u admin:<parool> https://localhost:9200` ([Docker](https://docs.opensearch.org/latest/install-and-configure/install-opensearch/docker/)). Mõtle läbi, mida peab Fluent Biti väljundis muutma (`tls`, `http_user`, `http_passwd`). Parool ei lähe Giti.

??? example "7 · OpenSearch Kubernetesesse Helmiga"
    Kubernetesesse paigaldatakse programme Helmi pakettidega (chart). OpenSearchi paketid on repositooriumis [opensearch-project/helm-charts](https://github.com/opensearch-project/helm-charts). Paigalda `proxmox2`-sse ühe masinaga Kubernetes [k3s](https://docs.k3s.io/quick-start) ja [Helm](https://helm.sh/docs/intro/install/), lisa Helmi hoidla `https://opensearch-project.github.io/helm-charts/` ja paigalda pakett `opensearch/opensearch`.

    Pakett käivitab vaikimisi kolm sõlme, igaüks 512 MB Java mäluga, ja turvamooduliga, mis vajab administraatori parooli. Loe paketi failist [values.yaml](https://github.com/opensearch-project/helm-charts/blob/main/charts/opensearch/values.yaml), milline väärtus teeb sellest ühe sõlme (`singleNode`) ja kuidas anda keskkonnamuutujaid (`extraEnvs`), ning kirjuta need oma faili `konf/opensearch-values.yaml`. Kontrolli tulemust käsuga `kubectl get pods` ja küsi klastri olekut aadressilt `_cluster/health` (`kubectl port-forward`).

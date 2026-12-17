---
tags:
  - Monitooring
  - OpenSearch
  - Fluent Bit
  - Elasticsearch
  - Ansible
  - Praktikum
---

# Praktikum: logid täisotsinguga

Esimesel päeval paned `proxmox1`-s tööle OpenSearchi, OpenSearch Dashboardsi ja logide vastuvõtja Fluent Biti. `proxmox2` ja `proxmox3` saadavad oma logid Fluent Bitile ja see kirjutab need OpenSearchi.

OpenSearch teeb registri igast sõnast. Otsingut ei pea alustama masinast ega programmist, piisab sõnast. Lõpus teed ebaõnnestunud sisselogimistest tulpdiagrammi masinate kaupa.

**Edenemine:** laboritahvel <http://192.168.125.187:8092/> (VPN-iga).

## Algseis ja tulemus

Praktikum eeldab, et `proxmox1`-s on Docker ja Docker Compose ning `proxmox2` ja `proxmox3` on Ansible'iga kättesaadavad. N8 Lokit ei ole vaja. Kui tegid N8, jääb selle rsyslogi reegel alles ja uus reegel lisatakse selle kõrvale.

Sinu ülesanne:

- loo `proxmox1`-s Compose'i projekt `~/opensearch` teenustega `opensearch`, `fluent-bit` ja `dashboards`;
- seadista `proxmox2` ja `proxmox3` saatma logid Fluent Bitile;
- leia OpenSearch Dashboardsis oma testkirje ja ebaõnnestunud sisselogimised;
- salvesta OpenSearchi API vastused kausta `logid/`;
- tee indeksimall, mis muudab väljade tüüpe ja koopiate arvu;
- kirjuta mitme tingimusega päring Query DSL-is;
- tee töölaud kahe paneeliga ja alarm, mis annab teada sisselogimiskatsetest;
- vasta README küsimustele.

Faile kontrollib GitHubis automaatkontroll, edenemist näed laboritahvlil.

??? abstract "Õpiväljundid"
    Pärast loengut ja praktikumi oskad:

    1. selgitada, mille poolest erineb täistekstiotsingu register Loki sildiregistrist;
    2. kirjeldada logi teekonda masinast OpenSearch Dashboardsi: rsyslog, Fluent Bit, OpenSearch;
    3. otsida logidest sõna ja välja järgi DQL-iga;
    4. küsida OpenSearchi API-st kirjeid ja agregatsiooni;
    5. teha logidest diagrammi, mis loeb kirjed masinate kaupa kokku;
    6. määrata indeksimalliga väljade tüübid ja selgitada dünaamilise mappingu tulemust;
    7. koostada Query DSL-is päringu, kus on tekstiotsing, filter ja ajavahemik;
    8. teha logide põhjal töölaua ja alarmi.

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
    | mapping | mapping | indeksi väljade nimekiri koos tüüpidega |
    | indeksimall | index template | mapping ja seaded, mida OpenSearch kasutab iga uue sobiva nimega indeksi loomisel |
    | koopia | replica | indeksi osa teine eksemplar teises sõlmes |
    | monitor | monitor | Alertingu päring, mis käivitub ajakava järgi ja käivitab tingimuse täitumisel trigeri |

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

## Osa 7 · Indeksimall ja mapping

Taust: [loengu osa 5](lecture.md). Fluent Bit ei öelnud OpenSearchile, mis tüüpi väljad on. OpenSearch otsustas ise esimese dokumendi järgi, seda nimetatakse **dünaamiliseks mappinguks** ([Mappings](https://docs.opensearch.org/latest/field-types/mappings/)). Osa lõpuks on sul indeksimall, mis määrab väljade tüübid ise, ja sa näed selle mõju uues indeksis.

Vaata kõigepealt, mis tüübid OpenSearch tänasele indeksile valis:

```bash
ssh proxmox1 "curl -s 'localhost:9200/logid-*/_mapping?pretty'" | head -60
```

??? success "Oodatav tulemus"
    Iga välja juures on `"type"`. `host`, `ident`, `message`, `pid` ja `msgid` on kõik `"type": "text"` ja neil on alamväli `"keyword"` koos `"ignore_above": 256`. `@timestamp` on `"date"`.

**Ennusta:** `pid` on protsessi number, näiteks `1234`. Kas päring „kõik kirjed, kus `pid` on suurem kui 1000“ töötab, kui `pid` on tüüpi `text`?

??? success "Oodatav tulemus"
    Ei tööta nii, nagu ootad. `text` ja `keyword` võrdlevad väärtusi tähthaaval, seega `"999"` on suurem kui `"1000"`, sest märk `9` on suurem kui `1`. Arvude võrdlemiseks peab väli olema arvutüüpi, näiteks `integer`.

Dünaamilisel mappingul on veel kaks tagajärge. Väljal `message` on alamväli `message.keyword`, mida keegi ei kasuta, aga OpenSearch hoiab selle registrit ikkagi. Ühe sõlmega klastris on iga indeksi tervis kollane, sest vaikimisi tehakse igast osast üks koopia ja koopiat ei saa panna samasse sõlme kui originaali.

**Indeksimall** ütleb, millise mappingu ja seadetega luuakse iga uus indeks, mille nimi sobib mustriga ([Index templates](https://docs.opensearch.org/latest/im-plugin/index-templates/)). Loo fail `konf/opensearch/mall.json`:

???+ example "Fail `konf/opensearch/mall.json`"
    ```json
    {
      "index_patterns": ["logid-*"],
      "template": {
        "settings": {
          "number_of_shards": 1,
          "number_of_replicas": 0
        },
        "mappings": {
          "properties": {
            "@timestamp": { "type": "date" },
            "host":    { "type": "text", "fields": { "keyword": { "type": "keyword" } } },
            "ident":   { "type": "text", "fields": { "keyword": { "type": "keyword" } } },
            "pid":     { "type": "integer" },
            "message": { "type": "text" }
          }
        }
      }
    }
    ```

Mallis on `host` ja `ident` samamoodi kui seni: tekstiväli koos alamväljaga `keyword`. Nii töötavad päringud `host.keyword` ka uutes indeksites. Väljal `message` ei ole enam alamvälja `keyword`, `pid` on arv ja koopiaid ei tehta. Saada mall OpenSearchile:

```bash
ssh proxmox1 "curl -s -X PUT -H 'Content-Type: application/json' 'localhost:9200/_index_template/logid' -d @-" < konf/opensearch/mall.json
```

??? success "Oodatav tulemus"
    `{"acknowledged":true}`

??? warning "Kui vastus on `mapper_parsing_exception` või `x_content_parse_exception`"
    JSON-is on viga, enamasti puuduv koma või sulg. Kontrolli faili: `python3 -m json.tool konf/opensearch/mall.json`. Käsk näitab rida, kus viga on.

Mall ei muuda indekseid, mis on juba olemas. See kehtib alates järgmisest indeksist, mille nimi algab `logid-`. Fluent Bit teeb uue indeksi alles homme, seepärast proovi malli kohe proovindeksiga. Saada üks dokument indeksisse `logid-proov`:

```bash
ssh proxmox1 "curl -s -X POST -H 'Content-Type: application/json' 'localhost:9200/logid-proov/_doc' -d '{\"@timestamp\":\"2026-12-17T10:00:00Z\",\"host\":\"proov\",\"ident\":\"sshd\",\"pid\":\"1234\",\"message\":\"Invalid user proov\"}'"
ssh proxmox1 "curl -s 'localhost:9200/logid-proov/_mapping?pretty'"
ssh proxmox1 "curl -s 'localhost:9200/_cat/indices/logid-*?v&h=index,health,pri,rep,docs.count'"
```

??? success "Oodatav tulemus"
    Proovindeksi mapping on täpselt mallist: `pid` on `integer`, `message` on `text` ilma alamväljata. Kuigi dokumendis oli `"pid":"1234"` jutumärkides, salvestas OpenSearch selle arvuna. Indeksite loendis on `logid-proov` tervisega `green` ja `rep 0`, tänane indeks on `yellow` ja `rep 1`.

**Ennusta:** mis juhtub, kui saadad proovindeksisse dokumendi, kus `"pid":"abc"`?

??? success "Oodatav tulemus"
    OpenSearch keeldub dokumendist ja vastab veaga `mapper_parsing_exception`: `failed to parse field [pid] of type [integer]`. Dünaamilise mappinguga oleks dokument salvestatud. Seepärast tasub mall teha enne, kui logid tulevad, ja kontrollida, et logisaatja saadab õiget tüüpi väärtusi.

Kustuta proovindeks, et see ei segaks Dashboardsis otsinguid:

```bash
ssh proxmox1 "curl -s -X DELETE 'localhost:9200/logid-proov'"
```

??? info "Mallid tootmises"
    Tootmises tehakse mall igale logiliigile eraldi ja seal on ka indeksite elutsükli seaded: mitu päeva logi hoitakse ja millal vanad indeksid kustutatakse. OpenSearchis teeb seda moodul [Index State Management](https://docs.opensearch.org/latest/im-plugin/ism/index/). Elasticsearchis on sama asi ILM.

## Osa 8 · Mitme tingimusega päring

Taust: [loengu osa 6](lecture.md). Seni oli päringus üks tingimus. Tegelikus töös on tingimusi mitu: kindel tekst, kindel masin ja kindel ajavahemik. Osa lõpuks on sul päring, mis leiab viimase tunni sisselogimiskatsed ainult `proxmox2`-st.

Query DSL-is ühendab tingimused päring `bool` ([Boolean query](https://docs.opensearch.org/latest/query-dsl/compound/bool/)). Sellel on neli osa:

- `must`: tingimus peab olema täidetud ja mõjutab skoori, see sobib tekstiotsingule;
- `filter`: tingimus peab olema täidetud, aga skoori ei arvutata, see sobib täpsetele väärtustele ja ajale;
- `should`: vähemalt üks tingimustest peaks olema täidetud ja tõstab skoori;
- `must_not`: tingimus ei tohi olla täidetud.

Skoor (`_score`) näitab, kui hästi dokument otsingule vastab. Masina nimi ja aeg kas sobivad või ei sobi, seepärast lähevad need osasse `filter`. OpenSearch jätab filtri tulemused meelde ja järgmine sama päring on kiirem. Loo fail `konf/paringud/bool.json`:

???+ example "Fail `konf/paringud/bool.json`"
    ```json
    {
      "size": 20,
      "sort": [{ "@timestamp": "desc" }],
      "_source": ["@timestamp", "host", "message"],
      "query": {
        "bool": {
          "must": [
            { "match_phrase": { "message": "Invalid user" } }
          ],
          "filter": [
            { "term": { "host.keyword": "proxmox2" } },
            { "range": { "@timestamp": { "gte": "now-1h" } } }
          ],
          "must_not": [
            { "match": { "message": "closed" } }
          ]
        }
      }
    }
    ```

Asenda `proxmox2` selle masina nimega, mis on väljal `host`. `_source` ütleb, millised väljad vastusesse tulevad. `term` võrdleb täpset väärtust, seepärast on väli `host.keyword` ([term](https://docs.opensearch.org/latest/query-dsl/term/term/)). `range` ja `now-1h` tähendavad viimast tundi ([range](https://docs.opensearch.org/latest/query-dsl/term/range/)).

**Ennusta:** osa 6 fraasiotsing leidis iga katse kohta kaks kirjet. Mitu kirjet leiab see päring kümne katse kohta?

```bash
ssh proxmox1 "curl -s -H 'Content-Type: application/json' 'localhost:9200/logid-*/_search' -d @-" < konf/paringud/bool.json | python3 -m json.tool | grep -E '"value"|"message"'
```

??? success "Oodatav tulemus"
    `"value": 10` ja kümme rida `Invalid user …`. `must_not` jättis välja read `Connection closed by invalid user …`, seega iga katse kohta jäi üks kirje. Kui `value` on 0, kontrolli masina nime (`host.keyword` on tõstutundlik) ja seda, kas katsed tegid viimase tunni jooksul. Vajadusel korda osa 6 katsete käsku.

??? warning "Kui `value` on 0, aga kirjed on olemas"
    Proovi päringut ilma filtrita, jättes `filter` plokist ainult `range`. Kui siis tuleb tulemusi, on masina nimi vale. Nime leiad agregatsioonist failis `logid/n9-agg.txt`, väli `"key"`.

Sama päring DQL-is Discoveris, ajavahemik **Last 1 hour**:

```text
message:"Invalid user" and host.keyword:proxmox2 and not message:closed
```

??? success "Oodatav tulemus"
    Discover näitab samu kümmet kirjet. DQL tõlgib päringu Query DSL-iks. Vaata seda **Inspect → Request** alt: seal on sama `bool` päring osadega `must`, `filter` ja `must_not`.

## Osa 9 · Töölaud

Taust: [N6 loengu osa 2](../week06/lecture.md). Discover sobib otsimiseks, kuid valvaja vaatab töölauda. Osa lõpuks on sul töölaud `Logid` kahe paneeliga: katsed masinate kaupa ja katsed ajas.

Enne oma töölauda vaata, kuidas valmis töölaud välja näeb. Dashboardsis on näidisandmed ([Sample data](https://docs.opensearch.org/latest/dashboards/quickstart/)). Avalehel vali **Add sample data → Sample web logs → Add data** ja ava **View data**. Tekib indeks `opensearch_dashboards_sample_data_logs` ja töölaud **[Logs] Web Traffic**.

??? success "Oodatav tulemus"
    Töölaual on kaart, ajagraafik, tabel ja diagrammid veebiserveri päringutest. Kui klõpsad diagrammil mõnel väärtusel, näiteks vastuse koodil `404`, lisandub filter ja kõik paneelid näitavad ainult neid kirjeid.

Ava sama töölaua **Edit** ja vaata ühe paneeli seadeid (**⋯ → Edit visualization**). Pane tähele, milline agregatsioon on telgedel. Siis eemalda näidisandmed, sest need võtavad mälu: avalehel **Add sample data → Sample web logs → Remove**.

Osas 6 tegid tulpdiagrammi `Ebaõnnestunud sisselogimised`. Teine paneel näitab, millal katsed toimusid. Ava **Visualize → Create visualization → Line** ja vali `logid-*` ([Visualize](https://docs.opensearch.org/latest/dashboards/visualize/viz-index/)):

1. kirjuta otsingureale `message:"Invalid user" and not message:closed`;
2. **Buckets → Add → X-axis**, agregatsioon **Date Histogram**, väli `@timestamp`;
3. **Buckets → Add → Split series**, agregatsioon **Terms**, väli `host.keyword`;
4. vali ajavahemik **Last 1 hour**, vajuta **Update** ja salvesta nimega `Katsed ajas`.

??? success "Oodatav tulemus"
    Graafikul on iga masina kohta oma joon. Joonel on tipp minutil, kui tegid katsed, mujal on joon nulli lähedal.

Nüüd pane paneelid kokku. Ava **Dashboards → Create new dashboard**, vajuta **Add** ja vali `Ebaõnnestunud sisselogimised` ning `Katsed ajas` ([Dashboards](https://docs.opensearch.org/latest/dashboards/dashboard/index/)). Salvesta töölaud nimega `Logid`.

**Ennusta:** kui tekitad osa 6 käsuga uued katsed ja klõpsad töölaual tulpdiagrammil tulbale `proxmox2`, mis juhtub joongraafikuga?

??? success "Oodatav tulemus"
    Klõps lisab töölauale filtri `host.keyword: proxmox2`. Mõlemad paneelid näitavad nüüd ainult `proxmox2` kirjeid ja joongraafikul jääb alles üks joon. Filtri eemaldad, kui vajutad filtri juures **×**.

## Osa 10 · Alarm

Taust: [N6 loengu osad 4 ja 7](../week06/lecture.md). Töölauda keegi ööpäev läbi ei vaata. Osa lõpuks on sul alarm, mis läheb olekusse **Active**, kui viie minuti jooksul on rohkem kui viis ebaõnnestunud sisselogimist. Sama tegid N6-s Prometheuse mõõdikuga, nüüd on aluseks logid.

OpenSearchi alarmide moodul on **Alerting** ([Alerting](https://docs.opensearch.org/latest/observing-your-data/alerting/index/)). Selles on kaks osa:

- **monitor** käivitab päringu ajakava järgi, näiteks iga minuti tagant;
- **trigger** kontrollib päringu tulemust ja tingimuse täitumisel tekitab alarmi.

Ava **Alerting → Monitors → Create monitor** ja täida ([Per query monitors](https://docs.opensearch.org/latest/observing-your-data/alerting/per-query-bucket-monitors/)):

1. **Name** `Sisselogimiskatsed`, **Monitor type** **Per query monitor**;
2. **Monitor defining method** **Extraction query editor**;
3. **Index** `logid-*`;
4. **Schedule** **By interval**, iga 1 minut;
5. päringuks kirjuta allolev JSON.

???+ example "Monitori päring"
    ```json
    {
      "size": 0,
      "query": {
        "bool": {
          "must": [
            { "match_phrase": { "message": "Invalid user" } }
          ],
          "must_not": [
            { "match": { "message": "closed" } }
          ],
          "filter": [
            { "range": { "@timestamp": { "gte": "{{period_end}}||-5m", "lte": "{{period_end}}", "format": "epoch_millis" } } }
          ]
        }
      }
    }
    ```

`{{period_end}}` on monitori käivitamise aeg ja `||-5m` lahutab sellest viis minutit. Päring on sama kujuga nagu osas 8. Vajuta **Run** ja vaata paremal vastust.

??? success "Oodatav tulemus"
    Vastuses on `"hits": {"total": {"value": …}}`. Kui katsetest on möödas üle viie minuti, on väärtus 0.

Lisa trigger: **Add trigger**, **Trigger name** `Üle viie katse`, **Severity level** 1 ja **Trigger condition**:

```text
ctx.results[0].hits.total.value > 5
```

Teadet ei ole vaja saata, seega jäta **Actions** tühjaks ja vajuta **Create**.

**Ennusta:** osa 6 käsk teeb kümme katset. Mitu minutit pärast katseid on monitor olekus **Active** ja millal see läheb tagasi?

Tekita katsed uuesti osa 6 käsuga ja oota minut. Vaata monitori lehte ja küsi alarme ka API-st ([Alerting API](https://docs.opensearch.org/latest/observing-your-data/alerting/api/)):

```bash
ssh proxmox1 "curl -s 'localhost:9200/_plugins/_alerting/monitors/alerts?pretty'" | grep -E '"state"|"trigger_name"'
```

??? success "Oodatav tulemus"
    Monitori lehel on alarm olekus **Active** ja API vastuses `"state" : "ACTIVE"` ning `"trigger_name" : "Üle viie katse"`. Umbes viis minutit pärast katseid langevad need päringu ajaaknast välja, monitor ei leia enam üle viie kirje ja alarm läheb olekusse **Completed**.

??? warning "Kui monitor jääb olekusse **No alerts**"
    Vajuta monitori lehel **Edit** ja seejärel **Run**. Kui vastuses on `"value": 0`, siis kas katsed on vanemad kui viis minutit või ei ole kirjed veel OpenSearchis, kontrolli Discoveris. Kui `value` on üle viie, kontrolli trigeri tingimust: `ctx.results[0].hits.total.value`, nimed on tõstutundlikud.

??? question "Kontrolli ennast"
    Monitor käivitub iga minuti tagant ja vaatab viis minutit tagasi. Kas mõni katse jääb kahe käivituse vahele vaatamata?

    ??? success "Vastus"
        Ei jää. Ajaaken, viis minutit, on pikem kui intervall, üks minut, seega iga kirje on viies järjestikuses käivituses. Kui aken oleks lühem kui intervall, jääksid mõned kirjed vaatamata.

## Osa 11 · Kokkuvõte

Vasta README jaotises **Kokkuvõte**:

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
    - [ ] Failis `konf/opensearch/mall.json` on indeksimall ja `_index_template/logid` vastab.
    - [ ] Failis `konf/paringud/bool.json` on päring osadega `must`, `filter` ja `must_not`.
    - [ ] Dashboardsis on töölaud `Logid` paneelidega `Ebaõnnestunud sisselogimised` ja `Katsed ajas`.
    - [ ] Monitor `Sisselogimiskatsed` läks pärast katseid olekusse **Active**.

## Teine päev: Elasticsearchi klaster { #teine-paev }

Eile töötas OpenSearch ühe sõlmena ja indeksi tervis oli yellow, sest koopial ei olnud teist sõlme. Täna paigaldad Ansible'iga Elasticsearchi kolme masinasse ja need moodustavad ühe klastri. `proxmox1`-s võtab Logstash vastu samad syslogi kirjed, mida eile võttis Fluent Bit. `proxmox2`-s näitab Kibana neid.

Teises pooles jaotad indeksi kolmeks tükiks, vaatad, kuidas tükid ja koopiad masinate vahel paiknevad, ning peatad kõigepealt ühe ja siis kaks sõlme.

**Edenemine:** laboritahvel <http://192.168.125.187:8092/> (VPN-iga).

### Algseis ja tulemus

Praktikum jätkab eilset. Sinu repositoorium on kloonitud. `proxmox2` ja `proxmox3` saadavad rsyslogiga logid `proxmox1` pordile 601. Kui osa 4 on tegemata, tee see enne osa 16.

Sinu ülesanne:

- kirjuta Ansible'i inventar ja playbook, mis paigaldab Elasticsearchi kolme masinasse;
- kontrolli, et kolm sõlme on üks klaster ja master on valitud;
- tee indeksimall, mis jagab indeksi kolmeks tükiks ja ühe koopiaga;
- käivita `proxmox1`-s Logstash, paigalda `proxmox2`-sse Kibana ja otsi Kibanas eilseid päringuid;
- peata üks sõlm ja siis kaks sõlme, salvesta klastri olek kausta `logid/`;
- vasta README küsimustele.

??? abstract "Õpiväljundid"
    Pärast loengut ja praktikumi oskad:

    1. paigaldada Ansible'iga mitmest masinast koosneva Elasticsearchi klastri;
    2. selgitada võtmeid `cluster.name`, `discovery.seed_hosts` ja `cluster.initial_master_nodes`;
    3. kirjeldada Logstashi toru: sisend, filter ja väljund;
    4. lugeda väljunditest `_cat/nodes` ja `_cat/shards`, kus iga tükk ja koopia asub;
    5. selgitada klastri olekut green, yellow ja red ning sõlme kadumisel toimuvat;
    6. põhjendada, miks klaster ei tööta, kui kolmest master-kandidaadist on alles üks.

??? note "Tabel 9.20. Sõnastik"
    | Mõiste | Inglise keeles | Tähendus |
    |---|---|---|
    | sõlm | node | üks Elasticsearchi protsess, praktikumis üks masin |
    | klaster | cluster | sõlmed, millel on sama `cluster.name` ja mis leiavad üksteist |
    | master | master node | sõlm, mis peab klastri olekut: indeksid, tükid, sõlmed |
    | tükk | shard | indeksi osa, eraldi Lucene'i indeks ühes sõlmes |
    | koopia | replica | tüki teine eksemplar teises sõlmes |
    | kvoorum | quorum | üle poole master-kandidaatidest, ainult siis saab masteri valida |
    | Logstash | | Elasticu logide töötlemise programm: sisend, filter, väljund |
    | grok | | Logstashi filter, mis jagab tekstirea mustri järgi väljadeks |
    | ECS | Elastic Common Schema | Elasticu ühtsed väljanimed, näiteks `host.hostname`, `process.name` |

```mermaid
flowchart LR
  subgraph p1["proxmox1"]
    L["logstash :601"]
    E1["elasticsearch :9200 :9300"]
  end
  subgraph p2["proxmox2"]
    R2["rsyslog"]
    K["kibana :5601"]
    E2["elasticsearch :9200 :9300"]
  end
  subgraph p3["proxmox3"]
    R3["rsyslog"]
    E3["elasticsearch :9200 :9300"]
  end
  R2 & R3 -->|"TCP 601"| L
  L -->|"kirjed"| E1 & E2 & E3
  K -->|päring| E2
  E1 <-->|"9300 klaster"| E2 <-->|"9300"| E3
  B["sinu arvuti: ansible, brauser"] --> K
```

Joonis 9.20. Praktikumi masinad ja teenused. Elasticsearch töötab kõigis kolmes masinas, Logstash `proxmox1`-s ja Kibana `proxmox2`-s (Talvik, 2026).

Failid on näidatud tervikuna. Kui tuleb veateade, ava plokk, mis algab sõnaga **Kui**.

### Abi ja taastamine

- Elasticsearchi logi: `ssh proxmox2 "sudo tail -30 /var/log/elasticsearch/logiklaster.log"`.
- Teenuse olek: `ssh proxmox2 "systemctl status elasticsearch --no-pager"`.
- Logstashi logi: `ssh proxmox1 "cd ~/elastic && docker compose logs --tail 30 logstash"`.
- Kibana logi: `ssh proxmox2 "sudo journalctl -u kibana --no-pager -n 30"`.
- Klaster algusest, kõik andmed kustuvad: `ansible -i konf/elastic/hosts.ini klaster -b -m shell -a "systemctl stop elasticsearch; rm -rf /var/lib/elasticsearch/*"` ja seejärel playbook uuesti.
- Pärast praktikumi saad mälu vabastada: `ansible -i konf/elastic/hosts.ini klaster -b -m systemd -a "name=elasticsearch state=stopped"`, `ssh proxmox2 "sudo systemctl stop kibana"` ja `ssh proxmox1 "cd ~/elastic && docker compose stop"`.
- Küsimused kirjuta Classroomi repositooriumis issue'na.

??? info "Versioonid"
    Elasticsearch 9.5.7 ja Kibana 9.5.7 (RPM-paketid Elasticu hoidlast `artifacts.elastic.co/packages/9.x/yum`), Logstash 9.5.7 (`docker.elastic.co/logstash/logstash:9.5.7`), AlmaLinux 9.

## Osa 12 · Mälu ja masinate aadressid

Iga Elasticsearchi sõlm vajab umbes 1 GB mälu. `proxmox1`-s töötab lisaks Logstash (umbes 600 MB), `proxmox2`-s Kibana (umbes 900 MB). Kõiki kolme ühte 2,7 GB masinasse ei mahu: proovis jäi Kibana 512 MB mäluga käivitamisel hätta ja masin ei vastanud SSH-le. Eilne OpenSearch, Dashboards ja Fluent Bit tuleb peatada: need vajavad sama mälu ja Fluent Bit hoiab porti 601, mida täna kasutab Logstash.

```bash
ssh proxmox1 "cd ~/opensearch && docker compose stop"
ssh proxmox1 "free -h"
ssh proxmox2 "free -h"
ssh proxmox3 "free -h"
```

??? success "Oodatav tulemus"
    Veerus `available` on `proxmox1`-s ja `proxmox2`-s vähemalt 1,8 GB, `proxmox3`-s vähemalt 1,2 GB. Eilsed andmed jäävad alles ja `docker compose start` käivitab OpenSearchi hiljem uuesti.

??? warning "Kui mälu on vähem"
    Vaata, mis võtab mälu: `ssh proxmox2 "ps -eo rss,comm --sort=-rss | head -5"`. `proxmox1`-s peata teenused, mida täna vaja pole. N7 InfluxDB ja Telegraf: `ssh proxmox1 "cd ~/prometheus && docker compose stop influxdb3 telegraf"`. N2 Zabbix: `ssh proxmox1 "cd ~/zabbix && docker compose stop"`. N8 Loki ja Alloy: `ssh proxmox1 "cd ~/prometheus && docker compose stop loki alloy"`.

Klastri sõlmed ühenduvad üksteisega IP-aadressi järgi. Kirjuta kolme masina laborivõrgu aadressid üles:

```bash
for m in proxmox1 proxmox2 proxmox3; do echo "$m $(ssh $m hostname -I | cut -d' ' -f1)"; done
```

??? success "Oodatav tulemus"
    Kolm rida, näiteks `proxmox1 192.168.125.31`. Kui real on Dockeri aadress `172.…`, vali käsu `ssh proxmox1 hostname -I` väljundist laborivõrgu aadress.

## Osa 13 · Inventar ja playbook

Taust: [loengu osa 14](lecture.md#14-klaster-solmed-ja-rollid). Eile paigaldasid OpenSearchi konteinerina ühte masinasse. Kolme masina jaoks oleks käsitsi paigaldamine kolm korda sama töö ja üks erinev seadistus jääb kindlasti märkamata. Playbook teeb kõigis masinates sama ja ainult sõlme nimi ning aadress tulevad igale masinale oma.

Loo kaust ja inventar. Grupp `klaster` on kolm masinat. `ansible_host` on masina aadress, seda kasutab ka mall.

```bash
mkdir -p konf/elastic/templates konf/elastic/logstash
```

???+ example "Fail `konf/elastic/hosts.ini`"
    ```ini
    [klaster]
    proxmox1 ansible_host=PROXMOX1-IP
    proxmox2 ansible_host=PROXMOX2-IP
    proxmox3 ansible_host=PROXMOX3-IP
    ```

Asenda `PROXMOX1-IP`, `PROXMOX2-IP` ja `PROXMOX3-IP` osa 12 aadressidega. Kontrolli, et Ansible jõuab kõigisse:

```bash
ansible -i konf/elastic/hosts.ini klaster -m ping
```

??? success "Oodatav tulemus"
    Kolm rida `SUCCESS` ja `"ping": "pong"`.

??? warning "Kui mõni masin on `UNREACHABLE`"
    Inventaris on vale aadress või SSH-võti pole selles masinas. Proovi `ssh <aadress>`. Kui `~/.ssh/config`-is on kasutajanimi kirjas ainult nime `proxmox2` juures, lisa inventari lõppu read `[klaster:vars]` ja `ansible_user=<kasutajanimi>`.

### Elasticsearchi seadistus mallist

Iga sõlme seadistus on fail `/etc/elasticsearch/elasticsearch.yml`. Kolmes masinas on see peaaegu sama, erinevad ainult `node.name` ja `network.host`. Seepärast on see Jinja mall: `{{ inventory_hostname }}` on masina nimi inventaris ja tsükkel `{% for %}` kirjutab kõigi grupi masinate aadressid.

???+ example "Fail `konf/elastic/templates/elasticsearch.yml.j2`"
    ```yaml
    cluster.name: logiklaster
    node.name: {{ inventory_hostname }}
    path.data: /var/lib/elasticsearch
    path.logs: /var/log/elasticsearch
    network.host: {{ ansible_host }}
    http.host: 0.0.0.0
    discovery.seed_hosts:
    {% for h in groups['klaster'] %}
      - {{ hostvars[h].ansible_host }}
    {% endfor %}
    cluster.initial_master_nodes:
    {% for h in groups['klaster'] %}
      - {{ h }}
    {% endfor %}
    xpack.security.enabled: false
    ```

- `cluster.name` peab olema kõigis sõlmedes sama. Teise nimega sõlm ei liitu.
- `network.host` on aadress, mille kaudu sõlmed omavahel räägivad (port 9300). `http.host: 0.0.0.0` lubab päringuid pordile 9200 igalt aadressilt.
- `discovery.seed_hosts` on aadressid, kust sõlm käivitudes teisi otsib.
- `cluster.initial_master_nodes` on kasutusel ainult klastri esimesel käivitusel: need sõlmed hääletavad esimese masteri.
- `xpack.security.enabled: false` lülitab välja paroolid ja TLS-i, nagu eile OpenSearchis. Töökohas nii ei tehta, sest port 9200 on nüüd laborivõrgus avatud.

**Ennusta:** mis rida tekib `proxmox2` failis kohale `node.name`?

??? success "Vastus"
    `node.name: proxmox2`. `inventory_hostname` on nimi inventari rea alguses, aadress on `ansible_host`.

### Playbook

Playbook on ülesehituselt sama nagu N4 Zabbixi agendi oma: allkirjavõti, hoidla, pakett, seadistus, teenus. Juurde tuleb neli ülesannet, mida Elasticsearch vajab:

- RPM-pakett seadistab paigaldamisel ise TLS-i ja paneb selle paroolid sõlme võtmehoidlasse (`elasticsearch-keystore`). Kuna meie mall lülitab turvalisuse välja, jäävad paroolid üle ja Elasticsearch ei käivitu veaga `invalid configuration for xpack.security.transport.ssl`. Ülesanne eemaldab need.
- `vm.max_map_count` on sama Linuxi piirang, mille eile võib-olla käsitsi tõstsid.
- Java mälu on 512 MB eraldi failis kaustas `jvm.options.d`. Ilma selleta võtab Elasticsearch pool masina mälust.
- Tulemüür lubab pordi 9200 päringutele ja 9300 sõlmede omavahelisele suhtlusele.

??? example "Fail `konf/elastic/klaster.yml`"
    ```yaml
    # Käivitus: ansible-playbook -i konf/elastic/hosts.ini konf/elastic/klaster.yml
    - name: Elasticsearchi sõlm
      hosts: klaster
      become: true
      tasks:
        - name: Elasticu allkirjavõti
          ansible.builtin.rpm_key:
            key: https://artifacts.elastic.co/GPG-KEY-elasticsearch
            state: present

        - name: Elasticu 9.x hoidla
          ansible.builtin.yum_repository:
            name: elasticsearch
            description: Elasticsearch 9.x
            baseurl: https://artifacts.elastic.co/packages/9.x/yum
            gpgcheck: true
            enabled: true

        - name: Elasticsearchi pakett
          ansible.builtin.dnf:
            name: elasticsearch-9.5.7
            state: present

        - name: Paigalduse loodud TLS-i paroolid võtmehoidlast välja
          ansible.builtin.shell: |
            ks=/usr/share/elasticsearch/bin/elasticsearch-keystore
            for k in xpack.security.http.ssl.keystore.secure_password \
                     xpack.security.transport.ssl.keystore.secure_password \
                     xpack.security.transport.ssl.truststore.secure_password; do
              if $ks list | grep -qx "$k"; then $ks remove "$k"; echo eemaldatud; fi
            done
          register: votmed
          changed_when: "'eemaldatud' in votmed.stdout"

        - name: Mäluala piirang, mida Elasticsearch vajab
          ansible.posix.sysctl:
            name: vm.max_map_count
            value: "262144"
            state: present

        - name: Seadistus mallist
          ansible.builtin.template:
            src: templates/elasticsearch.yml.j2
            dest: /etc/elasticsearch/elasticsearch.yml
            owner: root
            group: elasticsearch
            mode: "0660"
          notify: Taaskäivita Elasticsearch

        - name: Java mälu 512 MB
          ansible.builtin.copy:
            dest: /etc/elasticsearch/jvm.options.d/heap.options
            content: |
              -Xms512m
              -Xmx512m
            owner: root
            group: elasticsearch
            mode: "0660"
          notify: Taaskäivita Elasticsearch

        - name: Tulemüür lubab pordid 9200 ja 9300
          ansible.posix.firewalld:
            port: "{{ item }}"
            permanent: true
            immediate: true
            state: enabled
          loop: [9200/tcp, 9300/tcp]

        - name: Elasticsearch käivitub ka pärast taaskäivitust
          ansible.builtin.systemd:
            name: elasticsearch
            enabled: true
            state: started
            daemon_reload: true

      handlers:
        - name: Taaskäivita Elasticsearch
          ansible.builtin.systemd:
            name: elasticsearch
            state: restarted
    ```

Käivita playbook. Paketi allalaadimine (umbes 600 MB) ja esimene käivitus võtavad kokku 5–10 minutit.

```bash
ansible-playbook -i konf/elastic/hosts.ini konf/elastic/klaster.yml
```

??? success "Oodatav tulemus"
    `PLAY RECAP` real on igal masinal `failed=0`. Võtmehoidla ülesanne on esimesel korral `changed`, teisel käivitusel `ok`.

??? warning "Kui ülesanne „Elasticsearch käivitub“ annab vea"
    Vaata selle masina logist esimest `ERROR` rida: `ssh proxmox2 "sudo grep -m1 -A2 ERROR /var/log/elasticsearch/logiklaster.log"`.

    - `invalid configuration for xpack.security.transport.ssl` tähendab, et võtmehoidla ülesanne puudub või on mallist eespool vales kohas.
    - `max virtual memory areas vm.max_map_count` tähendab, et sysctl ülesanne puudub.
    - `failed to obtain node locks` tähendab, et eelmine Elasticsearchi protsess töötab veel: `ssh proxmox2 "sudo pkill -f org.elasticsearch; sudo systemctl start elasticsearch"`.
    - Kui viga pole, aga teenus jäi `activating` olekusse, oota minut. Java käivitub 2,7 GB mäluga masinas aeglaselt.

??? warning "Kui ülesanne `ansible.posix.sysctl` või `firewalld` annab vea `couldn't resolve module`"
    Kogum `ansible.posix` on paigaldamata: `ansible-galaxy collection install ansible.posix`.

## Osa 14 · Klaster

Taust: [loengu osad 14 ja 16](lecture.md#16-masteri-valimine-ja-kvoorum). Kolm sõlme leidsid üksteist aadressidelt `discovery.seed_hosts` ja valisid masteri. Päringu võid saata ükskõik millisele sõlmele, vastus on sama.

**Ennusta:** mitu sõlme on klastris ja mitu neist on master?

```bash
ssh proxmox1 "curl -s 'localhost:9200/_cat/nodes?v'"
ssh proxmox2 "curl -s 'localhost:9200/_cluster/health?pretty'" | tee logid/n9b-klaster.txt
```

??? success "Oodatav tulemus"
    `_cat/nodes` näitab kolme rida, igal sõlmel oma aadress ja nimi `proxmox1`, `proxmox2`, `proxmox3`. Veerus `node.role` on `cdfhilmrstw`: iga täht on üks roll, näiteks `m` master-kandidaat, `d` andmed, `i` ingest. Veerus `master` on täpselt ühel real `*`, see on valitud master. Teised on `-`.

    `_cluster/health` näitab `"cluster_name" : "logiklaster"`, `"status" : "green"` ja `"number_of_nodes" : 3`.

??? warning "Kui sõlmi on 1 või 2"
    Puuduv sõlm ei leidnud teisi. Vaata selle logist rida `master not discovered`: `ssh proxmox3 "sudo grep -m3 'master not discovered\|cluster UUID' /var/log/elasticsearch/logiklaster.log"`.

    - Kontrolli, kas port 9300 on lahti: `ssh proxmox3 "timeout 3 bash -c '</dev/tcp/PROXMOX1-IP/9300' && echo lahti || echo kinni"`.
    - Kui sõlm käivitus enne, kui teised olid valmis, ja tegi endale oma ühe sõlmega klastri, on logis `cluster UUID` ja see erineb teiste omast. Siis kustuta selle sõlme andmed ja käivita uuesti: `ssh proxmox3 "sudo systemctl stop elasticsearch && sudo rm -rf /var/lib/elasticsearch/* && sudo systemctl start elasticsearch"`.

??? question "Kontrolli ennast"
    Eile oli OpenSearchi ühe sõlmega indeksi tervis yellow. Miks on tänase klastri tervis green, kuigi andmeid veel pole?

    ??? success "Vastus"
        Klastri tervis on kõige halvema indeksi tervis. Indekseid veel ei ole, nii et puudu pole ühtegi tükki ega koopiat. Kolme sõlmega klastris saab koopia minna teise sõlme, nii et ka tulevased indeksid on green.

## Osa 15 · Indeksimall

Taust: [loengu osa 15](lecture.md#15-tukid-ja-koopiad). Indeksimall annab uuele indeksile seaded enne esimest kirjet. Täna jagab mall iga `logid-*` indeksi kolmeks tükiks, et need jaotuksid kolme sõlme vahel. Igal tükil on üks koopia. Kokku on indeksil kuus tükki: kolm esmast (primary) ja kolm koopiat.

???+ example "Fail `konf/elastic/mall.json`"
    ```json
    {
      "index_patterns": ["logid-*"],
      "template": {
        "settings": {
          "number_of_shards": 3,
          "number_of_replicas": 1
        }
      }
    }
    ```

```bash
scp konf/elastic/mall.json proxmox1:
ssh proxmox1 "curl -s -X PUT 'localhost:9200/_index_template/logid' -H 'Content-Type: application/json' -d @mall.json"
```

??? success "Oodatav tulemus"
    `{"acknowledged":true}`.

Mall peab olema enne Logstashi käivitamist. Kui indeks on juba loodud, tükkide arvu enam muuta ei saa: uus arv kehtib alles järgmisel päeval tekkival indeksil.

## Osa 16 · Logstash ja Kibana

Taust: [loengu osa 13](lecture.md#13-elastic-stack-ja-logstash). Logstash on Elastic Stacki logide töötleja. Selle toru on kolm osa:

- **input** võtab kirjed vastu: TCP port 601, sama, kuhu `proxmox2` ja `proxmox3` eile saatsid. rsyslogi reeglit muuta pole vaja.
- **filter** jagab rea väljadeks. `grok` kasutab valmis mustrit `SYSLOG5424LINE`, mis tunneb ära eilse RFC 5424 vormingu. `date` paneb kirje ajaks syslogi päise aja, mitte vastuvõtmise aja.
- **output** saadab kirjed Elasticsearchi, päeva kaupa indeksisse `logid-AAAA.KK.PP`. Aadresse on kolm: kui üks sõlm ei vasta, saadab Logstash teistele.

???+ example "Fail `konf/elastic/logstash/syslog.conf`"
    ```
    input {
      tcp {
        port => 601
      }
    }

    filter {
      grok {
        match => { "message" => "%{SYSLOG5424LINE}" }
        overwrite => ["message"]
      }
      date {
        match => ["timestamp", "ISO8601"]
        remove_field => ["timestamp"]
      }
    }

    output {
      elasticsearch {
        hosts => ["http://PROXMOX1-IP:9200", "http://PROXMOX2-IP:9200", "http://PROXMOX3-IP:9200"]
        index => "logid-%{+YYYY.MM.dd}"
        data_stream => false
      }
    }
    ```

`overwrite => ["message"]` asendab terve syslogi rea ainult teksti osaga. `data_stream => false` kirjutab tavalisse indeksisse, mitte Elasticu andmevoogu, et indeksi nimi oleks sama mis eile.

???+ example "Fail `konf/elastic/compose.yaml`"
    ```yaml
    services:
      logstash:
        image: docker.elastic.co/logstash/logstash:9.5.7
        restart: unless-stopped
        environment:
          LS_JAVA_OPTS: "-Xms256m -Xmx256m"
          XPACK_MONITORING_ENABLED: "false"
        ports:
          - "601:601"
        volumes:
          - ./logstash/syslog.conf:/usr/share/logstash/pipeline/logstash.conf:ro
    ```

Asenda failis `syslog.conf` aadressid, kopeeri failid `proxmox1`-sse ja käivita. Image on umbes 900 MB, esimene käivitus võtab mitu minutit.

```bash
ssh proxmox1 "mkdir -p ~/elastic/logstash"
scp konf/elastic/compose.yaml proxmox1:elastic/
scp konf/elastic/logstash/syslog.conf proxmox1:elastic/logstash/
ssh proxmox1 "cd ~/elastic && docker compose up -d"
ssh proxmox1 "sleep 60; cd ~/elastic && docker compose logs --tail 20 logstash"
```

??? success "Oodatav tulemus"
    Logstashi logis on read `Connected to ES instance {url: "http://…:9200/"}` iga sõlme kohta, `Starting tcp input listener {address: "0.0.0.0:601"` ja `Pipeline started {"pipeline.id" => "main"}`.

??? warning "Kui Logstash ei käivitu"
    - `address already in use` või `port is already allocated` tähendab, et eilne Fluent Bit hoiab porti 601. Tee osa 12 algus.
    - `Expected one of …` koos rea numbriga tähendab süntaksiviga failis `syslog.conf`. Tavaliselt on puudu sulg `}` või jutumärk.
    - Konteiner taaskäivitub ja `docker compose ps` näitab `Exited (137)`: mälu sai otsa, vaata osa 12.

Saada kummastki masinast testkirje ja küsi seda Elasticsearchist:

```bash
ssh proxmox2 'logger -t n09b "klaster SINU-KASUTAJANIMI $(hostname)"'
ssh proxmox3 'logger -t n09b "klaster SINU-KASUTAJANIMI $(hostname)"'
ssh proxmox1 "sleep 5; curl -s 'localhost:9200/logid-*/_search?q=process.name:n09b&pretty'" | tee logid/n9b-test.txt | head -60
```

??? success "Oodatav tulemus"
    `"total" : {"value" : 2`. Iga kirje `_source` all on väljad `host.hostname` (`proxmox2` või `proxmox3`), `process.name` (`n09b`), `message` (`klaster …`) ja `@timestamp`. Need on ECS-i väljanimed: eile tegi Fluent Bit väljad `host` ja `ident`, täna teeb Logstash `host.hostname` ja `process.name`.

??? warning "Kui kirjeid ei ole"
    Kas Logstash sai rea? `ssh proxmox1 "cd ~/elastic && docker compose logs --tail 20 logstash"`. Kui real on silt `_grokparsefailure`, ei sobinud rida mustriga: kontrolli, et rsyslogi reeglis on `template="RSYSLOG_SyslogProtocol23Format"`. Kui Logstash ei saanud midagi, vaata osa 4 veaotsingut.

### Kibana

Kibana on Node.js programm ja vajab üle 700 MB mälu: 512 MB piiranguga lõpetab see käivitamisel töö veaga `JavaScript heap out of memory`. `proxmox1`-sse see Elasticsearchi ja Logstashi kõrvale ei mahu, seepärast läheb see `proxmox2`-sse. Pakett tuleb samast Elasticu hoidlast, mille esimene playbook juba lisas. Kibana ühendub sama masina Elasticsearchiga (`localhost:9200`) ja see sõlm suunab päringud teistele.

??? example "Fail `konf/elastic/kibana.yml`"
    ```yaml
    # Käivitus: ansible-playbook -i konf/elastic/hosts.ini konf/elastic/kibana.yml
    - name: Kibana
      hosts: proxmox2
      become: true
      tasks:
        - name: Kibana pakett
          ansible.builtin.dnf:
            name: kibana-9.5.7
            state: present

        - name: Kibana seadistus
          ansible.builtin.copy:
            dest: /etc/kibana/kibana.yml
            content: |
              server.host: "0.0.0.0"
              server.port: 5601
              elasticsearch.hosts: ["http://localhost:9200"]
            owner: root
            group: kibana
            mode: "0660"
          notify: Taaskäivita Kibana

        - name: Kibana mälu 768 MB
          ansible.builtin.lineinfile:
            path: /etc/kibana/node.options
            line: --max-old-space-size=768
          notify: Taaskäivita Kibana

        - name: Tulemüür lubab pordi 5601
          ansible.posix.firewalld:
            port: 5601/tcp
            permanent: true
            immediate: true
            state: enabled

        - name: Kibana käivitub ka pärast taaskäivitust
          ansible.builtin.systemd:
            name: kibana
            enabled: true
            state: started

      handlers:
        - name: Taaskäivita Kibana
          ansible.builtin.systemd:
            name: kibana
            state: restarted
    ```

```bash
ansible-playbook -i konf/elastic/hosts.ini konf/elastic/kibana.yml
```

??? success "Oodatav tulemus"
    `PLAY RECAP` real `proxmox2 … failed=0`. Kibana käivitub 2–3 minutit. Kuni see pole valmis, näitab brauser `Kibana server is not ready yet`.

??? warning "Kui Kibana ei avane ka 5 minuti pärast"
    Vaata logi: `ssh proxmox2 "sudo journalctl -u kibana --no-pager -n 30"`. `heap out of memory` tähendab, et mälupiirang on liiga väike või masinas pole vaba mälu. `Unable to retrieve version information from Elasticsearch nodes` tähendab, et `proxmox2` Elasticsearch ei tööta: `ssh proxmox2 "systemctl status elasticsearch --no-pager"`.

Ava Kibana aadressil `http://PROXMOX2-IP:5601`. Kibana küsib andmevaadet (data view), see on sama mis eilne indeksimuster: **Discover → Create data view**, nimi `logid`, muster `logid-*`, ajaväli `@timestamp`. Otsingurida kasutab KQL-i, mille süntaks on sama mis eilsel DQL-il.

Tee Discoveris eilsed otsingud uuesti, ajavahemik **Last 1 hour**:

- `process.name:sshd`
- `message:"Invalid user"`
- `host.hostname:proxmox2 and message:oracle`

Kui ebaõnnestunud sisselogimisi tänases indeksis ei ole, tekita need nagu osas 6.

??? success "Oodatav tulemus"
    Iga otsing leiab kirjed ja vasakul väljade loendis on `host.hostname`, `process.name`, `message`. Kui klõpsad väljale `host.hostname`, näitab Kibana, mitu protsenti kirjetest on igast masinast.

??? question "Kontrolli ennast"
    Eile oli Fluent Biti mälu 8 MB. Logstashi Java mälu on täna 256 MB ja kogu konteiner üle 500 MB. Millal on Logstash seda väärt?

    ??? success "Vastus"
        Kui kirjeid on vaja palju töödelda: mitu erinevat vormingut, väljade lisamine teistest allikatest, IP-aadressist asukoht, mitu väljundit. Lihtsalt syslogi edasi saatmiseks piisab Fluent Bitist. Suurtes süsteemides töötab Fluent Bit või Beats masinates ja Logstash on keskel.

## Osa 17 · Tükid ja koopiad

Taust: [loengu osa 15](lecture.md#15-tukid-ja-koopiad). Tänane indeks `logid-…` loodi malli järgi kolme tüki ja ühe koopiaga.

**Ennusta:** mitu rida näitab `_cat/shards` tänase indeksi kohta ja kas sama tüki esmane osa ja koopia võivad olla samas sõlmes?

```bash
ssh proxmox1 "curl -s 'localhost:9200/_cat/shards/logid-*?v&s=shard,prirep'" | tee logid/n9b-tukid.txt
```

??? success "Oodatav tulemus"
    Kuus rida: tükid `0`, `1`, `2`, igaüks kahel real. Veerus `prirep` on `p` (primary, esmane) ja `r` (replica, koopia). Kõigil on `STARTED`. Sama tüki `p` ja `r` on alati eri sõlmedes: kui sõlm kaob, peab koopia olema mujal alles. Iga sõlm hoiab kahte tükki.

Elasticsearch otsustab paigutuse ise. Kui tahad teada, miks mõni tükk on seal, kus ta on, või miks ta kuhugi ei mahu, küsi selgitust:

```bash
ssh proxmox1 "curl -s 'localhost:9200/_cat/allocation?v'"
```

??? success "Oodatav tulemus"
    Kolm rida, iga sõlme kohta tükkide arv ja kasutatud kettaruum. Arv on suurem kui 2, sest siin on ka Kibana süsteemi indeksid, mille nimi algab punktiga. Elasticsearch püüab hoida tükkide arvu sõlmedes võrdsena.

## Osa 18 · Sõlm kaob

Taust: [loengu osa 15](lecture.md#15-tukid-ja-koopiad). Töökohas kaob sõlm, kui masin taaskäivitub, ketas saab täis või võrk katkeb. Klaster peab edasi töötama ja otsingud andma kõik kirjed.

Peata `proxmox3`-s Elasticsearch ja vaata kohe klastri olekut ja tükke:

**Ennusta:** mis olekus on klaster esimese 10 sekundi jooksul ja kas otsing leiab ikka kõik kirjed?

```bash
ssh proxmox3 "sudo systemctl stop elasticsearch"
ssh proxmox1 "sleep 10; curl -s 'localhost:9200/_cluster/health?pretty'" | tee logid/n9b-uks-maas.txt
ssh proxmox1 "curl -s 'localhost:9200/_cat/shards/logid-*?v&s=shard,prirep'"
ssh proxmox1 "curl -s 'localhost:9200/logid-*/_count?q=process.name:n09b'"
```

??? success "Oodatav tulemus"
    `"status" : "yellow"`, `"number_of_nodes" : 2`. `"unassigned_shards"` ja `"delayed_unassigned_shards"` on suuremad kui 2, sest koopiad on ka Kibana süsteemi indeksitel. Indeksil `logid-…` on puudu kaks koopiat, tükkide loendis on need olekus `UNASSIGNED`. Kõik esmased tükid on olemas: kui kaotatud sõlmes oli esmane tükk, tegi master teises sõlmes olnud koopia esmaseks. Puudu on kaks koopiat, need on olekus `UNASSIGNED`. Loendus annab sama arvu kirjeid mis enne, andmeid ei kadunud.

Elasticsearch ootab 1 minuti, kas sõlm tuleb tagasi (`index.unassigned.node_left.delayed_timeout`). Seejärel teeb ta puuduvad koopiad allesjäänud sõlmedesse.

```bash
ssh proxmox1 "sleep 70; curl -s 'localhost:9200/_cluster/health?pretty' | grep -E 'status|unassigned'"
ssh proxmox1 "curl -s 'localhost:9200/_cat/shards/logid-*?v&s=shard,prirep'"
```

??? success "Oodatav tulemus"
    `"status" : "green"` ja `"unassigned_shards" : 0`. Kuus tükki on nüüd kahes sõlmes, kummaski kolm. Ühe tüki esmane osa ja koopia on ikka eri sõlmedes.

Too sõlm tagasi ja vaata, kuidas klaster tükid uuesti jagab:

```bash
ssh proxmox3 "sudo systemctl start elasticsearch"
ssh proxmox1 "sleep 60; curl -s 'localhost:9200/_cat/shards/logid-*?v&s=shard,prirep'"
```

??? success "Oodatav tulemus"
    `proxmox3` on jälle tükkide hulgas, osa tükke kopeeriti sinna tagasi. Kui mõni tükk on olekus `RELOCATING` või `INITIALIZING`, oota veel natuke.

??? question "Kontrolli ennast"
    Mis juhtuks, kui indeksi malli seadistus oleks `"number_of_replicas": 0` ja `proxmox3` kaoks?

    ??? success "Vastus"
        Klaster läheks olekusse red: sõlmes olnud esmasel tükil pole koopiat ja see osa kirjetest ei ole kättesaadav. Otsing annaks vähem kirjeid ja vastuses oleks `"_shards": {"failed": 1}`. Kui ketas oleks läinud, oleksid need kirjed kadunud.

## Osa 19 · Kaks sõlme kaob

Taust: [loengu osa 16](lecture.md#16-masteri-valimine-ja-kvoorum). Masteri valimiseks peab hääletama üle poole master-kandidaatidest. Kolmest on see kaks. Kui alles on üks, ei tea see sõlm, kas teised on maas või kas nad hoopis valisid enda vahel uue masteri. Kahe masteriga klaster kirjutaks samu andmeid kahte kohta erinevalt (split brain). Seepärast ei muuda üksik sõlm midagi: ta ei võta vastu uusi kirjeid ega loo indekseid. Otsingutele vastab ta oma kettal olevate andmetega.

**Ennusta:** `proxmox2` ja `proxmox3` peatatakse. Mis vastab `proxmox1` klastri tervise päringule, otsingule ja uue kirje lisamisele?

```bash
ssh proxmox2 "sudo systemctl stop elasticsearch"
ssh proxmox3 "sudo systemctl stop elasticsearch"
ssh proxmox1 "sleep 15; curl -s -m 60 'localhost:9200/_cluster/health?pretty'" | tee logid/n9b-kaks-maas.txt
ssh proxmox1 "curl -s -m 60 'localhost:9200/logid-*/_count'"
ssh proxmox1 "curl -s -m 70 -X POST 'localhost:9200/logid-proov/_doc' -H 'Content-Type: application/json' -d '{\"message\":\"proov\"}'; echo kood \$?"
```

??? success "Oodatav tulemus"
    - Tervise päring ootab 30 sekundit ja vastab veaga `master_not_discovered_exception`, `"status" : 503`.
    - Loendus vastab, sest lugemine on ilma masterita lubatud (`cluster.no_master_block: write`). Vastus tuleb ainult nendest tükkidest, mis on `proxmox1` kettal. Kui mõni tükk oli ainult teistes sõlmedes, on vastuses `"failed"` suurem kui 0 ja kirjeid on vähem.
    - Kirje lisamine ootab ja `curl` katkestab selle 70 sekundi pärast, `kood 28`. Ilma masterita kirjeid vastu ei võeta.
    - Logstash hoiab kirjeid enda juures ja proovib uuesti: `ssh proxmox1 "cd ~/elastic && docker compose logs --tail 3 logstash"` näitab korduvaid ridu `Attempted to resurrect connection to dead ES instance`.

Too sõlmed tagasi:

```bash
ssh proxmox2 "sudo systemctl start elasticsearch"
ssh proxmox3 "sudo systemctl start elasticsearch"
ssh proxmox1 "sleep 60; curl -s 'localhost:9200/_cluster/health?pretty' | grep -E 'status|number_of_nodes'"
```

??? success "Oodatav tulemus"
    Kahe sõlme järel on kvoorum taastunud ja master valitud. Lõpuks `"status" : "green"` ja `"number_of_nodes" : 3`. Logstash saadab vahepeal kogunenud kirjed edasi.

??? question "Kontrolli ennast"
    Ettevõttel on kaks serveriruumi. Ühes on kaks master-kandidaati, teises üks. Mis juhtub, kui ühendus serveriruumide vahel katkeb? Mis siis, kui kahe kandidaadiga serveriruum jääb elektrita?

    ??? success "Vastus"
        Ühenduse katkemisel töötab edasi kahe kandidaadiga pool, sest seal on kvoorum. Ühe kandidaadiga pool lõpetab. Kui kahe kandidaadiga serveriruum jääb elektrita, on alles üks kandidaat ja klaster ei tööta. Seepärast pannakse kolmas master-kandidaat kolmandasse kohta, näiteks pilve.

## Osa 20 · Kokkuvõte

Lisa README lõppu pealkiri `## Klaster` ja vasta selle all küsimustele. Igale küsimusele piisab ühest-kahest lausest.

1. Miks on mallis `cluster.initial_master_nodes` vaja ainult esimesel käivitusel?
2. Mitu tükki ja koopiat on tänasel indeksil ja kuidas need sõlmede vahel jaotusid?
3. Mis juhtus klastri olekuga, kui üks sõlm kadus, ja mis juhtus minuti pärast?
4. Miks ei võtnud `proxmox1` uusi kirjeid vastu, kui kaks sõlme olid maas, kuigi ta töötas ja otsingule vastas?

## Töö esitamine

Praktikum on üks Classroom 50 ülesanne, **Praktikum 9 - Logid täisotsinguga**. Esimese päeva lõpus ja teise päeva lõpus tee commit ja push. Automaatkontroll vaatab esimese päeva tõendeid, teise päeva failid kaustas `konf/elastic` ja `logid/n9b-*.txt` vaatab õpetaja.

Esimese päeva lõpus:

```bash
git add README.md konf logid
git commit -m "Praktikum 9: logid täisotsinguga"
git push
```

Teise päeva lõpus:

```bash
git add README.md konf logid
git commit -m "Praktikum 9: Elasticsearchi klaster"
git push
```

Tulemuse näed Classroom 50-s. Pärast praktikumi peata klaster, kui mälu on vaja teisteks teenusteks (vaata teise päeva **Abi ja taastamine**).

## Lisaülesanded

??? example "1 · Sama otsing Lokis ja OpenSearchis"
    Kui tegid N8, otsi sama sõna mõlemas. Grafana Explore'is `{job="syslog"} |= "oracle"` ja Discoveris `oracle`, ajavahemik **Last 24 hours**. Vaata, mitu kirjet kumbki leidis ja kui kaua päring kestis. Grafana näitab aega päringu inspektoris (**Query inspector**), Dashboards päringu teabes (**Inspect**).

??? example "2 · proxmox1 enda logid"
    Fluent Bit oskab lugeda systemd journalit ([systemd sisend](https://docs.fluentbit.io/manual/pipeline/inputs/systemd)). Lisa failis `fluent-bit.yaml` sisend `systemd` ja teenusele `fluent-bit` ühendused `/var/log/journal:/var/log/journal:ro` ning `/etc/machine-id:/etc/machine-id:ro`. Kontrolli, et Discoveris tekivad `proxmox1` kirjed. Journali väljade nimed on teised, näiteks `_HOSTNAME` ja `SYSLOG_IDENTIFIER`.

??? example "3 · Python klient"
    Andmebaasiga saab suhelda ka programmist. Paigalda `proxmox1`-s teek `opensearch-py` (`python3 -m pip install --user opensearch-py`) ja kirjuta skript, mis otsib indeksist `logid-*` sõna `oracle` ja trükib iga leitud kirje välja `host` ja `message`. Näited on OpenSearchi õpetuses [Power up your Python apps with OpenSearch](https://opensearch.org/blog/power-up-your-python-apps-with-opensearch-a-complete-tutorial/).

??? example "4 · Turvamooduliga OpenSearch"
    Praktikumis oli turvamoodul välja lülitatud, töökohas see nii ei ole. Tee teine Compose'i projekt, kus OpenSearch käivitub turvamooduliga: muutuja `OPENSEARCH_INITIAL_ADMIN_PASSWORD` on tugev parool failist `.env` ja päring käib HTTPS-iga, `curl -k -u admin:<parool> https://localhost:9200` ([Docker](https://docs.opensearch.org/latest/install-and-configure/install-opensearch/docker/)). Mõtle läbi, mida peab Fluent Biti väljundis muutma (`tls`, `http_user`, `http_passwd`). Parool ei lähe Giti.

??? example "5 · OpenSearch Kubernetesesse Helmiga"
    Kubernetesesse paigaldatakse programme Helmi pakettidega (chart). OpenSearchi paketid on repositooriumis [opensearch-project/helm-charts](https://github.com/opensearch-project/helm-charts). Paigalda `proxmox2`-sse ühe masinaga Kubernetes [k3s](https://docs.k3s.io/quick-start) ja [Helm](https://helm.sh/docs/intro/install/), lisa Helmi hoidla `https://opensearch-project.github.io/helm-charts/` ja paigalda pakett `opensearch/opensearch`.

    Pakett käivitab vaikimisi kolm sõlme, igaüks 512 MB Java mäluga, ja turvamooduliga, mis vajab administraatori parooli. Loe paketi failist [values.yaml](https://github.com/opensearch-project/helm-charts/blob/main/charts/opensearch/values.yaml), milline väärtus teeb sellest ühe sõlme (`singleNode`) ja kuidas anda keskkonnamuutujaid (`extraEnvs`), ning kirjuta need oma faili `konf/opensearch-values.yaml`. Kontrolli tulemust käsuga `kubectl get pods` ja küsi klastri olekut aadressilt `_cluster/health` (`kubectl port-forward`).

??? example "6 · Rollid eraldi"
    Tootmisklastris on master-sõlmed ja andmesõlmed eraldi. Lisa mallile muutuja `roll` ja inventari igale reale väärtus, näiteks `proxmox1 ansible_host=… roll=master`. Mallis `node.roles: [ master ]` või `node.roles: [ master, data ]` ([Node roles](https://www.elastic.co/docs/deploy-manage/distributed-architecture/clusters-nodes-shards/node-roles)). Tee üks sõlm ainult masteriks, rakenda playbook ja vaata `_cat/shards`, kuhu tükid läksid. Mõtle, miks kahe andmesõlmega klaster on ikka green.

??? example "7 · Hetktõmmis"
    Klastri koopia ei ole varukoopia: kustutatud indeks kustub kõigist koopiatest. Varukoopia on hetktõmmis (snapshot). Lisa mallile `path.repo: ["/var/lib/elasticsearch-snapshots"]`, loo see kaust kõigis sõlmedes playbookiga ja registreeri hoidla: `PUT _snapshot/kohalik` tüübiga `fs` ([Snapshot and restore](https://www.elastic.co/docs/deploy-manage/tools/snapshot-and-restore)). Tee tõmmis, kustuta tänane indeks ja taasta see tõmmisest. NB: tüüp `fs` nõuab tegelikult kõigi sõlmede jagatud kausta (NFS). Ühe masina kaust töötab ainult siis, kui kõik tükid on selles masinas.

??? example "8 · Indeksi elutsükkel"
    Logid vananevad ja vanu ei ole vaja kiirel kettal hoida. Tee ILM-poliitika, mis kustutab indeksi 7 päeva pärast, ja lisa see indeksimalli seadeks `index.lifecycle.name` ([ILM](https://www.elastic.co/docs/manage-data/lifecycle/index-lifecycle-management)). Võrdle OpenSearchi ISM-iga eilses klastris ([ISM](https://docs.opensearch.org/latest/im-plugin/ism/index/)).

??? example "9 · OpenSearchi klaster"
    Tee sama playbook OpenSearchi jaoks: hoidla `https://artifacts.opensearch.org/releases/bundle/opensearch/3.x/opensearch-3.x.repo`, pakett `opensearch` ja seadistus `/etc/opensearch/opensearch.yml` ([RPM install](https://docs.opensearch.org/latest/install-and-configure/install-opensearch/rpm/)). OpenSearchis on `cluster.initial_master_nodes` asemel `cluster.initial_cluster_manager_nodes`. Peata enne Elasticsearch, kaks klastrit korraga mällu ei mahu.

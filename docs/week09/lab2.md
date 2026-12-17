---
tags:
  - Monitooring
  - Elasticsearch
  - Logstash
  - Kibana
  - Ansible
  - Praktikum
---

# Praktikum: Elasticsearchi klaster

Eile töötas OpenSearch ühe sõlmena ja indeksi tervis oli yellow, sest koopial ei olnud teist sõlme. Täna paigaldad Ansible'iga Elasticsearchi kolme masinasse ja need moodustavad ühe klastri. `proxmox1`-s võtab Logstash vastu samad syslogi kirjed, mida eile võttis Fluent Bit. `proxmox2`-s näitab Kibana neid.

Teises pooles jaotad indeksi kolmeks tükiks, vaatad, kuidas tükid ja koopiad masinate vahel paiknevad, ning peatad kõigepealt ühe ja siis kaks sõlme.

**Edenemine:** laboritahvel <http://192.168.125.187:8092/> (VPN-iga).

## Algseis ja tulemus

Praktikum jätkab eilset. Sinu repositoorium on kloonitud. `proxmox2` ja `proxmox3` saadavad rsyslogiga logid `proxmox1` pordile 601. Kui eilne osa 4 on tegemata, tee see enne osa 5.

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

## Abi ja taastamine

- Elasticsearchi logi: `ssh proxmox2 "sudo tail -30 /var/log/elasticsearch/logiklaster.log"`.
- Teenuse olek: `ssh proxmox2 "systemctl status elasticsearch --no-pager"`.
- Logstashi logi: `ssh proxmox1 "cd ~/elastic && docker compose logs --tail 30 logstash"`.
- Kibana logi: `ssh proxmox2 "sudo journalctl -u kibana --no-pager -n 30"`.
- Klaster algusest, kõik andmed kustuvad: `ansible -i konf/elastic/hosts.ini klaster -b -m shell -a "systemctl stop elasticsearch; rm -rf /var/lib/elasticsearch/*"` ja seejärel playbook uuesti.
- Pärast praktikumi saad mälu vabastada: `ansible -i konf/elastic/hosts.ini klaster -b -m systemd -a "name=elasticsearch state=stopped"`, `ssh proxmox2 "sudo systemctl stop kibana"` ja `ssh proxmox1 "cd ~/elastic && docker compose stop"`.
- Küsimused kirjuta Classroomi repositooriumis issue'na.

??? info "Versioonid"
    Elasticsearch 9.5.7 ja Kibana 9.5.7 (RPM-paketid Elasticu hoidlast `artifacts.elastic.co/packages/9.x/yum`), Logstash 9.5.7 (`docker.elastic.co/logstash/logstash:9.5.7`), AlmaLinux 9.

## Osa 1 · Mälu ja masinate aadressid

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

## Osa 2 · Inventar ja playbook

Taust: [loengu osa 5](lecture2.md#5-klaster-solmed-ja-rollid). Eile paigaldasid OpenSearchi konteinerina ühte masinasse. Kolme masina jaoks oleks käsitsi paigaldamine kolm korda sama töö ja üks erinev seadistus jääb kindlasti märkamata. Playbook teeb kõigis masinates sama ja ainult sõlme nimi ning aadress tulevad igale masinale oma.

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

Asenda `PROXMOX1-IP`, `PROXMOX2-IP` ja `PROXMOX3-IP` osa 1 aadressidega. Kontrolli, et Ansible jõuab kõigisse:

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

## Osa 3 · Klaster

Taust: [loengu osad 5 ja 7](lecture2.md#7-masteri-valimine-ja-kvoorum). Kolm sõlme leidsid üksteist aadressidelt `discovery.seed_hosts` ja valisid masteri. Päringu võid saata ükskõik millisele sõlmele, vastus on sama.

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

## Osa 4 · Indeksimall

Taust: [loengu osa 6](lecture2.md#6-tukid-ja-koopiad). Indeksimall annab uuele indeksile seaded enne esimest kirjet. Täna jagab mall iga `logid-*` indeksi kolmeks tükiks, et need jaotuksid kolme sõlme vahel. Igal tükil on üks koopia. Kokku on indeksil kuus tükki: kolm esmast (primary) ja kolm koopiat.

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

## Osa 5 · Logstash ja Kibana

Taust: [loengu osa 4](lecture2.md#4-elastic-stack-ja-logstash). Logstash on Elastic Stacki logide töötleja. Selle toru on kolm osa:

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
    - `address already in use` või `port is already allocated` tähendab, et eilne Fluent Bit hoiab porti 601. Tee osa 1 algus.
    - `Expected one of …` koos rea numbriga tähendab süntaksiviga failis `syslog.conf`. Tavaliselt on puudu sulg `}` või jutumärk.
    - Konteiner taaskäivitub ja `docker compose ps` näitab `Exited (137)`: mälu sai otsa, vaata osa 1.

Saada kummastki masinast testkirje ja küsi seda Elasticsearchist:

```bash
ssh proxmox2 'logger -t n09b "klaster SINU-KASUTAJANIMI $(hostname)"'
ssh proxmox3 'logger -t n09b "klaster SINU-KASUTAJANIMI $(hostname)"'
ssh proxmox1 "sleep 5; curl -s 'localhost:9200/logid-*/_search?q=process.name:n09b&pretty'" | tee logid/n9b-test.txt | head -60
```

??? success "Oodatav tulemus"
    `"total" : {"value" : 2`. Iga kirje `_source` all on väljad `host.hostname` (`proxmox2` või `proxmox3`), `process.name` (`n09b`), `message` (`klaster …`) ja `@timestamp`. Need on ECS-i väljanimed: eile tegi Fluent Bit väljad `host` ja `ident`, täna teeb Logstash `host.hostname` ja `process.name`.

??? warning "Kui kirjeid ei ole"
    Kas Logstash sai rea? `ssh proxmox1 "cd ~/elastic && docker compose logs --tail 20 logstash"`. Kui real on silt `_grokparsefailure`, ei sobinud rida mustriga: kontrolli, et rsyslogi reeglis on `template="RSYSLOG_SyslogProtocol23Format"`. Kui Logstash ei saanud midagi, vaata eilse osa 4 veaotsingut.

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

Kui ebaõnnestunud sisselogimisi tänases indeksis ei ole, tekita need nagu eilses osas 6.

??? success "Oodatav tulemus"
    Iga otsing leiab kirjed ja vasakul väljade loendis on `host.hostname`, `process.name`, `message`. Kui klõpsad väljale `host.hostname`, näitab Kibana, mitu protsenti kirjetest on igast masinast.

??? question "Kontrolli ennast"
    Eile oli Fluent Biti mälu 8 MB. Logstashi Java mälu on täna 256 MB ja kogu konteiner üle 500 MB. Millal on Logstash seda väärt?

    ??? success "Vastus"
        Kui kirjeid on vaja palju töödelda: mitu erinevat vormingut, väljade lisamine teistest allikatest, IP-aadressist asukoht, mitu väljundit. Lihtsalt syslogi edasi saatmiseks piisab Fluent Bitist. Suurtes süsteemides töötab Fluent Bit või Beats masinates ja Logstash on keskel.

## Osa 6 · Tükid ja koopiad

Taust: [loengu osa 6](lecture2.md#6-tukid-ja-koopiad). Tänane indeks `logid-…` loodi malli järgi kolme tüki ja ühe koopiaga.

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

## Osa 7 · Sõlm kaob

Taust: [loengu osa 6](lecture2.md#6-tukid-ja-koopiad). Töökohas kaob sõlm, kui masin taaskäivitub, ketas saab täis või võrk katkeb. Klaster peab edasi töötama ja otsingud andma kõik kirjed.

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

## Osa 8 · Kaks sõlme kaob

Taust: [loengu osa 7](lecture2.md#7-masteri-valimine-ja-kvoorum). Masteri valimiseks peab hääletama üle poole master-kandidaatidest. Kolmest on see kaks. Kui alles on üks, ei tea see sõlm, kas teised on maas või kas nad hoopis valisid enda vahel uue masteri. Kahe masteriga klaster kirjutaks samu andmeid kahte kohta erinevalt (split brain). Seepärast ei muuda üksik sõlm midagi: ta ei võta vastu uusi kirjeid ega loo indekseid. Otsingutele vastab ta oma kettal olevate andmetega.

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

## Osa 9 · Kokkuvõte

Lisa README lõppu pealkiri `## Klaster` ja vasta selle all küsimustele. Igale küsimusele piisab ühest-kahest lausest.

1. Miks on mallis `cluster.initial_master_nodes` vaja ainult esimesel käivitusel?
2. Mitu tükki ja koopiat on tänasel indeksil ja kuidas need sõlmede vahel jaotusid?
3. Mis juhtus klastri olekuga, kui üks sõlm kadus, ja mis juhtus minuti pärast?
4. Miks ei võtnud `proxmox1` uusi kirjeid vastu, kui kaks sõlme olid maas, kuigi ta töötas ja otsingule vastas?

## Töö esitamine

Repositooriumis on Ansible'i inventar, playbook, mall, Logstashi ja Compose'i failid, indeksimall, klastri vastused ja README vastused.

```bash
git add README.md konf logid
git commit -m "Praktikum 9: Elasticsearchi klaster"
git push
```

Pärast praktikumi peata klaster, kui mälu on vaja teisteks teenusteks (vaata **Abi ja taastamine**).

## Lisaülesanded

??? example "1 · Rollid eraldi"
    Tootmisklastris on master-sõlmed ja andmesõlmed eraldi. Lisa mallile muutuja `roll` ja inventari igale reale väärtus, näiteks `proxmox1 ansible_host=… roll=master`. Mallis `node.roles: [ master ]` või `node.roles: [ master, data ]` ([Node roles](https://www.elastic.co/docs/deploy-manage/distributed-architecture/clusters-nodes-shards/node-roles)). Tee üks sõlm ainult masteriks, rakenda playbook ja vaata `_cat/shards`, kuhu tükid läksid. Mõtle, miks kahe andmesõlmega klaster on ikka green.

??? example "2 · Hetktõmmis"
    Klastri koopia ei ole varukoopia: kustutatud indeks kustub kõigist koopiatest. Varukoopia on hetktõmmis (snapshot). Lisa mallile `path.repo: ["/var/lib/elasticsearch-snapshots"]`, loo see kaust kõigis sõlmedes playbookiga ja registreeri hoidla: `PUT _snapshot/kohalik` tüübiga `fs` ([Snapshot and restore](https://www.elastic.co/docs/deploy-manage/tools/snapshot-and-restore)). Tee tõmmis, kustuta tänane indeks ja taasta see tõmmisest. NB: tüüp `fs` nõuab tegelikult kõigi sõlmede jagatud kausta (NFS). Ühe masina kaust töötab ainult siis, kui kõik tükid on selles masinas.

??? example "3 · Indeksi elutsükkel"
    Logid vananevad ja vanu ei ole vaja kiirel kettal hoida. Tee ILM-poliitika, mis kustutab indeksi 7 päeva pärast, ja lisa see indeksimalli seadeks `index.lifecycle.name` ([ILM](https://www.elastic.co/docs/manage-data/lifecycle/index-lifecycle-management)). Võrdle OpenSearchi ISM-iga eilses klastris ([ISM](https://docs.opensearch.org/latest/im-plugin/ism/index/)).

??? example "4 · OpenSearchi klaster"
    Tee sama playbook OpenSearchi jaoks: hoidla `https://artifacts.opensearch.org/releases/bundle/opensearch/3.x/opensearch-3.x.repo`, pakett `opensearch` ja seadistus `/etc/opensearch/opensearch.yml` ([RPM install](https://docs.opensearch.org/latest/install-and-configure/install-opensearch/rpm/)). OpenSearchis on `cluster.initial_master_nodes` asemel `cluster.initial_cluster_manager_nodes`. Peata enne Elasticsearch, kaks klastrit korraga mällu ei mahu.

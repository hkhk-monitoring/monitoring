---
tags:
  - Monitooring
  - Elasticsearch
  - Loeng
---

# Loeng: Elasticsearch, Logstash ja klaster

Eile töötas OpenSearch ühes masinas ühe sõlmena ja klastri olek oli `yellow`. Täna paned kolme masinasse Elasticsearchi, logid tulevad sisse Logstashi kaudu ja kolm sõlme moodustavad klastri. Loengus vaatame, miks täistekstiotsing on kiire ja kuidas klaster andmed sõlmede vahel jagab.

??? abstract "Õpiväljundid"
    Pärast loengut ja praktikumi oskad:

    1. selgitada, miks pöördregister on suure logimahu korral kiirem kui teksti läbilugemine ja kuidas analüsaator ning BM25 tulemust mõjutavad;
    2. kirjeldada Elastic Stacki osi ja Logstashi toru `input → filter → output`;
    3. selgitada sõlme rolle, esmase tüki ja koopia paigutust ning klastri olekuid `green`, `yellow` ja `red`;
    4. põhjendada, miks klastris on vähemalt kolm master-kandidaati;
    5. seadistada `elasticsearch.yml` failis klastri nime, sõlme nime ja teiste sõlmede aadressid;
    6. kontrollida klastrit API kaudu: `_cluster/health`, `_cat/nodes`, `_cat/shards`.

## 1. Miks täistekstiotsing

Kümme aastat tagasi tekitas keskmise suurusega ettevõte umbes 10 GB logisid päevas. Mikroteenustega ettevõte tekitab täna 1–10 TB päevas. Logifaili saab läbi otsida käsuga `grep`, aga `grep` loeb faili algusest lõpuni. Kui ketas loeb 500 MB sekundis, võtab 1 TB läbilugemine üle poole tunni ja see aeg kulub iga otsingu peale uuesti.

Loki vähendab loetavat teksti siltidega. Päring `{host="proxmox2", app="sshd"}` valib ainult ühe voo ja loeb läbi selle teksti. Kui silti ei tea, näiteks otsid ainult IP-aadressi, loeb Loki kõigi voogude teksti. Loki jagab töö paljude protsesside vahel, kuid loetava teksti hulk ei vähene.

**Täistekstiotsing** pöörab töö ümber. Tekst loetakse läbi üks kord, salvestamise ajal, ja iga sõna kohta pannakse kirja, millistes dokumentides see on. Otsing loeb ainult seda loendit. Selle hinnaks on kettaruum ja mälu: register võtab sageli sama palju ruumi kui logid ise ja Elasticsearchi klaster vajab rohkem mälu kui Loki.

??? question "Kontrolli ennast"
    Sul on 2 TB logisid ja otsid kasutajanime `oracle`. Masinat ega programmi ei tea. Kumb süsteem loeb vähem andmeid?

    ??? success "Vastus"
        Elasticsearch. See vaatab pöördregistrist sõna `oracle` dokumentide loendit. Loki peab ilma sildita läbi lugema kogu teksti valitud ajavahemikus.

## 2. Pöördregister ja analüsaator

Raamatu lõpus on aineregister: sõna ja leheküljed, kus see esineb. **Pöördregister** (inverted index) on sama asi logide jaoks. Seda nimetatakse pöördregistriks, sest tavaliselt on dokumendi küljes tema sõnad, aga siin on sõna küljes tema dokumendid. Registri teeb Java teek **Lucene**, mille kirjutas Doug Cutting 1999. aastal. Elasticsearch ja OpenSearch on Lucene'i ümber ehitatud server, mis lisab REST API ja jagab registri mitme masina vahel.

??? note "Tabel 9.13. Kolm dokumenti ja nende pöördregister"
    | Dokument | Tekst |
    |---|---|
    | 1 | `Failed password for root from 10.0.0.5` |
    | 2 | `Invalid user oracle from 10.0.0.7` |
    | 3 | `Failed password for invalid user oracle from 10.0.0.7` |

    | Sõna | Dokumendid |
    |---|---|
    | `failed` | 1, 3 |
    | `invalid` | 2, 3 |
    | `oracle` | 2, 3 |
    | `10.0.0.7` | 2, 3 |
    | `root` | 1 |

Enne registrisse panemist läbib tekst **analüsaatori** (analyzer). Analüsaatoril on kolm sammu ([Text analysis](https://www.elastic.co/docs/manage-data/data-store/text-analysis)):

- **tükeldaja** (tokenizer) jagab teksti sõnadeks tühikute ja kirjavahemärkide kohalt, IP-aadress jääb üheks sõnaks;
- **filter** `lowercase` teeb kõik tähed väikeseks, seepärast leiab otsing `invalid` ka sõna `Invalid`;
- **tüvefilter** (stemmer) lõikab lõpud ära, näiteks inglise keele analüsaatoris saab sõnadest `connections` ja `connected` tüvi `connect`.

Vaikimisi analüsaator `standard` tükeldab ja teeb tähed väikeseks, kuid tüvesid ei leia. Logide jaoks on see tavaliselt õige, sest veateated ja programmide nimed peavad jääma samaks. Sama analüsaator töötleb ka päringut. Kui dokument ja päring läbivad erineva analüsaatori, ei leia otsing sõna, mis on dokumendis olemas.

```mermaid
flowchart LR
  T["Invalid user oracle<br>from 10.0.0.7"] --> TK["tükeldaja<br>Invalid · user · oracle<br>from · 10.0.0.7"]
  TK --> LC["lowercase<br>invalid · user · oracle<br>from · 10.0.0.7"]
  LC --> R["pöördregister<br>sõna → dokumendid"]
  Q["päring: Oracle"] --> QL["sama analüsaator<br>oracle"]
  QL --> R
```

Joonis 9.10. Dokument ja päring läbivad sama analüsaatori ja kohtuvad registris (Talvik, 2026).

??? question "Kontrolli ennast"
    Dokumendis on `Connection closed by invalid user`. Otsid Lokis `|= "Invalid user"` ja Elasticsearchis fraasi `"Invalid user"`. Kumb leiab selle rea?

    ??? success "Vastus"
        Ainult Elasticsearch. Analüsaator teeb mõlemad väikeseks ja fraas `invalid user` on dokumendis olemas. Loki `|=` võrdleb teksti täpselt, suurtäht `I` ei klapi.

## 3. Relevants ja tekstiotsingu piirid

Kui otsingule vastab 50 000 dokumenti, tuleb need järjestada. Elasticsearch arvutab igale dokumendile skoori algoritmiga **BM25**, mis on Lucene'is vaikimisi kasutusel alates Elasticsearchi versioonist 5.0 ([BM25 algoritm](https://www.elastic.co/blog/practical-bm25-part-2-the-bm25-algorithm-and-its-variables)). Skoor sõltub kolmest asjast:

- **sõna sagedus dokumendis**: mida rohkem kordi otsisõna dokumendis esineb, seda kõrgem skoor, aga 100 kordust ei ole palju parem kui 10;
- **sõna haruldus**: sõna `from` on peaaegu igas logireas ja aitab vähe, sõna `oracle` on harva ja tõstab skoori palju;
- **välja pikkus**: lühike kirje, kus sõna esineb, on tõenäolisemalt otsitav kui pikk kirje sama sõnaga.

Logide otsingus on skoor vähem tähtis kui veebiotsingus, sest logisid sorteeritakse tavaliselt aja järgi. Discover näitab uusimaid kirjeid esimesena. Skoor muutub tähtsaks, kui otsid mitut sõna korraga ja tahad näha kõige paremini sobivaid ridu.

Tekstiotsing leiab ainult neid sõnu, mis on dokumendis olemas. Kui otsid `database connection problems`, ei leia see ridu `DB timeout after 30s`, `Connection pool exhausted` ega `psycopg2.OperationalError: server closed the connection`. See on **sõnavara mittevastavus** (vocabulary mismatch). Intsidendi ajal tuleb seepärast proovida mitut otsisõna või teada, milliseid sõnu programm logis kasutab.

Seda lahendab **vektorotsing**. Mudel teisendab teksti arvude jadaks, mis kirjeldab tähendust, ja otsing leiab tähenduselt lähedased read ka siis, kui sõnad on teised. Elasticsearchis on selleks väljatüüp `dense_vector` ja `semantic_text`, OpenSearchis neural search. Logide igapäevases otsingus jääb põhiliseks BM25, sest auditis on vaja täpset vastet, sarnane rida võib olla vale.

??? question "Kontrolli ennast"
    Otsid `connection refused`. Üks rida sisaldab sõnu `connection` ja `refused` 1 kord ja on 8 sõna pikk. Teine sisaldab neid samuti 1 kord, aga on 200 sõna pikk Java vea jälg. Kumb tuleb BM25 järgi esimesena?

    ??? success "Vastus"
        Lühike rida. Sõnade sagedus ja haruldus on sama, välja pikkus annab lühikesele reale kõrgema skoori.

## 4. Elastic Stack ja Logstash

Elasticsearch ise logifaile ei loe. See salvestab dokumente ja vastab päringutele. Logid toob sinna eraldi programm. Komplekti nimi **ELK** tuli kolme programmi algustähtedest: Elasticsearch (2010), Logstash (2009) ja Kibana (2011) said ühe ettevõtte tooteks 2013. aastal. 2015. aastal lisandusid Go keeles kirjutatud kerged agendid **Beats** ja komplekti nimi muutus Elastic Stackiks.

??? note "Tabel 9.14. Elastic Stacki osad ja OpenSearchi vasted"
    | Osa | Ülesanne | OpenSearchis |
    |---|---|---|
    | Elasticsearch | salvestab dokumendid, teeb registri, vastab päringutele | OpenSearch |
    | Kibana | veebiliides: Discover, töölauad, alarmid, klastri jälgimine | OpenSearch Dashboards |
    | Logstash | võtab logid vastu, tükeldab väljadeks, rikastab, saadab edasi | Logstash või Data Prepper |
    | Beats (Filebeat, Metricbeat, Auditbeat) | kerged agendid masinates, igaüks ühe andmetüübi jaoks | Fluent Bit |
    | Elastic Agent ja Fleet | üks agent kõigi Beatsi tööde jaoks, seadistus Kibanast | OpenTelemetry Collector |

**Logstash** on toru, millel on kolm osa ([Logstash](https://www.elastic.co/docs/reference/logstash)). `input` võtab andmed vastu, näiteks TCP-pordist või failist. `filter` muudab neid: tükeldab rea väljadeks, parandab aja, lisab IP-aadressile riigi. `output` saadab tulemuse edasi, näiteks Elasticsearchi, Kafkasse või faili.

```mermaid
flowchart LR
  R2["proxmox2<br>rsyslog"] -->|"TCP 601"| IN
  R3["proxmox3<br>rsyslog"] -->|"TCP 601"| IN
  subgraph LS["Logstash, proxmox1"]
    IN["input<br>tcp port 601"] --> F["filter<br>grok SYSLOG5424LINE<br>date"]
    F --> OUT["output<br>elasticsearch"]
  end
  OUT --> E1["es01"]
  OUT --> E2["es02"]
  OUT --> E3["es03"]
```

Joonis 9.11. Praktikumi Logstashi toru: rsyslog saadab, grok tükeldab, väljund jagab kolme sõlme vahel (Talvik, 2026).

Filtri põhitööriist on **grok** ([grok filter](https://www.elastic.co/docs/reference/logstash/plugins/plugins-filters-grok)). Grok on regulaaravaldiste kogu, kus igal mustril on nimi. Muster `%{IP:client_ip}` leiab IP-aadressi ja paneb selle välja `client_ip`. Valmis mustrite seas on `SYSLOG5424LINE`, mis tükeldab RFC 5424 kujul syslogi rea väljadeks:

```text
<38>1 2026-12-18T09:15:02+02:00 proxmox2 sshd 4121 - - Invalid user oracle from 10.0.0.7
```

```ruby
filter {
  grok  { match => { "message" => "%{SYSLOG5424LINE}" } }
  date  { match => [ "syslog5424_ts", "ISO8601" ] }
}
```

Tulemuses on väljad `syslog5424_host` (`proxmox2`), `syslog5424_app` (`sshd`), `syslog5424_proc` (`4121`) ja `syslog5424_msg` (teade). Filter `date` paneb rea aja välja `@timestamp`. Kui muster rida ei tunne, lisab grok dokumendile sildi `_grokparsefailure` ja dokument salvestatakse ikkagi.

Logstash on kirjutatud Javas ja JRubys. See käivitub umbes minutiga ja vaikimisi võtab Java mälu 1 GB. Fluent Bit tegi eile sama töö 8 MB mäluga. Seepärast pannakse masinatesse kerge agent ja Logstash on keskel, kus tehakse raskem töötlus: mitu sisendit, keerulised tingimused, GeoIP, väljund korraga mitmesse kohta. Kui logisid on üle 100 GB päevas, pannakse agentide ja Logstashi vahele puhvriks **Kafka**, et Elasticsearchi uuenduse ajal logid ei kaoks. Kafka hoiab sõnumeid vaikimisi 7 päeva.

??? question "Kontrolli ennast"
    Logstashi väljundis on Kibana Discoveris palju dokumente sildiga `_grokparsefailure`. Mida see tähendab ja kust põhjust otsid?

    ??? success "Vastus"
        Grok ei suutnud rida mustriga `SYSLOG5424LINE` tükeldada. Kõige sagedamini saadab rsyslog vana kujuga rea (RFC 3164, `Dec 18 09:15:02 proxmox2 sshd[4121]: …`). Kontrolli rsyslogi reeglis malli `RSYSLOG_SyslogProtocol23Format` ja vaata dokumendi välja `message`.

## 5. Klaster: sõlmed ja rollid

**Sõlm** (node) on üks töötav Elasticsearchi protsess. **Klaster** on sõlmed, millel on sama `cluster.name` ja mis leiavad üksteist võrgust üles. Sõlmed räägivad omavahel **transpordipordi** 9300 kaudu, kliendid, Kibana ja Logstash kasutavad HTTP-porti 9200 ([networking](https://www.elastic.co/docs/reference/elasticsearch/configuration-reference/networking-settings)). Klient võib päringu saata ükskõik millisele sõlmele: see sõlm teab, kus andmed on, küsib neid teistelt ja paneb vastuse kokku.

Igal sõlmel on üks või mitu **rolli** ([node roles](https://www.elastic.co/docs/deploy-manage/distributed-architecture/clusters-nodes-shards/node-roles)). Vaikimisi on sõlmel kõik rollid. Väikeses klastris, ka praktikumis, teeb iga sõlm kõike.

??? note "Tabel 9.15. Sõlme rollid"
    | Roll | Mida teeb | Mida vajab |
    |---|---|---|
    | `master` | hoiab klastri olekut: millised indeksid, tükid ja sõlmed on olemas ja kus iga tükk asub; otsustab tükkide paigutuse | vähe protsessorit ja mälu, stabiilset võrku |
    | `data` | hoiab tükke, kirjutab uued dokumendid registrisse, teeb otsingu | palju mälu, kiiret ketast, protsessorit |
    | `ingest` | töötleb dokumendi enne salvestamist ingest-toruga, sarnaselt Logstashi filtrile | protsessorit |
    | koordineeriv | võtab päringu vastu, saadab andmesõlmedele ja paneb vastused kokku; selles rollis on iga sõlm | keskmiselt mälu ja protsessorit |

Tootmises rollid eraldatakse. Tüüpiline klaster on 3 väikest ainult `master` rolliga sõlme ja N suurt andmesõlme. Põhjus: kui andmesõlm saab raske päringu ja Java mälu saab täis, peatub protsess mõneks sekundiks prügikoristuseks. Kui sama sõlm hoiab klastri olekut, jääb kogu klaster selleks ajaks juhita.

Sõlme seadistus on failis `/etc/elasticsearch/elasticsearch.yml`. Praktikumis teeb Ansible sellest faili mallist iga masina jaoks:

```yaml
cluster.name: logid
node.name: es02
network.host: 192.168.125.12
discovery.seed_hosts: ["192.168.125.11", "192.168.125.12", "192.168.125.13"]
cluster.initial_master_nodes: ["es01", "es02", "es03"]
xpack.security.enabled: false
```

- `cluster.name` peab olema kõigil sama, teise nimega sõlm klastriga ei liitu;
- `node.name` on igal sõlmel erinev, see on nimi väljundis `_cat/nodes`;
- `network.host` on aadress, millel sõlm kuulab; vaikimisi kuulab Elasticsearch ainult `localhost`-il ja teised masinad seda ei näe;
- `discovery.seed_hosts` on aadressid, kust sõlm käivitudes teisi sõlmi otsib ([discovery](https://www.elastic.co/docs/deploy-manage/distributed-architecture/discovery-cluster-formation));
- `cluster.initial_master_nodes` loetleb master-kandidaadid klastri esimesel käivitusel, pärast klastri tekkimist seda enam ei kasutata;
- `xpack.security.enabled: false` lülitab välja paroolid ja TLS-i; tootmises see nii ei ole.

Java mälu pannakse eraldi faili `/etc/elasticsearch/jvm.options.d/heap.options` ridadega `-Xms512m` ja `-Xmx512m`. Tootmises on mälu pool masina mälust, kuid mitte üle 31 GB. Teise poole kasutab operatsioonisüsteem failide puhvrina ja Lucene loeb registrit sealt. Tulemüüris peavad olema avatud pordid 9200 ja 9300, muidu sõlmed üksteist ei leia.

??? question "Kontrolli ennast"
    Käivitasid kolm sõlme, aga `_cat/nodes` näitab igas masinas ainult ühte sõlme. Logis on `master not discovered yet`. Mida kontrollid?

    ??? success "Vastus"
        Kas `network.host` on masina IP-aadress, mitte `localhost`. Kas tulemüüris on port 9300 avatud (`firewall-cmd --list-ports`). Kas `cluster.name` on kõigil sõlmedel sama ja `discovery.seed_hosts` sisaldab teiste masinate aadresse.

## 6. Tükid ja koopiad

Indeks on loogiline nimi. Füüsiliselt jaguneb indeks **tükkideks** (shard), igaüks neist on eraldi Lucene'i register ([clusters, nodes, shards](https://www.elastic.co/docs/deploy-manage/distributed-architecture/clusters-nodes-shards)). Tükkide arvu määrab `number_of_shards` indeksi loomisel ja seda hiljem lihtsalt muuta ei saa. Igast **esmasest tükist** (primary) tehakse `number_of_replicas` **koopiat** (replica). Koopiate arvu saab igal ajal muuta.

Elasticsearch paneb koopia alati teise sõlme kui esmase tüki. Kui koopia oleks samas sõlmes, kaoks sõlme rikke korral mõlemad. Praktikumi indeksimall annab igale päevaindeksile 3 tükki ja 1 koopia, kokku 6 tükki kolmes sõlmes:

```mermaid
flowchart TB
  subgraph es01["es01"]
    P0["P0 esmane"]
    R2["R2 koopia"]
  end
  subgraph es02["es02"]
    P1["P1 esmane"]
    R0["R0 koopia"]
  end
  subgraph es03["es03"]
    P2["P2 esmane"]
    R1["R1 koopia"]
  end
  P0 -.-> R0
  P1 -.-> R1
  P2 -.-> R2
```

Joonis 9.12. Indeks 3 tükis ja 1 koopiaga kolmes sõlmes: iga tüki koopia on teises sõlmes (Talvik, 2026).

Uus dokument kirjutatakse esmasesse tükki ja sealt koopiasse. Elasticsearch vastab kirjutajale alles siis, kui koopia on kirjutanud. Otsingul saadab koordineeriv sõlm päringu igast tükist ühele koopiale, kas esmasele või koopiale. Koopia annab seega kaks asja: andmed jäävad sõlme rikke korral alles ja otsingukoormus jaguneb.

**Klastri olek** ütleb, kas kõik tükid on paigutatud ([cluster health API](https://www.elastic.co/docs/api/doc/elasticsearch/operation/operation-cluster-health)):

??? note "Tabel 9.16. Klastri olekud"
    | Olek | Tähendus | Näide |
    |---|---|---|
    | `green` | kõik esmased tükid ja kõik koopiad on paigutatud | kolm sõlme, 1 koopia |
    | `yellow` | kõik esmased tükid on paigutatud, vähemalt üks koopia ei ole | eilne üks sõlm: koopial pole teist sõlme |
    | `red` | vähemalt üks esmane tükk ei ole paigutatud, osa andmeid ei ole otsitav | sõlm kadus ja tükil polnud koopiat |

Kui sõlm kaob, teeb master kaks asja. Kõigepealt muudab ta kadunud sõlme esmaste tükkide koopiad teistes sõlmedes esmasteks, nii et kõik andmed on kohe otsitavad ja olek on `yellow`. Seejärel ootab ta vaikimisi 1 minuti (`index.unassigned.node_left.delayed_timeout`), sest sõlm võib olla lihtsalt taaskäivitamisel ([delayed allocation](https://www.elastic.co/docs/deploy-manage/distributed-architecture/shard-allocation-relocation-recovery/delaying-allocation-when-node-leaves)). Kui sõlm minuti jooksul tagasi ei tule, teeb master puuduvad koopiad allesjäänud sõlmedesse ja olek muutub uuesti `green`-iks.

```mermaid
flowchart LR
  subgraph enne["es02 peatatud, kohe"]
    A1["es01<br>P0 · R2"]
    A3["es03<br>P2 · R1→P1"]
    AX["es02 puudub<br>P1 · R0"]
  end
  subgraph parast["1 minuti pärast"]
    B1["es01<br>P0 · R2 · R1"]
    B3["es03<br>P2 · P1 · R0"]
  end
  enne -->|"master teeb uued koopiad"| parast
```

Joonis 9.13. Sõlme kadumisel tõstetakse koopia esmaseks ja puuduvad koopiad tehakse teistesse sõlmedesse (Talvik, 2026).

??? question "Kontrolli ennast"
    1. Indeksil on 3 tükki ja 1 koopia. Mitu tükki näitab `_cat/shards` kolme sõlmega klastris?
    2. Peatad ühe sõlme. Mis on olek kohe ja mis 2 minuti pärast?
    3. Miks on replica olemas, aga snapshot ikkagi vajalik?

    ??? success "Vastused"
        1. 6: kolm esmast ja kolm koopiat.
        2. Kohe `yellow`, sest kadunud sõlme tükkide koopiad puuduvad. 2 minuti pärast `green`, sest master on teinud koopiad kahte allesjäänud sõlme.
        3. Koopia saab samad muudatused mis esmane tükk. Kui keegi kustutab indeksi, kaob see kõigist koopiatest. Snapshot on eraldi koopia teises kohas.

## 7. Master'i valimine ja kvoorum

Klastri olekut hoiab üks sõlm, **valitud master**. Väljundis `_cat/nodes` on tema real veerus `master` tärn `*`. Kui master kaob, valivad ülejäänud master-kandidaadid uue. Valimine õnnestub ainult siis, kui uue masteri poolt on üle poole kandidaatidest. Seda arvu nimetatakse **kvoorumiks** ([quorum](https://www.elastic.co/docs/deploy-manage/distributed-architecture/discovery-cluster-formation/modules-discovery-quorums)).

Kvoorum hoiab ära **lõhestunud aju** (split brain). Kui klastris on kaks master-kandidaati ja võrk nende vahel katkeb, arvaks kumbki, et teine kadus. Kaks masterit võtaksid kirjutusi vastu, kumbki oma poolel, ja pärast võrgu taastumist oleksid andmed vastuolus. Kvoorumi reegliga ei saa kumbki pool masterit valida, sest kumbki ei ole üle poole.

??? note "Tabel 9.17. Master-kandidaatide arv ja rikked"
    | Kandidaate | Kvoorum | Mitu võib kaduda |
    |---|---|---|
    | 1 | 1 | 0 |
    | 2 | 2 | 0, klaster ei talu ühe sõlme kadumist kindlalt |
    | 3 | 2 | 1 |
    | 5 | 3 | 2 |

Seepärast algab tootmisklaster kolmest master-kandidaadist. Kaks ei ole parem kui üks, sest kumbki kadumine võib klastri peatada. Paarisarv ei anna lisakaitset: nelja kandidaadi korral on kvoorum 3 ja kaduda võib ikka ainult üks. Praktikumis peatad kõigepealt ühe sõlme, klaster töötab edasi. Kui peatad kaks, annab `_cluster/health` vea `master_not_discovered_exception`.

Kolm master-kandidaati peavad olema eri kohtades. Kui klaster on kahes andmekeskuses, jääb ühe kadumisel teise alles üks või kaks kandidaati kolmest ja kvoorum võib kaduda. Seepärast pannakse kolmas kandidaat kolmandasse kohta, näiteks pilve teise saadavuspiirkonda.

??? question "Kontrolli ennast"
    Klastris on 3 master-kandidaati, kaks ühes serveriruumis ja üks teises. Esimeses serveriruumis kaob vool. Kas klaster töötab?

    ??? success "Vastus"
        Ei. Alles on üks kandidaat kolmest, kvoorum on 2. Allesjäänud sõlm ei saa ennast masteriks valida ja klaster ei võta kirjutusi vastu.

## 8. Tootmisklaster

Kolme sõlmega praktikumi klaster näitab põhimõtteid. Tootmisklastril on lisaks neli asja.

**Rollid eraldi.** 3 väikest master-sõlme, N andmesõlme ja suure päringukoormuse korral 2 või rohkem koordineerivat sõlme koormusjaoturi taga. AWS-i OpenSearchi teenuses võib ühes klastris olla kuni 1000 andmesõlme.

**Andmete vananemine.** Logisid otsitakse peamiselt viimaste päevade kohta. **Indeksi elutsükli haldus** (Index Lifecycle Management, ILM) liigutab indekseid vananedes odavamale riistvarale ([ILM](https://www.elastic.co/docs/manage-data/lifecycle/index-lifecycle-management)). OpenSearchis on sama asja nimi Index State Management (ISM).

??? note "Tabel 9.18. Andmete tasemed"
    | Tase | Tüüpiline vanus | Riistvara | Kasutus |
    |---|---|---|---|
    | hot | 0–7 päeva | kiire SSD, palju mälu | kirjutamine ja enamik päringuid |
    | warm | 7–30 päeva | aeglasem ketas | ainult lugemine, tükid liidetakse |
    | cold | 30–90 päeva | HDD, vähem mälu | harvad päringud |
    | frozen | 90+ päeva | objektisalvestus (S3) | päring võtab sekundeid kuni minuteid |
    | delete | 365+ päeva | | indeks kustutatakse |

**Varukoopia.** Koopia ei ole varukoopia. **Snapshot** on indeksite koopia välises hoidlas, näiteks S3-s või MinIO-s ([snapshot and restore](https://www.elastic.co/docs/deploy-manage/tools/snapshot-and-restore)). Snapshot'e tehakse ajakava järgi ja taastamist tuleb proovida, sest kontrollimata varukoopia ei pruugi taastuda.

**Kättesaadavus.** 99,9% tähendab kuni 8,7 tundi katkestust aastas ja selleks piisab kolme sõlmega klastrist, kus on 1 koopia. 99,99% tähendab kuni 52 minutit aastas ja nõuab sõlmi kolmes saadavuspiirkonnas.

??? question "Kontrolli ennast"
    Ettevõte hoiab auditilogisid 1 aasta, aga otsib neid peamiselt eelmise nädala kohta. Kõik indeksid on kiirel SSD-l. Mida soovitad?

    ??? success "Vastus"
        ILM-poliitika: 7 päeva hot, siis warm ja cold, 90 päeva pärast frozen objektisalvestusse ja 365 päeva pärast kustutamine. Lisaks snapshot'id välisesse hoidlasse.

## 9. Elasticsearch ja OpenSearch klastri vaates

OpenSearch on 2021. aastal Elasticsearchi versioonist 7.10.2 tehtud haru. Klaster on mõlemas samamoodi ehitatud: samad tükid, koopiad, olekud, pordid 9200 ja 9300 ning samad API-d `_cluster/health`, `_cat/nodes` ja `_cat/shards`. Eilne OpenSearchi ühe sõlme seadistus ja tänane Elasticsearchi kolme sõlme seadistus erinevad peamiselt võtmete nimede poolest.

??? note "Tabel 9.19. Klastri seadistus Elasticsearchis ja OpenSearchis"
    | | Elasticsearch | OpenSearch |
    |---|---|---|
    | klastri juhi roll | `master` | `cluster_manager`, vana nimi `master` töötab |
    | esimese käivituse loend | `cluster.initial_master_nodes` | `cluster.initial_cluster_manager_nodes` |
    | turvamoodul | X-Pack, `xpack.security.enabled` | Security plugin, `plugins.security.disabled` |
    | indeksite vananemine | ILM | ISM |
    | klastrite vaheline koopia | CCR, tasuline litsents | cross-cluster replication, tasuta |
    | anomaaliate tuvastus | Machine Learning, tasuline litsents | Anomaly Detection plugin, tasuta |
    | litsents | AGPL-3, SSPL või Elastic License | Apache 2.0 |

??? question "Kontrolli ennast"
    Töökohas on OpenSearchi klaster. Elasticsearchi juhendis on käsk `GET _cat/shards?v`. Kas see käsk töötab OpenSearchis?

    ??? success "Vastus"
        Jah. `_cat` API-d on mõlemas samad, sest OpenSearch on Elasticsearchi haru.

??? info "Loe juurde"
    Elasticu dokumentatsioon [Clusters, nodes, and shards](https://www.elastic.co/docs/deploy-manage/distributed-architecture/clusters-nodes-shards) seletab klastri ülesehitust joonistega. OpenSearchi sissejuhatus [Intro to OpenSearch](https://docs.opensearch.org/latest/getting-started/intro/) näitab samu mõisteid OpenSearchi nimedega. Logstashi väljundi seadistus kolme sõlme jaoks on lehel [Elasticsearch output plugin](https://www.elastic.co/docs/reference/logstash/plugins/plugins-outputs-elasticsearch).

??? abstract "Kokkuvõte"
    | Mõiste | Inglise keeles | Tähendus |
    |---|---|---|
    | pöördregister | inverted index | sõna kohta loend dokumentidest, tehakse salvestamisel |
    | analüsaator | analyzer | tükeldab teksti, teeb väikeseks, vajadusel leiab tüve |
    | BM25 | | relevantsi skoor: sõna sagedus, haruldus, välja pikkus |
    | Logstash | | toru `input → filter → output`, grok tükeldab rea väljadeks |
    | sõlm, klaster | node, cluster | Elasticsearchi protsess; sama `cluster.name`-ga sõlmed |
    | esmane tükk, koopia | primary shard, replica | indeksi osa ja selle koopia teises sõlmes |
    | `green`, `yellow`, `red` | cluster health | kõik paigas; koopia puudub; esmane tükk puudub |
    | kvoorum | quorum | üle poole master-kandidaatidest, vähemalt 3 kandidaati |
    | snapshot | | varukoopia välises hoidlas, koopia ei asenda seda |

    Põhimõtted:

    1. Täistekstiotsing loeb teksti üks kord salvestamisel ja otsib registrist, selle hind on ketas ja mälu.
    2. Dokument ja päring peavad läbima sama analüsaatori.
    3. Koopia on alati teises sõlmes kui esmane tükk, seepärast annab üks sõlm oleku `yellow`.
    4. Kolm master-kandidaati talub ühe kadumist, kaks ei talu.
    5. Koopia kaitseb sõlme rikke eest, snapshot kaitseb vea ja kustutamise eest.

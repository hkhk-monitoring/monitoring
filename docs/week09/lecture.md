---
tags:
  - Monitooring
  - OpenSearch
  - Elasticsearch
  - Loeng
---

# Loeng: logid täisotsinguga

N8-s läksid logid Lokisse ja otsing algas alati sildist: masin või programm. Esimesel päeval lähevad samad logid OpenSearchi, mis teeb registri igast sõnast. Siis saab otsida kasutajanime või IP-aadressi ilma, et teaksid, mis masinas või programmis see on.

??? abstract "Õpiväljundid"
    Pärast loengut ja praktikumi oskad:

    1. selgitada, miks masinakesksele seirele lisati andmekeskne logide kiht ja mille poolest pöördregister erineb Loki registrist;
    2. kirjeldada Elasticsearchi ja OpenSearchi ajalugu, komponente ja erinevusi ning põhjendada valikut ühe kasutusjuhu jaoks;
    3. eristada dokumenti, indeksit, välja tüüpe, indeksimalli, aliast ja data stream'i;
    4. valida logide kogumise tööriista: Beats, Logstash, Elastic Agent, Fluent Bit, Data Prepper või OpenTelemetry Collector;
    5. kirjeldada logi teekonda masinast OpenSearch Dashboardsi: rsyslog, Fluent Bit, OpenSearch;
    6. otsida logisid Discoveris DQL-päringuga ja API kaudu ning lugeda kirjeid kokku agregatsiooniga.

## 1. Miks täisotsing

N2 ja N4 Zabbix on üles ehitatud masina ümber: **host → item → trigger → action**. Kõigepealt lood hosti, siis ütled, mida sellelt mõõdetakse ja millal tuleb häire. Iga mõõdik on ette määratud ja Zabbix vastab küsimusele, mille jaoks ta on seadistatud: kas miski on katki.

Viimase kümne aasta jooksul on seire liikunud **andmekeskseks**. Kõigepealt kogutakse andmed ühte kohta ja küsimused tekivad hiljem. Muutusel on kolm põhjust.

- **Masin ei ole enam püsiv.** Kubernetesis tekib ja kaob konteiner mõne minutiga, IP-aadress muutub ja koopiate arv kasvab kolmelt kolmekümnele ning tagasi. Kui iga konteiner oleks Zabbixis host, oleks hommikuks tuhandeid surnud hoste. Andmekeskses seires on konteineri nimi ja rakendus sildid või väljad, mitte eraldi objekt.
- **Andmeid on palju rohkem.** Keskmise suurusega ettevõte tekitas kümme aastat tagasi umbes 10 GB logisid päevas. Mikroteenustega ettevõte tekitab 1–10 TB päevas, suuremad teenusepakkujad kümneid kuni sadu terabaite. Zabbixi andmebaas on tehtud hostide ja mõõdikute jaoks, mitte miljardite logikirjete jaoks. Elasticsearch, OpenSearch ja Loki kasvavad juurde lisatud masinatega.
- **Küsimusi ei tea ette.** Kasutaja teatab, et rakendus on esmaspäeval pärast kella 14 aeglane. Siis tahad teada, millised päringud olid aeglased, mis masinast need tulid, kas vahetult enne paigaldati uus versioon ja kas sama muster on varem esinenud. Neid küsimusi ei saa Zabbixi triggerisse ette kirjutada. Neid küsitakse logidelt jooksvalt.

??? note "Tabel 9.1. Masinakeskne ja andmekeskne seire"
    | | Masinakeskne, Zabbix | Andmekeskne, Elasticsearch, OpenSearch, Loki |
    |---|---|---|
    | põhiküsimus | mis masin see on ja mida sellelt mõõdan | mis andmed mul on ja mida neilt küsin |
    | andmete kuju | ette määratud mõõdik: nimi, tüüp, intervall | JSON-dokument, väljad tekivad andmete järgi |
    | päring | ette kirjutatud trigger | jooksvalt kirjutatud otsing |
    | kasvamine | rohkem hoste ja agente | rohkem andmesõlmi |
    | eeldus | tead ette, mida otsid | leiad mustri andmetest |

Zabbix ei kao. Võrguseadmed, riistvara, SNMP ja püsivad serverid jäävad masinakeskse seire alla. Logide jaoks lisatakse selle kõrvale teine kiht.

```mermaid
flowchart TB
  APP["rakendused, masinad, võrguseadmed"]
  APP --> Z["Zabbix<br>masinad, SNMP, riistvara"]
  APP --> P["Prometheus ja Grafana<br>mõõdikud, N5–N6"]
  APP --> L["Loki<br>logid siltide järgi, N8"]
  APP --> E["Elasticsearch või OpenSearch<br>logid täistekstiga, N9"]
  APP --> T["OpenTelemetry ja Jaeger<br>päringu teekond, N10"]
```

Joonis 9.1. Seire kihid: iga tööriist vastab oma küsimusele (Talvik, 2026).

Lokis algab päring sildivalikuga, näiteks `{app="sshd"}`. Loki leiab registrist selle voo ja loeb läbi ainult selle teksti. See on kiire, kui tead, mis masinast või programmist otsid.

Tihti seda ei tea. Turvaintsidendi korral on teada ainult ründaja IP-aadress `192.168.125.40` ja küsimus on, kus see aadress logides üldse esineb: `sshd`, veebiserver, tulemüür või mõni muu programm. Lokis tuleb siis kirjutada päring `{job="syslog"} |= "192.168.125.40"`. Loki loeb läbi kõigi masinate kõigi programmide kogu teksti valitud ajavahemikus.

**Täistekstiotsing** (full-text search) tähendab, et andmebaas teab iga sõna kohta ette, millistes kirjetes see on. Otsing sõna `192.168.125.40` järgi ei loe teksti läbi, vaid vaatab registrist kirjete loendi.

??? question "Kontrolli ennast"
    Tead ainult kasutajanime `oracle`, keda keegi proovis sisse logida. Masinat ega programmi ei tea. Kas Lokis on otsing kiire?

    ??? success "Vastus"
        Ei ole. Sildivalik peab olema lai, näiteks `{job="syslog"}`, ja Loki loeb läbi kogu teksti. Täistekstiotsingus on sõna `oracle` registris ja kirjed leitakse kohe.

??? question "Kontrolli ennast"
    Kubernetese klastris tekib iga päev sadu uusi konteinereid. Miks ei sobi iga konteineri jaoks Zabbixi hosti loomine?

    ??? success "Vastus"
        Host on Zabbixis püsiv objekt, mis luuakse ja seotakse malliga. Konteinerid kaovad mõne minuti või tunniga ja surnud hostid jäävad alles. Andmekeskses seires on konteineri nimi lihtsalt väli või silt ja otsing käib selle järgi.

## 2. Pöördregister

Raamatu lõpus on aineregister: mõiste ja leheküljed, kus see esineb. Raamatut ei pea algusest lõpuni läbi lugema. **Pöördregister** (inverted index) on sama asi logikirjete jaoks: iga sõna kohta on loend kirjetest, kus see sõna on ([OpenSearch: Intro](https://docs.opensearch.org/latest/getting-started/intro/)).

Enne registrisse panemist tükeldab **analüsaator** (analyzer) teksti sõnadeks ja teeb tähed väikeseks ([Analyzers](https://docs.opensearch.org/latest/analyzers/)). Kirjest `Invalid user admin from 192.168.125.40` saavad sõnad `invalid`, `user`, `admin`, `from` ja `192.168.125.40`.

??? note "Tabel 9.2. Kolm kirjet ja nende pöördregister"
    | Kirje | Tekst |
    |---|---|
    | 1 | `Invalid user admin from 192.168.125.40` |
    | 2 | `Invalid user oracle from 192.168.125.40` |
    | 3 | `Accepted publickey for kasutaja from 192.168.125.11` |

    | Sõna | Kirjed |
    |---|---|
    | `invalid` | 1, 2 |
    | `user` | 1, 2 |
    | `admin` | 1 |
    | `oracle` | 2 |
    | `192.168.125.40` | 1, 2 |
    | `accepted` | 3 |
    | `kasutaja` | 3 |

Päring `oracle` vaatab registrist rea `oracle` ja saab vastuseks kirje 2. Päring `invalid user` võtab kahe rea ühisosa ja saab kirjed 1 ja 2.

<figure markdown="span">
  ![Vasakul neli logikirjet. Analüsaator tükeldab need sõnadeks ja paremal on pöördregister: invalid on kirjetes 1, 2 ja 4, oracle ainult kirjes 2. Otsing sõnale oracle vaatab registrist ja leiab kohe kirje 2, teksti läbi ei loeta.](../images/n09_poordregister.png){ width="760" }
  <figcaption>Joonis 9.2. Kirje läheb analüsaatori kaudu registrisse ja päring loeb registrit (Talvik, 2026).</figcaption>
</figure>

Registril on hind. Iga sõna on registris ja register on sageli sama suur kui logid ise. Loki register on väike, sest selles on ainult sildid ([Loki overview](https://grafana.com/docs/loki/latest/get-started/overview/)). Praktikumis vaatad, kui palju kettaruumi võtavad samad logid OpenSearchis.

Pöördregistri tegi 1999. aastal Doug Cutting Java teegis Apache Lucene. Elasticsearch ja OpenSearch kasutavad Lucene'it siiani. Kuidas analüsaator sõnu teisendab ja kuidas otsingumootor tulemused järjestab, on [teise päeva osas](#teine-paev).

??? question "Kontrolli ennast"
    Mis sõnad tekivad analüsaatoril kirjest `Failed password for root from 10.0.0.5`?

    ??? success "Vastus"
        `failed`, `password`, `for`, `root`, `from`, `10.0.0.5`. Suured tähed muutuvad väikeseks, seega leiab päring `failed` ka kirje, kus oli `Failed`.

## 3. Elasticsearch ja OpenSearch

**Elasticsearch** ilmus 2010. aasta alguses ([Elasticsearch, the server](https://www.elastic.co/blog/elasticsearch-the-server)). Shay Banon kirjutas Lucene'i ümber REST API ja klastri, mis jagab andmed mitme masina vahel. 2012. aastal loodi selle ümber ettevõte Elastic. Logide jaoks kasutati Elasticsearchi koos kahe teise programmiga ja komplekti nimi oli **ELK**:

- **Elasticsearch** hoiab ja otsib;
- **Logstash** (2009) võtab logid vastu ja töötleb neid;
- **Kibana** (2011) näitab logisid ja teeb graafikuid.

Enne ELK-d oli logide jaoks kaks valikut: kallis Splunk või syslog ja `grep`. ELK oli tasuta, keskne ja otsitav. 2015. aastal lisandusid Go keeles kirjutatud kerged agendid **Beats** ja komplekti nimi muutus Elastic Stackiks. Samal aastal hakkas Amazon müüma Elasticsearchi AWS-i teenusena.

Jaanuaris 2021 muutis Elastic litsentsi: alates versioonist 7.11 ei olnud Elasticsearch ja Kibana enam Apache 2.0 litsentsiga, vaid SSPL ja Elastic License all ([Licensing change](https://www.elastic.co/blog/licensing-change)). Pilveteenuse pakkujad ei tohtinud neid enam vabalt teenusena müüa. Open Source Initiative ei loe SSPL-i avatud lähtekoodiga litsentsiks. Amazon teatas samal kuul, et jätkab viimast vaba versiooni ise ([Stepping up for a truly open source Elasticsearch](https://aws.amazon.com/blogs/opensource/stepping-up-for-a-truly-open-source-elasticsearch/)).

12. aprillil 2021 ilmus **OpenSearch**: Elasticsearchi 7.10.2 haru Apache 2.0 litsentsiga ([Introducing OpenSearch](https://aws.amazon.com/blogs/opensource/introducing-opensearch/)). Kibana harust sai **OpenSearch Dashboards**. Sama lugu oli Terraformi ja [OpenTofuga](https://opentofu.org/) ning HashiCorpi Vaulti ja [OpenBaoga](https://openbao.org/): litsents muutus ja kogukond jätkas vana koodi oma nime all.

Septembris 2024 anti OpenSearch üle Linux Foundationi alla loodud OpenSearch Software Foundationile ([Linux Foundation, 2024](https://www.linuxfoundation.org/press/linux-foundation-announces-opensearch-software-foundation-to-foster-open-collaboration-in-search-and-analytics)). Augustis 2024 lisas Elastic Elasticsearchile uuesti avatud litsentsi AGPL ([Elasticsearch is open source, again](https://www.elastic.co/blog/elasticsearch-is-open-source-again)). Täna on kaks eraldi toodet, mis on sarnased, aga mitte enam ühesugused.

<figure markdown="span">
  ![Ülal Elasticsearchi ajajoon: 1999 Lucene, 2010 Elasticsearch, 2013 ELK, 2015 Beats ja AWS-i teenus, 2021 litsentsi muutus, 2024 AGPL, 2025 Elasticsearch 9. 2021. aastal hargneb OpenSearch: 2021 haru versioonist 7.10, 2024 Linux Foundationi sihtasutus, 2025 OpenSearch 3.](../images/n09_ajalugu.png){ width="760" }
  <figcaption>Joonis 9.3. Elasticsearch ja sellest 2021. aastal tehtud haru OpenSearch (Talvik, 2026).</figcaption>
</figure>

Litsentsid on oluline teema, sest seireturg koondub. Cisco ostis 2024. aastal Splunki umbes 28 miljardi dollari eest ([Cisco, 2024](https://newsroom.cisco.com/c/r/newsroom/en/us/a/y2024/m03/cisco-completes-acquisition-of-splunk.html)) ja IBM ostis HashiCorpi. Kui tööriista omanik vahetub, võivad muutuda hind ja litsents. Avatud litsentsiga haru, nagu OpenSearch või OpenTofu, jätab võimaluse edasi minna ilma uue tootjata.

Teine suund on **OpenTelemetry**. Rakendus saadab mõõdikud, logid ja jäljed ühes vormingus ja vastuvõtja võib olla Elasticsearch, OpenSearch, Loki või tasuline teenus. Tootjat saab vahetada ilma rakenduse koodi muutmata. OpenTelemetry tuleb N10-s.

??? note "Tabel 9.3. Elastic ja OpenSearch"
    | | Elastic | OpenSearch |
    |---|---|---|
    | otsing ja hoidmine | Elasticsearch | OpenSearch |
    | veebiliides | Kibana | OpenSearch Dashboards |
    | litsents | Elastic License, SSPL või AGPL | Apache 2.0 |
    | kes arendab | ettevõte Elastic | OpenSearch Software Foundation |
    | API | sarnane, `_search`, `_count` | sarnane, `_search`, `_count` |

Praktikumis kasutad OpenSearchi, sest selle saab ilma litsentsitingimusteta käivitada. Päringud ja mõisted on samad ka Elasticsearchis. N12 Wazuhi andmebaas on samuti OpenSearchi haru ([wazuh-indexer](https://github.com/wazuh/wazuh-indexer)).

??? info "Sama nimi, teine asi: OpenSearch brauseris"
    Sõna OpenSearch on vanem kui andmebaas. 2005. aastal tegi Amazoni tütarettevõte A9 standardi OpenSearch, millega veebileht ütleb brauserile, kuidas selle sisu otsida. Seepärast tekivad Chrome'i seadetes **Search engines** loendisse saidid, mida oled külastanud. Kui otsid artikleid, kontrolli, kumba mõeldakse: standardi juures on XML-fail `opensearch.xml`, andmebaasi juures port 9200.

??? info "Vaata juurde: Elasticsearch 101 ja Get started with OpenSearch"
    Elasticu sari [Elasticsearch 101](https://www.youtube.com/watch?v=yhxfvc3KkZI) on viis inglise keelset videot, igaüks kuni 11 minutit. Esimene tutvustab sarja ja ELK komplekti. Järgmiste osade lingid on loengu osades 4, 5 ja 6.

    OpenSearchi video [Get started with OpenSearch: An introduction and demonstration](https://www.youtube.com/watch?v=u1zxUSWWGjs) (16 min) tutvustab komplekti osi: OpenSearch, OpenSearch Dashboards ja Data Prepper. Teises pooles lisatakse Dashboardsis näidisandmed, otsitakse menüüs **Discover**, tehakse filtrist sektordiagramm ja sama päring menüüs **Dev Tools** REST API kaudu.

??? question "Kontrolli ennast"
    Töökohas on kasutusel Kibana. Kas N9 päringud on seal kasutatavad?

    ??? success "Vastus"
        Jah, enamasti. OpenSearch Dashboards on Kibana haru ja otsingu põhimõte, väljad ja agregatsioonid on samad. Menüüde nimed ja uuemad funktsioonid võivad erineda.

??? question "Kontrolli ennast"
    Miks tegi Amazon 2021. aastal Elasticsearchist oma haru?

    ??? success "Vastus"
        Elastic vahetas versioonist 7.11 alates litsentsi SSPL-i ja Elastic License'i vastu. Need ei lubanud Elasticsearchi vabalt teenusena müüa. Amazon jätkas viimast Apache 2.0 versiooni 7.10.2 nime all OpenSearch.

## 4. Logide kogumine

Elasticsearch ja OpenSearch ei loe ise logifaile. Need võtavad dokumente vastu REST API kaudu. Masina ja andmebaasi vahel on **kogumise kiht**: programm, mis loeb logi, teeb sellest väljad ja saadab edasi. Selle valik mõjutab igapäevast tööd rohkem kui klastri seadistus.

**Beats** on Elasticu kerged Go keeles kirjutatud agendid, iga andmeliigi jaoks oma ([Beats](https://www.elastic.co/docs/reference/beats)). Filebeat loeb logifaile, Metricbeat mõõdikuid, Auditbeat Linuxi auditi logi, Heartbeat kontrollib kättesaadavust ja Packetbeat võrguliiklust. Üks Beat vajab 10–20 MB mälu. Tuhande masinaga keskkonnas tähendab see mitut eraldi teenust ja palju seadistusfaile.

**Logstash** on keskne töötlemise toru: sisend, filter ja väljund ([Logstash](https://www.elastic.co/docs/reference/logstash)). Filter `grok` lõikab vabas vormis logirea väljadeks, `geoip` lisab IP-aadressile riigi ja `date` loeb aja. Logstash töötab Java virtuaalmasinas ja vajab 1–2 GB mälu. Tavaline ülesehitus on Beats igas masinas ja üks kuni kolm Logstashi keskel. Logstashi seadistust vaatad [teise päeva osas](#teine-paev) ja praktikumis.

**Elastic Agent** on 2022. aastast üks programm, mis teeb kõigi Beatside tööd. Selle seadistus ei ole masinas failis, vaid Kibana rakenduses **Fleet**, kust hallatakse kõiki agente korraga ([Fleet and Elastic Agent](https://www.elastic.co/docs/reference/fleet)). Valmis integratsioonid, näiteks nginx, PostgreSQL või Kubernetes, toovad kaasa väljade kirjelduse ja töölauad.

OpenSearchi poolel ei ole Beatside kohta otsest vastet, sest Beats jäi 2021. aastal Elasticu juurde. Kasutatakse vendorist sõltumatuid tööriistu:

- **Fluent Bit** on C keeles kirjutatud agent, mis vajab mõnikümmend megabaiti mälu ([What is Fluent Bit](https://docs.fluentbit.io/manual/about/what-is-fluent-bit)). See on Fluentd projekti osa ja Fluentd on CNCF-i lõpetanud projekt ([CNCF: Fluentd](https://www.cncf.io/projects/fluentd/)). Kubernetesis on Fluent Bit tavaline logide koguja.
- **Data Prepper** on OpenSearchi enda töötlemise toru, Logstashi sarnane ja samuti Java ([Data Prepper](https://docs.opensearch.org/latest/data-prepper/)). AWS müüb seda hallatud teenusena nimega OpenSearch Ingestion.
- **OpenTelemetry Collector** võtab vastu mõõdikuid, logisid ja jälgi ning saadab need ühte või mitmesse kohta korraga ([Collector](https://opentelemetry.io/docs/collector/)).

Kui logisid on üle 100 GB päevas või andmebaasi hooldamise ajal ei tohi logisid kaotada, pannakse agendi ja töötlemise vahele puhver, tavaliselt Kafka. Agent kirjutab Kafkasse ja Logstash loeb sealt nii kiiresti, kui andmebaas jõuab vastu võtta.

```mermaid
flowchart LR
  subgraph M["masinad"]
    FB["Filebeat või Elastic Agent"]
    FL["Fluent Bit"]
    OT["rakendus OpenTelemetry SDK-ga"]
  end
  K[("Kafka<br>puhver")]
  LS["Logstash või<br>Data Prepper"]
  DB[("Elasticsearch või<br>OpenSearch")]
  UI["Kibana või<br>OpenSearch Dashboards"]
  FB --> K
  FL --> K
  OT --> C["OpenTelemetry<br>Collector"] --> K
  K --> LS --> DB --> UI
  FL -.->|"väike keskkond:<br>otse"| DB
```

Joonis 9.4. Logide kogumine suures keskkonnas. Praktikumis saadab Fluent Bit otse OpenSearchi (Talvik, 2026).

??? note "Tabel 9.4. Kogumise tööriistad"
    | Tööriist | Kirjutatud | Mälu | Kus kasutatakse |
    |---|---|---|---|
    | Filebeat ja teised Beats | Go | 10–20 MB | Elastic Stack, iga masin |
    | Elastic Agent | Go | sadu MB | uus Elastic Stack, keskne haldus Fleetis |
    | Logstash | Java | 1–2 GB | keskne töötlemine, grok, rikastamine |
    | Fluent Bit | C | mõnikümmend MB | OpenSearch, Kubernetes, N9 |
    | Data Prepper | Java | sadu MB kuni GB | OpenSearchi keskne töötlemine |
    | OpenTelemetry Collector | Go | sadu MB | mitu vastuvõtjat korraga, N10 |
    | Grafana Alloy | Go | sadu MB | Loki ja Prometheus, N8 |

??? note "Tabel 9.5. Millal mida valida"
    | Olukord | Valik |
    |---|---|
    | uus Elastic Stack | Elastic Agent ja Fleet |
    | vabas vormis logid tuleb väljadeks lõigata | agent, siis Logstash, siis Elasticsearch |
    | OpenSearch | Fluent Bit, vajadusel Data Prepper |
    | samad andmed mitmesse kohta, tootja võib vahetuda | OpenTelemetry Collector |
    | üle 100 GB päevas või logid ei tohi kaduda | Kafka puhvriks |
    | Kubernetes | Fluent Bit või OpenTelemetry Collector igas sõlmes |

Praktikumis kasutad samu logisid mis N8-s. `proxmox2` ja `proxmox3` rsyslog saadab kirjed lisaks Alloyle ka Fluent Bitile.

```mermaid
flowchart LR
  subgraph p23["proxmox2 ja proxmox3"]
    L["programm, näiteks sshd"] --> R["rsyslog"]
  end
  subgraph p1["proxmox1, ~/opensearch"]
    F["Fluent Bit :601"] --> O["OpenSearch :9200"]
    D["OpenSearch Dashboards :5601"] -->|päring| O
  end
  R -->|"syslog, TCP 601"| F
```

Joonis 9.5. Logi teekond masinast OpenSearch Dashboardsi (Talvik, 2026).

- **rsyslog** saadab kirje kujul RFC 5424, kus masina nimi ja programmi nimi on päises eraldi väljadena. N8 reegel jääb alles ja uus reegel failis `/etc/rsyslog.d/opensearch.conf` saadab samad kirjed pordile 601.
- **Fluent Bit** võtab kirjed vastu ja teeb päisest väljad `host`, `ident`, `pid` ning tekstist välja `message` ([Syslog input](https://docs.fluentbit.io/manual/pipeline/inputs/syslog)).
- **OpenSearch** hoiab kirjeid ja teeb registri ([OpenSearch output](https://docs.fluentbit.io/manual/pipeline/outputs/opensearch)).
- **OpenSearch Dashboards** näitab kirjeid menüüs **Discover** ja teeb graafikuid.

??? info "Vaata juurde: Ingesting your data"
    Sarja video [Ingesting your data: Beats, Logstash, Agents, or Language Clients](https://www.youtube.com/watch?v=oIQ435iXdFs) (8 min) võrdleb andmete saatmise viise Elasticu komplektis: otse REST API-ga, programmeerimiskeele teegiga, Beatsi, Logstashi või Elastic Agentiga.

??? question "Kontrolli ennast"
    Fluent Bit ei tööta. Kas `proxmox2` logid lähevad kaduma?

    ??? success "Vastus"
        Ei lähe kohe. rsyslog hoiab saatmata kirjeid järjekorras ja saadab need, kui Fluent Bit uuesti vastab. Kirjed on ka `proxmox2` enda logis ja N8 Lokis.

??? question "Kontrolli ennast"
    Ettevõttes on 300 Kubernetese sõlme ja logid peavad minema nii OpenSearchi kui ka tasulisse pilveteenusesse. Millise koguja valid?

    ??? success "Vastus"
        OpenTelemetry Collectori või Fluent Biti igas sõlmes. Mõlemad on kerged ja oskavad saata mitmesse kohta korraga. Beats ja Elastic Agent on seotud Elastic Stackiga.

## 5. Dokument, indeks ja väli

Tekstirida logifailis on `grep`-i jaoks üks pikk sõne. Sellelt saab küsida, kas sõna `500` esineb. Ei saa küsida, millised vastused olid vahemikus 500–599 ja kestsid üle 200 millisekundi, sest tekst ei ütle, mis osa on vastuse kood ja mis kestus.

OpenSearchis ja Elasticsearchis on kirje **dokument**: JSON-objekt väljadega. Iga väli on eraldi otsitav, filtreeritav ja loendatav. Seda nimetatakse **struktureeritud logimiseks**. Üks praktikumi syslogi kirje on selline:

```json
{
  "@timestamp": "2026-12-17T08:31:02.000Z",
  "host": "proxmox2",
  "ident": "sshd",
  "pid": "1532",
  "message": "Invalid user oracle from 192.168.125.40 port 51122"
}
```

<figure markdown="span">
  ![Ülal syslogi kirje, kus on aeg, masin proxmox2, programm sshd ja tekst. Fluent Bit teeb sellest JSON-dokumendi väljadega @timestamp, host, ident, pid ja message. Paremal väljade tüübid: text tükeldatakse sõnadeks, keyword hoiab terve väärtuse filtreerimiseks ja loendamiseks, date on aeg.](../images/n09_dokument.png){ width="760" }
  <figcaption>Joonis 9.6. Syslogi kirjest saab dokument väljadega (Talvik, 2026).</figcaption>
</figure>

Väljade nimed valib see, kes dokumendi teeb. Fluent Bit kasutab nimesid `host` ja `ident`, Logstash teeb samast kirjest väljad `host.hostname` ja `process.name`. Elastic avaldas 2019. aastal väljanimede standardi **ECS** (Elastic Common Schema, [ECS](https://www.elastic.co/docs/reference/ecs)), kus masina nimi on alati `host.name`, programm `process.name` ja vastuse kood `http.response.status_code`. Kui kõik allikad kasutavad samu nimesid, töötab üks töölaud ja üks päring kõigi jaoks.

### Indeks

Dokumendid on **indeksis**. See ei ole SQL-i indeks, mis kiirendab tabeli otsingut. Elasticsearchi ja OpenSearchi indeks on dokumentide kogum, mis vastab andmebaasi tabelile. Nimi tuleb sellest, et iga indeksi all on Lucene'i pöördregister.

Logide jaoks tehakse **ajapõhised indeksid**. Fluent Bit teeb iga päeva jaoks uue indeksi: `logid-2026.12.17`, `logid-2026.12.18`. Sellel on kolm põhjust:

- eilsesse indeksisse enam ei kirjutata, seega saab selle kokku pakkida ja varundada;
- vanema indeksi saab viia odavamale kettale ilma tänast puutumata;
- vanad logid kustutatakse terve indeksi kaupa, mis on palju kiirem kui dokumentide kaupa kustutamine.

Päring `logid-*` otsib kõigist päevadest korraga.

### Väljade tüübid ja kaardistus

Iga välja kohta on teada tüüp. Seda kirjeldust nimetatakse **kaardistuseks** (mapping). Kui tüüpi ette ei anta, paneb OpenSearch selle esimese dokumendi järgi ise. Seda nimetatakse **dünaamiliseks kaardistuseks** (dynamic mapping, [Mappings](https://docs.opensearch.org/latest/field-types/mappings/)). Tekstiväljast tehakse kaks välja:

- `host` on tüüpi `text`: analüsaator tükeldab selle sõnadeks ja seda kasutatakse otsingus;
- `host.keyword` on tüüpi `keyword`: väärtus on tervikuna, seda kasutatakse loendamisel ja sorteerimisel ([Keyword](https://docs.opensearch.org/latest/field-types/supported-field-types/keyword/)).

??? note "Tabel 9.6. text ja keyword"
    | | `message` (text) | `host.keyword` (keyword) |
    |---|---|---|
    | väärtus | `Invalid user oracle from …` | `proxmox2` |
    | registris | iga sõna eraldi | kogu väärtus ühe sõnana |
    | otsing `oracle` | leiab | ei leia, väärtus peab olema täpselt sama |
    | loendamine masinate kaupa | ei sobi | sobib |

??? note "Tabel 9.7. Väljade tüübid monitooringus"
    | Tüüp | Näide | Mida võimaldab |
    |---|---|---|
    | `text` | `message` | otsing sõna järgi |
    | `keyword` | `host.keyword`, `ident.keyword` | täpne filter, loendamine, sorteerimine |
    | `date` | `@timestamp` | ajavahemik, ajagraafik |
    | `long`, `double` | kestus, baitide arv | vahemik `> 200`, keskmine, summa |
    | `ip` | `client.ip` | võrgu päring `10.0.0.0/8` |
    | `boolean` | `success` | filter tõene või väär |
    | `geo_point` | asukoht IP järgi | kaart |

Täielik loend on dokumentatsioonis [Supported field types](https://docs.opensearch.org/latest/field-types/supported-field-types/index/).

Dünaamilisel kaardistusel on kaks ohtu. Esiteks otsustab tüübi esimene dokument. Kui esimeses dokumendis on väli `pid` sõnena `"1532"`, saab see tüübiks `text`, ja vahemiku päring `pid > 1000` enam ei tööta. Tüüpi olemasolevas indeksis muuta ei saa, tuleb teha uus indeks.

Teiseks võib väljade arv kasvada kontrollimatult. Kui rakendus paneb väljanimesse kasutaja ID või päringu aadressi, tekib iga uue väärtusega uus väli. Seda nimetatakse **kaardistuse plahvatuseks** (mapping explosion, [Mapping explosion](https://www.elastic.co/docs/troubleshoot/elasticsearch/mapping-explosion)). Iga väli võtab klastri mälus ruumi ja kogu klastri olek tuleb iga muudatusega sõlmede vahel uuesti jagada. Vaikimisi on indeksis lubatud kuni 1000 välja ([Mapping limit settings](https://www.elastic.co/docs/reference/elasticsearch/index-settings/mapping-limit)).

### Indeksimall, alias ja data stream

Iga päev tekib uus indeks ja kaardistust ei taha iga kord käsitsi anda. **Indeksimall** (index template) ütleb: kui luuakse indeks, mille nimi vastab mustrile, kasuta neid seadeid ja väljade tüüpe ([Index templates](https://docs.opensearch.org/latest/im-plugin/index-templates/)).

```json
PUT _index_template/logid
{
  "index_patterns": ["logid-*"],
  "template": {
    "settings": { "number_of_shards": 1, "number_of_replicas": 0 },
    "mappings": {
      "properties": {
        "@timestamp": { "type": "date" },
        "host":       { "type": "keyword" },
        "ident":      { "type": "keyword" },
        "pid":        { "type": "long" },
        "message":    { "type": "text" }
      }
    }
  }
}
```

Selle malliga oleks `host` kohe `keyword` ja `pid` number. Väljad `number_of_shards` ja `number_of_replicas` ütlevad, mitmeks tükiks indeks jagatakse ja mitu koopiat tehakse. Neid vaatad [teise päeva osas](#teine-paev).

**Alias** on nimi, mis näitab ühele või mitmele indeksile ([Index alias](https://docs.opensearch.org/latest/im-plugin/index-alias/)). Rakendus kirjutab nimele `logid-praegu` ja ei pea teadma tänast kuupäeva. Öösel suunatakse alias uuele indeksile ja rakendus seda ei märka.

**Data stream** peidab ajapõhised indeksid, malli ja aliase ühe nime taha ([Data streams](https://docs.opensearch.org/latest/im-plugin/data-streams/)). Kirjutad nimele `logs-nginx` ja andmebaas teeb ise uue sisemise indeksi, kui vana saab täis või vanaks. Elasticsearchis on data stream uute logide jaoks soovitatud viis ([Data streams](https://www.elastic.co/docs/manage-data/data-store/data-streams)). Praktikumis kasutad lihtsamat kuju: Fluent Bit kirjutab otse päevaindeksisse.

Loki sildid ja OpenSearchi `keyword` väljad on sarnased: väärtusi on vähe ja nende järgi rühmitatakse. Erinevus on see, et OpenSearchis on registris ka kogu tekst.

??? info "Vaata juurde: What is Elasticsearch?"
    Sarja video [What is Elasticsearch?](https://www.youtube.com/watch?v=IdLWRYn3C1k) (11 min) selgitab dokumente, indekseid ja REST API päringuid. Video keskel lisatakse ilmaandmete indeksisse dokumente, muudetakse ja kustutatakse neid ning otsitakse sõna `rainy`.

??? question "Kontrolli ennast"
    Soovid teada, mitu kirjet tuli igast masinast. Kumba välja kasutad, `host` või `host.keyword`?

    ??? success "Vastus"
        `host.keyword`. Loendamine vajab tervikväärtust. Välja `host` sõnad võivad olla tükeldatud, näiteks `mtalvik-alma-2` jaguneks sõnadeks `mtalvik`, `alma` ja `2`.

??? question "Kontrolli ennast"
    Logides on kestus väljas `duration`. Esimene dokument saatis selle kujul `"230ms"`. Mis tüübi annab dünaamiline kaardistus ja mis juhtub päringuga `duration > 200`?

    ??? success "Vastus"
        Väli saab tüübiks `text` ja `keyword`, sest väärtus on sõne. Vahemiku päring ei tööta numbrina. Lahendus on indeksimall, kus `duration` on `long`, ja saatja peab saatma arvu ilma ühikuta. Olemasolevat indeksit tuleb uuesti indekseerida.

??? question "Kontrolli ennast"
    Miks on logide indeks ühe päeva kaupa, mitte üks suur indeks?

    ??? success "Vastus"
        Vana päeva saab kustutada terve indeksina, viia odavamale kettale ja varundada, sest sinna enam ei kirjutata. Ühest suurest indeksist peaks vanu dokumente ükshaaval kustutama.

## 6. Päringud

OpenSearch Dashboardsi menüüs **Discover** kirjutatakse päring keeles **DQL** (Dashboards Query Language, [DQL](https://docs.opensearch.org/latest/dashboards/dql/)). Päring on väli, koolon ja väärtus:

??? note "Tabel 9.8. DQL-päringud"
    | Päring | Tähendus |
    |---|---|
    | `oracle` | sõna `oracle` mis tahes väljas |
    | `ident:sshd` | väljas `ident` on `sshd` |
    | `message:"Invalid user"` | väljas `message` on need kaks sõna järjest |
    | `ident:sshd and message:"Invalid user"` | mõlemad tingimused |
    | `ident:sshd and not host:proxmox3` | `sshd`, aga mitte `proxmox3` |

Esimene rida on see, mida Lokis ei saa: väljanime pole vaja ja otsitakse kõigist väljadest.

Sama päringu saab teha API kaudu. Aadress `_search` tagastab dokumendid, `_count` ainult arvu:

```bash
curl -s 'localhost:9200/logid-*/_count?q=oracle'
curl -s 'localhost:9200/logid-*/_search?q=ident:n09test&pretty'
```

Arvude jaoks on **agregatsioon** ([Terms aggregation](https://docs.opensearch.org/latest/aggregations/bucket/terms/)). Agregatsioon `terms` jagab leitud dokumendid välja väärtuste järgi rühmadesse ja loeb igas rühmas dokumendid kokku. See on sama mis N8 päring `sum by (host) (count_over_time(…))`:

```json
{
  "size": 0,
  "query": { "match_phrase": { "message": "Invalid user" } },
  "aggs": { "masinad": { "terms": { "field": "host.keyword" } } }
}
```

Vastuses on iga masina kohta `key` ja `doc_count`, näiteks `{"key": "proxmox2", "doc_count": 20}`. Kümne katse kohta on 20 kirjet, sest fraas leiab ka read `Connection closed by invalid user …`. `"size": 0` tähendab, et dokumente endid ei tagastata, ainult arvud.

??? info "Vaata juurde: Discover, KQL, ES|QL"
    Sarja video [Elasticsearch Data Exploration](https://www.youtube.com/watch?v=CEA_kpi-2cQ) (11 min) näitab Kibana menüüd **Discover**, päringukeeli KQL, Query DSL ja ES&#124;QL, agregatsioone ja töölaudu. OpenSearch Dashboardsi **Discover** on sama ülesehitusega ja DQL on sama süntaksiga mis KQL.

??? question "Kontrolli ennast"
    Kirjuta DQL-päring, mis näitab `proxmox3` kirjeid, kus on sõna `error`.

    ??? success "Vastus"
        `host:proxmox3 and error`. Teine osa otsib sõna kõigist väljadest. Kui tahad ainult teksti, kirjuta `host:proxmox3 and message:error`.

## 7. Kibana ja OpenSearch Dashboards monitooringus

Kibana ei ole ainult töölaudade tööriist nagu Grafana. See on kogu Elastic Stacki veebiliides: logide otsing, graafikud, alarmid, turvarakendus ja masinõpe on Kibana sees eraldi rakendustena. OpenSearch Dashboards on 2021. aasta Kibana haru ja teeb enamasti sama, osa rakendusi on pluginatena.

- **Discover** on koht, kus logidega igapäevaselt töötatakse ([Discover](https://www.elastic.co/docs/explore-analyze/discover)). Päringu saab salvestada nimega ja jagada. Tabelisse saab valida veerud, näiteks `host`, `ident` ja `message`. Kahtlase kirje juures näitab **View surrounding documents** sellele eelnenud ja järgnenud kirjeid. Tulemused saab alla laadida CSV-failina.
- **Visualiseerimine** teeb väljadest graafiku ([Lens](https://www.elastic.co/docs/explore-analyze/visualize/lens), [Visualize](https://docs.opensearch.org/latest/dashboards/visualize/viz-index/)). Monitooringus on tavalised ajagraafik vigade arvust, kümme kõige sagedasemat IP-aadressi ja soojuskaart vigadest masina ja tunni kaupa. Kibanas on tööriist **Lens**, OpenSearch Dashboardsis **Visualize**.
- **Töölaud** (dashboard) koondab mitu graafikut ühele lehele. Graafikul klõpsates lisatakse filter kogu töölauale.
- **Alarmid** käivitavad päringu korrapäraselt ja saadavad teate, kui tulemus ületab piiri. Kibanas on need **Rules** ([Alerts](https://www.elastic.co/docs/explore-analyze/alerts-cases/alerts)), OpenSearchis plugin **Alerting** ([Alerting](https://docs.opensearch.org/latest/observing-your-data/alerting/index/)). Teade võib minna e-kirja, Slacki, Teamsi või veebikonksu kaudu. Vana Elasticu alarmide tööriist Watcher on asendatud.
- **Anomaaliate tuvastamine** õpib ajarea tavalise kuju ja märgib kõrvalekalded, näiteks masina, mis käitub teistest erinevalt, või veakoodi, mida varem pole olnud. Elasticus on see tasulise tellimuse osa ([Subscriptions](https://www.elastic.co/subscriptions)), OpenSearchis Apache 2.0 plugin ([Anomaly detection](https://docs.opensearch.org/latest/observing-your-data/ad/index/)). Algul tasub anomaaliaid vaadata graafikul ja alles siis, kui mudelit usaldad, teha neist alarm, sest valehäireid on palju.
- **Stack Monitoring** näitab klastri enda olekut: sõlmed, mälu, ketas, indeksid ja Logstashi läbilaskevõime. Seirel on samuti vaja seiret.

N12 Wazuh kasutab sama komplekti. Wazuhi indekseerija on OpenSearchi haru ja Wazuhi veebiliides on OpenSearch Dashboardsi plugin ([Wazuh components](https://documentation.wazuh.com/current/getting-started/components/index.html)). Mida täna Discoveris teed, teed N12-s Wazuhi turvasündmustega.

??? question "Kontrolli ennast"
    Soovid teadet, kui viie minuti jooksul on üle 20 kirje `Invalid user`. Mis rakendust OpenSearch Dashboardsis kasutad?

    ??? success "Vastus"
        Alerting. Monitor käivitab päringu `message:"Invalid user"` iga minut viimase viie minuti kohta ja trigger võrdleb tulemust arvuga 20. Praktikumi lisaülesanne 1 teeb sama.

## 8. Elasticsearch ja OpenSearch täna

Kuna mõlemad tulevad samast koodist, on komponendid ja mõisted samad. Erinevused on tekkinud pärast 2021. aastat.

??? note "Tabel 9.9. Komponendid kõrvuti"
    | Roll | Elastic Stack | OpenSearch |
    |---|---|---|
    | otsing ja hoidmine | Elasticsearch | OpenSearch |
    | veebiliides | Kibana | OpenSearch Dashboards |
    | töötlemise toru | Logstash | Data Prepper, Logstash töötab ka |
    | agendid | Beats, Elastic Agent | Fluent Bit, OpenTelemetry Collector |
    | turvalisus | Elasticu turvamoodul, osa tasuline | Security plugin, Apache 2.0 |
    | jäljed | Elastic APM | Trace Analytics |
    | anomaaliad | Machine Learning, tasuline | Anomaly Detection plugin |

**Turvalisus.** Elasticsearchis on kasutajad, rollid ja krüpteerimine tasuta, kuid näiteks SAML-iga sisselogimine ja auditilogi on tasulistes tellimustes. OpenSearchi **Security plugin** teeb rollid, dokumendi ja välja tasemel õigused ning auditilogi Apache 2.0 litsentsiga ([Security](https://docs.opensearch.org/latest/security/)). Praktikumis on turvamoodul välja lülitatud, töökohas nii ei tehta.

**Pilv.** Amazon OpenSearch Service on AWS-i hallatud OpenSearch ([Amazon OpenSearch Service](https://aws.amazon.com/opensearch-service/)). See kasutab AWS-i kasutajaid ja võtmeid, saab CloudWatchi logid otse vastu võtta ja klastri saab teha mitmesse saadavustsooni. Elasticu enda pilveteenus Elastic Cloud töötab AWS-is, Google Cloudis ja Azure'is. Hallatud OpenSearchi pakuvad ka Aiven ja Logz.io.

**Vektorotsing.** Mõlemad oskavad otsida ka tähenduse järgi, mitte ainult sõna järgi. Elasticsearchis lisatakse indeksisse väli `semantic_text` ja otsing kasutab nii sõnaregistrit kui ka mudelit ([semantic_text](https://www.elastic.co/docs/reference/elasticsearch/mapping-reference/semantic-text)). OpenSearchis registreeritakse oma mudel ja kasutatakse neuraalset otsingut ([Vector search](https://docs.opensearch.org/latest/vector-search/)). Amazon Bedrocki teadmusbaasid kasutavad vaikimisi OpenSearch Serverlessi. Kuidas sõnaotsing ja tähendusotsing erinevad, on [teise päeva osas](#teine-paev).

**Hind.** Logide hoidmise eest makstakse kolmel viisil.

??? note "Tabel 9.10. Hinnamudelid"
    | Mudel | Näide | Millest arve tuleb |
    |---|---|---|
    | iga vastu võetud gigabaidi eest | Splunk Cloud, Datadog Logs | logide maht, seepärast logitakse vähem |
    | masinate eest | Amazon OpenSearch Service, oma klaster | mälu, protsessor ja ketas, maht ei loe |
    | tellimuse taseme järgi | Elastic Cloud | valitud suurus ja lisavõimalused |

Hinnad on [Amazon OpenSearch Service pricing](https://aws.amazon.com/opensearch-service/pricing/) ja [Elastic pricing](https://www.elastic.co/pricing) lehtedel. Kogukulu arvutamisel jäetakse sageli välja kolm kulu. Esiteks mälu: Elasticsearch ja OpenSearch kasutavad seda palju ja suure mäluga masin maksab rohkem kui ketas. Teiseks inimeste aeg: oma klaster on tasuta tarkvara, kuid seda peab keegi uuendama ja parandama. Kolmandaks andmeedastus: AWS-is maksab andmete liikumine saadavustsoonide vahel, mitme tsooniga klastris on see märgatav.

**Litsents.** Elasticsearchil on valida AGPL, SSPL või Elastic License. OpenSearch on Apache 2.0 all. Ettevõtte sisemises kasutuses sobivad kõik. Kui ettevõte müüb otsingut teenusena, on Apache 2.0 kõige lihtsam.

??? note "Tabel 9.11. Kumba valida"
    | Olukord | Valik |
    |---|---|
    | keskkond on AWS-is, hallatud klaster | Amazon OpenSearch Service |
    | tähendusotsing Bedrockiga, ilma klastrit haldamata | OpenSearch Serverless |
    | vaja on tootja tuge ööpäev läbi ja Elastic APM-i | Elastic Cloud või tasuline Elasticsearch |
    | andmed ei tohi riigist või majast lahkuda, oma klaster | OpenSearch või Elasticsearch oma masinates |
    | turvalogid Wazuhiga | OpenSearch, sest Wazuh põhineb sellel |

??? question "Kontrolli ennast"
    Ettevõte hoiab kõik teenused AWS-is ja ei taha klastri masinaid ise hallata. Logide maht kasvab. Mida soovitad ja millele tuleb arvestuses tähelepanu pöörata?

    ??? success "Vastus"
        Amazon OpenSearch Service. Arve tuleb masinate mälust, protsessorist ja kettast, mitte logide mahust. Arvesta mitme saadavustsooni ja varukoopiate hinda ning seda, et vanemad logid tuleb viia odavamale kettale või kustutada.

## 9. Loki ja OpenSearch

Mõlemad hoiavad logisid ja mõlemas saab otsida, loendada ja teha alarme. Valik sõltub sellest, kuidas otsitakse ja kui palju logisid on.

<figure markdown="span">
  ![Vasakul Loki: register ainult siltidest, vähe mälu ja ketast, päring peab algama sildiga, sobib palju logisid ja otsing masina või programmi järgi. Paremal OpenSearch ja Elasticsearch: register igast sõnast, kiire otsing mis tahes sõna järgi ja loendamine väljade järgi, aga rohkem mälu ja ketast, sobib turvalogide ja analüüsi jaoks.](../images/n09_vordlus.png){ width="760" }
  <figcaption>Joonis 9.7. Loki ja täistekstiotsingu tugevused (Talvik, 2026).</figcaption>
</figure>

??? note "Tabel 9.12. Loki ja OpenSearch"
    | | Loki | OpenSearch |
    |---|---|---|
    | register | ainult sildid | iga sõna ja iga väli |
    | otsing sõna järgi | loeb valitud voo teksti läbi | vaatab registrist |
    | ketas | väike, tekst pakitud | register lisab mitu korda rohkem |
    | mälu | sadu megabaite | JVM, praktikumis 512 MB ainult heapile |
    | päringukeel | LogQL | DQL, Query DSL, SQL |
    | veebiliides | Grafana | OpenSearch Dashboards |
    | sobib | palju logisid, otsing masina ja programmi järgi | turvalogid, otsing sõna või IP järgi, analüüs |

Grafana Cloudi Loki on sama logide mahu juures mitu korda odavam kui täistekstiregistriga teenus, sest tekst on pakitud ja registris on ainult sildid. Hinnaks on aeglasem otsing sõna järgi.

OpenSearch töötab Java virtuaalmasinas. Mälu, mida Java tohib andmete jaoks kasutada, on **heap** ja see määratakse käivitamisel. Praktikumis on heap 512 MB, tootmises antakse sellele pool masina mälust ([Installing OpenSearch](https://docs.opensearch.org/latest/install-and-configure/install-opensearch/index/)). Seepärast peatad praktikumis enne teenused, mida täna vaja pole.

??? question "Kontrolli ennast"
    Ettevõttes on 500 serverit ja logid on vaja alles hoida 90 päeva. Enamik otsinguid on kujul „näita teenuse X vigu masinas Y“. Kumb sobib paremini?

    ??? success "Vastus"
        Loki. Otsing algab masinast ja teenusest, mis on sildid, ja Loki vajab sama hulga logide jaoks vähem ketast ja mälu. Kui sama ettevõte uurib turvaintsidente IP-aadressi järgi, kasutatakse sageli OpenSearchi või Elasticsearchi.

??? info "Loe juurde: OpenSearch ja Elasticsearch"
    OpenSearchi dokumentatsiooni sissejuhatus [Intro to OpenSearch](https://docs.opensearch.org/latest/getting-started/intro/) selgitab dokumenti, indeksit, kildu (shard) ja klastrit joonistega. Praktikumis on üks sõlm ja üks kild, suures keskkonnas jagatakse indeks mitme masina vahel.

    Sarja video [Nodes, Clusters & Shards](https://www.youtube.com/watch?v=sAySPSyL2qE) (11 min) selgitab sõlmi, kilde ja koopiaid raamatukogu näitel: sõlm on raamatukoguhoidja, kild on tema riiulid ja koopia on samade riiulite teine eksemplar teise raamatukoguhoidja juures.

    OpenSearchi kood on GitHubis organisatsioonis [opensearch-project](https://github.com/opensearch-project). Kubernetesesse paigaldatakse OpenSearch Helmi pakettidega repositooriumist [helm-charts](https://github.com/opensearch-project/helm-charts), praktikumis teeb sama töö Docker Compose. AWS-i blogipostitus [Amazon OpenSearch Service 101](https://aws.amazon.com/blogs/big-data/amazon-opensearch-service-101-create-your-first-search-application-with-opensearch/) näitab otsingurakendust AWS-i hallatud OpenSearchi peal ja OpenSearchi õpetus [Power up your Python apps with OpenSearch](https://opensearch.org/blog/power-up-your-python-apps-with-opensearch-a-complete-tutorial/) Pythoni klienti.

    OpenSearchi KKK [OpenSearch FAQ](https://opensearch.org/faq/) vastab küsimustele, kuidas OpenSearch Elasticsearchist erineb ja kas Elasticsearchi kliendid sellega töötavad.

    Elasticu ajaloost ja litsentsidest räägib Elasticu enda blogi [Elasticsearch is open source, again](https://www.elastic.co/blog/elasticsearch-is-open-source-again). Võrdle seda Amazoni postitusega [Stepping up for a truly open source Elasticsearch](https://aws.amazon.com/blogs/opensource/stepping-up-for-a-truly-open-source-elasticsearch/): mõlemad kirjeldavad sama sündmust oma vaatest.

??? abstract "Kokkuvõte"
    | Mõiste | Inglise keeles | Tähendus |
    |---|---|---|
    | andmekeskne seire | | andmed kogutakse ühte kohta, küsimused tekivad hiljem |
    | täistekstiotsing | full-text search | otsing mis tahes sõna järgi |
    | pöördregister | inverted index | iga sõna kohta loend kirjetest |
    | analüsaator | analyzer | tükeldab teksti sõnadeks, teeb tähed väikeseks |
    | dokument | document | üks kirje JSON-kujul |
    | indeks | index | dokumentide kogum, praktikumis üks päevas |
    | kaardistus | mapping | väljade ja nende tüüpide kirjeldus |
    | `text` ja `keyword` | | sõnadeks tükeldatud otsinguväli ja terviklik väärtus |
    | indeksimall | index template | seaded ja väljad igale uuele indeksile |
    | alias, data stream | | üks nimi, mille taga on mitu indeksit |
    | ECS | Elastic Common Schema | ühtsed väljanimed, näiteks `host.name` |
    | DQL | Dashboards Query Language | Discoveri päringukeel |
    | agregatsioon | aggregation | dokumentide loendamine rühmade kaupa |
    | Fluent Bit | | agent, mis võtab logid vastu ja saadab OpenSearchi |

    Põhimõtted:

    - Zabbix vastab ette seadistatud küsimustele, logide andmebaas jooksvalt tekkivatele.
    - Täistekstiotsing on kiire, sest iga sõna on registris. Hinnaks on ketas ja mälu.
    - Elasticsearch ja OpenSearch on sama koodi kaks haru. Valiku määravad litsents, pilv, tugi ja hind, mitte otsingu põhimõte.
    - Väljade tüübid tuleb tootmises ette määrata indeksimalliga, sest esimene dokument ei tohi neid otsustada.
    - Kogumise tööriist valitakse keskkonna järgi: Beats ja Elastic Agent Elastic Stackis, Fluent Bit ja OpenTelemetry Collector mujal.

    Praktikumis vastad nendele küsimustele:

    1. Mille poolest erineb OpenSearchi register Loki registrist?
    2. Miks saab OpenSearchis otsida sõna, näiteks `oracle`, ilma et teaksid masinat või programmi?
    3. Mis vahe on väljadel `host` ja `host.keyword`?
    4. Mitu ebaõnnestunud katset näitab fail `logid/n9-agg.txt` kummagi masina kohta?


## Teine päev: Elasticsearch, Logstash ja klaster { #teine-paev }

Eile töötas OpenSearch ühes masinas ühe sõlmena ja klastri olek oli `yellow`. Täna paned kolme masinasse Elasticsearchi, logid tulevad sisse Logstashi kaudu ja kolm sõlme moodustavad klastri. Loengus vaatame, miks täistekstiotsing on kiire ja kuidas klaster andmed sõlmede vahel jagab.

??? abstract "Õpiväljundid"
    Pärast loengut ja praktikumi oskad:

    1. selgitada, miks pöördregister on suure logimahu korral kiirem kui teksti läbilugemine ja kuidas analüsaator ning BM25 tulemust mõjutavad;
    2. kirjeldada Elastic Stacki osi ja Logstashi toru `input → filter → output`;
    3. selgitada sõlme rolle, esmase tüki ja koopia paigutust ning klastri olekuid `green`, `yellow` ja `red`;
    4. põhjendada, miks klastris on vähemalt kolm master-kandidaati;
    5. seadistada `elasticsearch.yml` failis klastri nime, sõlme nime ja teiste sõlmede aadressid;
    6. kontrollida klastrit API kaudu: `_cluster/health`, `_cat/nodes`, `_cat/shards`.

## 10. Miks täistekstiotsing

Kümme aastat tagasi tekitas keskmise suurusega ettevõte umbes 10 GB logisid päevas. Mikroteenustega ettevõte tekitab täna 1–10 TB päevas. Logifaili saab läbi otsida käsuga `grep`, aga `grep` loeb faili algusest lõpuni. Kui ketas loeb 500 MB sekundis, võtab 1 TB läbilugemine üle poole tunni ja see aeg kulub iga otsingu peale uuesti.

Loki vähendab loetavat teksti siltidega. Päring `{host="proxmox2", app="sshd"}` valib ainult ühe voo ja loeb läbi selle teksti. Kui silti ei tea, näiteks otsid ainult IP-aadressi, loeb Loki kõigi voogude teksti. Loki jagab töö paljude protsesside vahel, kuid loetava teksti hulk ei vähene.

**Täistekstiotsing** pöörab töö ümber. Tekst loetakse läbi üks kord, salvestamise ajal, ja iga sõna kohta pannakse kirja, millistes dokumentides see on. Otsing loeb ainult seda loendit. Selle hinnaks on kettaruum ja mälu: register võtab sageli sama palju ruumi kui logid ise ja Elasticsearchi klaster vajab rohkem mälu kui Loki.

??? question "Kontrolli ennast"
    Sul on 2 TB logisid ja otsid kasutajanime `oracle`. Masinat ega programmi ei tea. Kumb süsteem loeb vähem andmeid?

    ??? success "Vastus"
        Elasticsearch. See vaatab pöördregistrist sõna `oracle` dokumentide loendit. Loki peab ilma sildita läbi lugema kogu teksti valitud ajavahemikus.

## 11. Pöördregister ja analüsaator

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

## 12. Relevants ja tekstiotsingu piirid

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

## 13. Elastic Stack ja Logstash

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

## 14. Klaster: sõlmed ja rollid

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

## 15. Tükid ja koopiad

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

## 16. Master'i valimine ja kvoorum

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

## 17. Tootmisklaster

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

## 18. Elasticsearch ja OpenSearch klastri vaates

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

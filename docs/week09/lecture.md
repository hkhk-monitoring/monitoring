---
tags:
  - Monitooring
  - OpenSearch
  - Loeng
---

# Loeng: logid täisotsinguga

N8-s läksid logid Lokisse ja otsing algas alati sildist: masin või programm. Täna lähevad samad logid OpenSearchi, mis teeb registri igast sõnast. Siis saab otsida kasutajanime või IP-aadressi ilma, et teaksid, mis masinas või programmis see on.

??? abstract "Õpiväljundid"
    Pärast loengut ja praktikumi oskad:

    1. selgitada, mis on pöördregister ja mille poolest see erineb Loki registrist;
    2. kirjeldada logi teekonda masinast OpenSearch Dashboardsi: rsyslog, Fluent Bit, OpenSearch;
    3. eristada OpenSearchis dokumenti, indeksit ja välja ning välja tüüpe `text` ja `keyword`;
    4. otsida logisid Discoveris DQL-päringuga ja API kaudu;
    5. lugeda logikirjeid kokku masinate kaupa agregatsiooniga.

## 1. Miks täisotsing

Lokis algab päring sildivalikuga, näiteks `{app="sshd"}`. Loki leiab registrist selle voo ja loeb läbi ainult selle teksti. See on kiire, kui tead, mis masinast või programmist otsid.

Tihti seda ei tea. Turvaintsidendi korral on teada ainult ründaja IP-aadress `192.168.125.40` ja küsimus on, kus see aadress logides üldse esineb: `sshd`, veebiserver, tulemüür või mõni muu programm. Lokis tuleb siis kirjutada päring `{job="syslog"} |= "192.168.125.40"`. Loki loeb läbi kõigi masinate kõigi programmide kogu teksti valitud ajavahemikus.

**Täistekstiotsing** (full-text search) tähendab, et andmebaas teab iga sõna kohta ette, millistes kirjetes see on. Otsing sõna `192.168.125.40` järgi ei loe teksti läbi, vaid vaatab registrist kirjete loendi.

??? question "Kontrolli ennast"
    Tead ainult kasutajanime `oracle`, keda keegi proovis sisse logida. Masinat ega programmi ei tea. Kas Lokis on otsing kiire?

    ??? success "Vastus"
        Ei ole. Sildivalik peab olema lai, näiteks `{job="syslog"}`, ja Loki loeb läbi kogu teksti. Täistekstiotsingus on sõna `oracle` registris ja kirjed leitakse kohe.

## 2. Pöördregister

Raamatu lõpus on aineregister: mõiste ja leheküljed, kus see esineb. Raamatut ei pea algusest lõpuni läbi lugema. **Pöördregister** (inverted index) on sama asi logikirjete jaoks: iga sõna kohta on loend kirjetest, kus see sõna on ([OpenSearch: Intro](https://docs.opensearch.org/latest/getting-started/intro/)).

Enne registrisse panemist tükeldab **analüsaator** (analyzer) teksti sõnadeks ja teeb tähed väikeseks ([Analyzers](https://docs.opensearch.org/latest/analyzers/)). Kirjest `Invalid user admin from 192.168.125.40` saavad sõnad `invalid`, `user`, `admin`, `from` ja `192.168.125.40`.

??? note "Tabel 9.1. Kolm kirjet ja nende pöördregister"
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
  <figcaption>Joonis 9.1. Kirje läheb analüsaatori kaudu registrisse ja päring loeb registrit (Talvik, 2026).</figcaption>
</figure>

Registril on hind. Iga sõna on registris ja register on sageli sama suur kui logid ise. Loki register on väike, sest selles on ainult sildid ([Loki overview](https://grafana.com/docs/loki/latest/get-started/overview/)). Praktikumis vaatad, kui palju kettaruumi võtavad samad logid OpenSearchis.

??? question "Kontrolli ennast"
    Mis sõnad tekivad analüsaatoril kirjest `Failed password for root from 10.0.0.5`?

    ??? success "Vastus"
        `failed`, `password`, `for`, `root`, `from`, `10.0.0.5`. Suured tähed muutuvad väikeseks, seega leiab päring `failed` ka kirje, kus oli `Failed`.

## 3. Elasticsearch ja OpenSearch

**Elasticsearch** ilmus 2010. aasta alguses ([Elasticsearch, the server](https://www.elastic.co/blog/elasticsearch-the-server)). See on otsingumootor, mille sees on Java teek Apache Lucene, mis teeb pöördregistri. Logide jaoks kasutati seda koos kahe teise programmiga ja komplekti nimi oli **ELK**:

- **Elasticsearch** hoiab ja otsib;
- **Logstash** võtab logid vastu ja töötleb neid;
- **Kibana** näitab logisid ja teeb graafikuid.

Jaanuaris 2021 muutis Elastic litsentsi: alates versioonist 7.11 ei olnud Elasticsearch ja Kibana enam Apache 2.0 litsentsiga, vaid SSPL ja Elastic License all ([Licensing change](https://www.elastic.co/blog/licensing-change)). Pilveteenuse pakkujad ei tohtinud neid enam vabalt teenusena müüa. Amazon teatas samal kuul, et jätkab viimast vaba versiooni ise ([Stepping up for a truly open source Elasticsearch](https://aws.amazon.com/blogs/opensource/stepping-up-for-a-truly-open-source-elasticsearch/)).

12. aprillil 2021 ilmus **OpenSearch**: Elasticsearchi 7.10.2 haru Apache 2.0 litsentsiga ([Introducing OpenSearch](https://aws.amazon.com/blogs/opensource/introducing-opensearch/)). Kibana harust sai **OpenSearch Dashboards**. Sama lugu oli Terraformi ja OpenTofuga: litsents muutus ja kogukond jätkas vana koodi oma nime all.

Septembris 2024 anti OpenSearch üle Linux Foundationi alla loodud OpenSearch Software Foundationile ([Linux Foundation, 2024](https://www.linuxfoundation.org/press/linux-foundation-announces-opensearch-software-foundation-to-foster-open-collaboration-in-search-and-analytics)). Augustis 2024 lisas Elastic Elasticsearchile uuesti avatud litsentsi AGPL ([Elasticsearch is open source, again](https://www.elastic.co/blog/elasticsearch-is-open-source-again)). Täna on kaks eraldi toodet, mis on sarnased, aga mitte enam ühesugused.

<figure markdown="span">
  ![Ülal Elasticsearchi ajajoon: 1999 Lucene, 2010 Elasticsearch, 2013 ELK, 2015 Beats ja AWS-i teenus, 2021 litsentsi muutus, 2024 AGPL, 2025 Elasticsearch 9. 2021. aastal hargneb OpenSearch: 2021 haru versioonist 7.10, 2024 Linux Foundationi sihtasutus, 2025 OpenSearch 3.](../images/n09_ajalugu.png){ width="760" }
  <figcaption>Joonis 9.2. Elasticsearch ja sellest 2021. aastal tehtud haru OpenSearch (Talvik, 2026).</figcaption>
</figure>

??? note "Tabel 9.2. Elastic ja OpenSearch"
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

## 4. Logi teekond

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

Joonis 9.3. Logi teekond masinast OpenSearch Dashboardsi (Talvik, 2026).

- **rsyslog** saadab kirje kujul RFC 5424, kus masina nimi ja programmi nimi on päises eraldi väljadena. N8 reegel jääb alles ja uus reegel failis `/etc/rsyslog.d/opensearch.conf` saadab samad kirjed pordile 601.
- **Fluent Bit** on väike agent, mis võtab logid vastu, teeb neist väljad ja saadab edasi ([What is Fluent Bit](https://docs.fluentbit.io/manual/about/what-is-fluent-bit)). Kirje päisest saavad väljad `host`, `ident`, `pid` ja tekstist väli `message` ([Syslog input](https://docs.fluentbit.io/manual/pipeline/inputs/syslog)).
- **OpenSearch** hoiab kirjeid ja teeb registri ([OpenSearch output](https://docs.fluentbit.io/manual/pipeline/outputs/opensearch)).
- **OpenSearch Dashboards** näitab kirjeid menüüs **Discover** ja teeb graafikuid.

Fluent Bit on kirjutatud C-s ja vajab mõnikümmend megabaiti mälu. See on Fluentd projekti osa, mis on CNCF-i lõpetanud projekt ([CNCF: Fluentd](https://www.cncf.io/projects/fluentd/)). ELK komplektis tegi sama tööd Logstash, mis töötab Javas ja vajab rohkem mälu. N8 Alloy oskab saata logisid Lokisse, Fluent Bit oskab saata nii Lokisse kui ka OpenSearchi.

??? note "Tabel 9.3. Logide agendid"
    | Agent | Kirjutatud | Kuhu saadab | Kus kasutati |
    |---|---|---|---|
    | Logstash | Java | Elasticsearch, OpenSearch jt | ELK |
    | Fluent Bit | C | OpenSearch, Loki, Elasticsearch, S3 jt | N9 |
    | Grafana Alloy | Go | Loki, Prometheus, Tempo | N8 |

??? info "Vaata juurde: Ingesting your data"
    Sarja video [Ingesting your data: Beats, Logstash, Agents, or Language Clients](https://www.youtube.com/watch?v=oIQ435iXdFs) (8 min) võrdleb andmete saatmise viise Elasticu komplektis: otse REST API-ga, programmeerimiskeele teegiga, Beatsi, Logstashi või Elastic Agentiga.

??? question "Kontrolli ennast"
    Fluent Bit ei tööta. Kas `proxmox2` logid lähevad kaduma?

    ??? success "Vastus"
        Ei lähe kohe. rsyslog hoiab saatmata kirjeid järjekorras ja saadab need, kui Fluent Bit uuesti vastab. Kirjed on ka `proxmox2` enda logis ja N8 Lokis.

## 5. Dokument, indeks ja väli

OpenSearchis on kirje **dokument**: JSON-objekt väljadega. Üks syslogi kirje on näiteks selline:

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
  <figcaption>Joonis 9.4. Syslogi kirjest saab dokument väljadega (Talvik, 2026).</figcaption>
</figure>

Dokumendid on **indeksis**. Indeks vastab andmebaasi tabelile. Fluent Bit teeb iga päeva jaoks uue indeksi: `logid-2026.12.17`, `logid-2026.12.18`. Vanad logid kustutatakse terve indeksi kaupa ja päring `logid-*` otsib kõigist korraga.

Iga välja kohta on teada tüüp. Kui tüüpi ette ei anta, paneb OpenSearch selle esimese dokumendi järgi ise. Seda nimetatakse **dünaamiliseks kaardistuseks** (dynamic mapping, [Mappings](https://docs.opensearch.org/latest/field-types/mappings/)). Tekstiväljast tehakse kaks välja:

- `host` on tüüpi `text`: analüsaator tükeldab selle sõnadeks ja seda kasutatakse otsingus;
- `host.keyword` on tüüpi `keyword`: väärtus on tervikuna, seda kasutatakse loendamisel ja sorteerimisel ([Keyword](https://docs.opensearch.org/latest/field-types/supported-field-types/keyword/)).

??? note "Tabel 9.4. text ja keyword"
    | | `message` (text) | `host.keyword` (keyword) |
    |---|---|---|
    | väärtus | `Invalid user oracle from …` | `proxmox2` |
    | registris | iga sõna eraldi | kogu väärtus ühe sõnana |
    | otsing `oracle` | leiab | ei leia, väärtus peab olema täpselt sama |
    | loendamine masinate kaupa | ei sobi | sobib |

Loki sildid ja OpenSearchi `keyword` väljad on sarnased: väärtusi on vähe ja nende järgi rühmitatakse. Erinevus on see, et OpenSearchis on registris ka kogu tekst.

??? info "Vaata juurde: What is Elasticsearch?"
    Sarja video [What is Elasticsearch?](https://www.youtube.com/watch?v=IdLWRYn3C1k) (11 min) selgitab dokumente, indekseid ja REST API päringuid. Video keskel lisatakse ilmaandmete indeksisse dokumente, muudetakse ja kustutatakse neid ning otsitakse sõna `rainy`.

??? question "Kontrolli ennast"
    Soovid teada, mitu kirjet tuli igast masinast. Kumba välja kasutad, `host` või `host.keyword`?

    ??? success "Vastus"
        `host.keyword`. Loendamine vajab tervikväärtust. Välja `host` sõnad võivad olla tükeldatud, näiteks `mtalvik-alma-2` jaguneks sõnadeks `mtalvik`, `alma` ja `2`.

## 6. Päringud

OpenSearch Dashboardsi menüüs **Discover** kirjutatakse päring keeles **DQL** (Dashboards Query Language, [DQL](https://docs.opensearch.org/latest/dashboards/dql/)). Päring on väli, koolon ja väärtus:

??? note "Tabel 9.5. DQL-päringud"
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

## 7. Loki ja OpenSearch

Mõlemad hoiavad logisid ja mõlemas saab otsida, loendada ja teha alarme. Valik sõltub sellest, kuidas otsitakse ja kui palju logisid on.

<figure markdown="span">
  ![Vasakul Loki: register ainult siltidest, vähe mälu ja ketast, päring peab algama sildiga, sobib palju logisid ja otsing masina või programmi järgi. Paremal OpenSearch ja Elasticsearch: register igast sõnast, kiire otsing mis tahes sõna järgi ja loendamine väljade järgi, aga rohkem mälu ja ketast, sobib turvalogide ja analüüsi jaoks.](../images/n09_vordlus.png){ width="760" }
  <figcaption>Joonis 9.5. Loki ja täistekstiotsingu tugevused (Talvik, 2026).</figcaption>
</figure>

??? note "Tabel 9.6. Loki ja OpenSearch"
    | | Loki | OpenSearch |
    |---|---|---|
    | register | ainult sildid | iga sõna ja iga väli |
    | otsing sõna järgi | loeb valitud voo teksti läbi | vaatab registrist |
    | ketas | väike, tekst pakitud | register lisab mitu korda rohkem |
    | mälu | sadu megabaite | JVM, praktikumis 512 MB ainult heapile |
    | päringukeel | LogQL | DQL, Query DSL, SQL |
    | veebiliides | Grafana | OpenSearch Dashboards |
    | sobib | palju logisid, otsing masina ja programmi järgi | turvalogid, otsing sõna või IP järgi, analüüs |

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
    | täistekstiotsing | full-text search | otsing mis tahes sõna järgi |
    | pöördregister | inverted index | iga sõna kohta loend kirjetest |
    | analüsaator | analyzer | tükeldab teksti sõnadeks, teeb tähed väikeseks |
    | dokument | document | üks kirje JSON-kujul |
    | indeks | index | dokumentide kogum, praktikumis üks päevas |
    | `text` ja `keyword` | | sõnadeks tükeldatud otsinguväli ja terviklik väärtus |
    | DQL | Dashboards Query Language | Discoveri päringukeel |
    | agregatsioon | aggregation | dokumentide loendamine rühmade kaupa |
    | Fluent Bit | | agent, mis võtab logid vastu ja saadab OpenSearchi |

    Praktikumis vastad nendele küsimustele:

    1. Mille poolest erineb OpenSearchi register Loki registrist?
    2. Miks saab OpenSearchis otsida sõna, näiteks `oracle`, ilma et teaksid masinat või programmi?
    3. Mis vahe on väljadel `host` ja `host.keyword`?
    4. Mitu ebaõnnestunud katset näitab fail `logid/n9-agg.txt` kummagi masina kohta?

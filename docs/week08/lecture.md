---
tags:
  - Monitooring
  - Loki
  - Loeng
---

# Loeng: logid sildi järgi

N1-s saatsid kõigi masinate logid keskserverisse ja otsisid neist `grep`-iga. N5–N7 olid mõõdikud: numbrid ajas. Täna ühendad need kaks: logid lähevad Lokisse ja neid otsitakse Grafanas siltide järgi, samamoodi nagu Prometheuse mõõdikuid.

??? abstract "Õpiväljundid"
    Pärast loengut ja praktikumi oskad:

    1. selgitada, miks logid kogutakse ühte kohta;
    2. eristada logikirje silte ja teksti;
    3. kirjeldada logi teekonda masinast Grafanasse: rsyslog, Alloy, Loki;
    4. kirjutada LogQL-päringu, mis valib logid sildi järgi ja filtreerib teksti;
    5. teha logidest graafiku, mis loeb kirjeid ajas.

## 1. Logid ühes kohas

Mõõdik ütleb, et midagi on valesti: protsessori kasutus on 100% või teenus ei vasta. Logi ütleb, mis juhtus: milline programm, millal ja mis veateatega. Rikke põhjust otsitakse tavaliselt logist.

Kui masinaid on kolm, saab logisid vaadata igas masinas eraldi `journalctl`-iga. Kui masinaid on kolmkümmend, ei ole see enam võimalik. Pealegi võib rikkis masin olla välja lülitatud ja siis pole selle logi kättesaadav. Seepärast saadetakse logid keskserverisse kohe, kui need tekivad.

N1 keskserver kirjutas iga masina iga programmi logi eraldi faili, näiteks `/var/log/remote/proxmox2/sshd.log`. Sealt otsimiseks pead teadma, mis kaustas ja failis kirje on. Loki hoiab sama infot andmebaasis ja otsing käib Grafanas ühe päringuga üle kõigi masinate.

<figure markdown="span">
  ![proxmox2 ja proxmox3 saadavad rsyslogiga kõik kirjed keskserverisse proxmox1 pordile 514. Keskserver kirjutab iga masina ja programmi logi eraldi faili kausta /var/log/remote ning otsida saab käsuga grep.](../images/n08_n1_keskserver.png){ width="760" }
  <figcaption>Joonis 8.1. N1 keskne logiserver: logid on failides ja otsing käib grep-iga (Talvik, 2026).</figcaption>
</figure>

??? question "Kontrolli ennast"
    Veebiserver ei vasta. Kas põhjuse leiad mõõdikust või logist?

    ??? success "Vastus"
        Mõõdik näitab, et server ei vasta ja millal see algas. Põhjus, näiteks vale seadistus või täis ketas, on kirjas logis. Tavaliselt vaadatakse mõlemat samal ajavahemikul.

## 2. Silt ja tekst

Igal logikirjel on aeg, tekst ja **sildid**. Silt ütleb, kust kirje tuli: `host="proxmox2"` on masin, `app="sshd"` on programm. Tekst on logirida ise, näiteks `Invalid user admin from 192.168.125.40`.

```text
aeg        host       app    tekst
10:02:11   proxmox2   sshd   Invalid user admin from 192.168.125.40
10:02:15   proxmox2   sshd   Invalid user test from 192.168.125.40
10:03:00   proxmox3   crond  (root) CMD (/usr/local/bin/varukoopia.sh)
```

**Loki** on logide andmebaas, mis teeb registri ainult siltidest. Teksti ei registreerita: otsingul valib Loki kõigepealt sildi järgi õiged kirjed ja loeb siis nende teksti läbi ([Loki overview](https://grafana.com/docs/loki/latest/get-started/overview/)). Seepärast on Loki väike ja kiire, kui otsing algab sildiga.

Sama siltide kombinatsiooniga kirjed on üks **voog** (stream). Kirjed `host="proxmox2", app="sshd"` on üks voog, `host="proxmox3", app="crond"` teine. See on sama mõte nagu Prometheuse seerial: iga erinev siltide kombinatsioon on eraldi voog.

<figure markdown="span">
  ![Ülal Loki: päring valib registrist siltide järgi õige voo ja loeb läbi ainult selle voo teksti, register on väike. All OpenSearch ja Elasticsearch: register tehakse igast sõnast, tekstiotsing on kiire, aga register vajab mitu korda rohkem mälu ja ketast.](../images/n08_register.png){ width="760" }
  <figcaption>Joonis 8.2. Loki teeb registri ainult siltidest, täistekstiotsing igast sõnast (Talvik, 2026).</figcaption>
</figure>

??? note "Tabel 8.1. Silt ja tekst"
    | | Silt | Tekst |
    |---|---|---|
    | näide | `host="proxmox2"`, `app="sshd"` | `Invalid user admin from 192.168.125.40` |
    | vastab küsimusele | kust kirje tuli | mis juhtus |
    | erinevaid väärtusi | vähe | iga rida on erinev |
    | Lokis | registris, otsing algab sellest | loetakse läbi pärast sildi järgi valimist |

Hea silt on selline, mille järgi otsid ja mille väärtusi on vähe: masin, programm, raskusaste. Kasutajanimi, IP-aadress või päringu number ei sobi sildiks, sest neid on tuhandeid ja igaüks teeks uue voo ([Label best practices](https://grafana.com/docs/loki/latest/get-started/labels/bp-labels/)). Need jäävad teksti ja neid otsitakse tekstist.

??? question "Kontrolli ennast"
    Logikirjel on masina nimi, programmi nimi, kasutajanimi ja raskusaste. Millised neist sobivad sildiks?

    ??? success "Vastus"
        Masina nimi, programmi nimi ja raskusaste: neid on vähe ja nende järgi otsitakse. Kasutajanimi jääb teksti.

## 3. Logi teekond

Praktikumis liigub logi masinast Grafanasse kolme programmi kaudu.

```mermaid
flowchart LR
  subgraph p23["proxmox2 ja proxmox3"]
    L["programm, näiteks sshd"] --> R["rsyslog"]
  end
  subgraph p1["proxmox1, Docker Compose"]
    A["Alloy :1514"] --> K["Loki :3100"]
    G["Grafana :3000"] -->|päring| K
  end
  R -->|"syslog, TCP 1514"| A
```

Joonis 8.3. Logi teekond masinast Grafanasse (Talvik, 2026).

- **rsyslog** on igas masinas olemas. N1-s saatis see logid keskserveri rsyslogile, nüüd saadab see logid lisaks Alloyle.
- **Grafana Alloy** on agent, mis võtab logid vastu, paneb neile sildid ja saadab need Lokisse ([Grafana Alloy](https://grafana.com/docs/alloy/latest/)). Sildid `host` ja `app` tulevad syslogi kirje päisest.
- **Loki** hoiab logisid ja vastab päringutele.
- **Grafana** näitab logisid menüüs **Explore** ja paneelidel samamoodi nagu N6 mõõdikuid.

Mõõdikud ja logid liiguvad eri suunas. Prometheus küsib mõõdikuid ise iga 15 sekundi järel. Logi saadab masin ise kohe, kui kirje tekib, samamoodi nagu N7 Telegraf.

<figure markdown="span">
  ![Vasakul küsib Prometheus mõõdikuid node_exporterilt aadressilt /metrics iga 15 sekundi järel. Paremal saadab rsyslog logikirje kohe Alloyle, mis saadab selle Lokisse. Kui proxmox1 ei vasta, hoiab rsyslog kirjeid järjekorras.](../images/n08_pull_push.png){ width="760" }
  <figcaption>Joonis 8.4. Mõõdikuid küsitakse, logid saadetakse (Talvik, 2026).</figcaption>
</figure>

Enne Alloyd saatis logid Lokisse agent nimega **Promtail**, mis oskas koguda ainult logisid. Promtaili tugi lõppes 2. märtsil 2026 ja uus arendus käib Alloys ([Promtail agent](https://grafana.com/docs/loki/latest/send-data/promtail/)). Vanemates juhendites ja töökohtadel võib Promtaili veel kohata.

??? note "Tabel 8.3. Promtail ja Alloy"
    | | Promtail | Alloy |
    |---|---|---|
    | logid | jah | jah |
    | mõõdikud | ei | jah |
    | jäljed | ei | jah |
    | seis | tugi lõppes 2. märtsil 2026 | arendatakse edasi |

Alloy ei ole ainult logide jaoks. Sama agent võtab vastu või küsib ise ka mõõdikuid ja jälgi ning saadab need edasi andmebaasidesse, näiteks logid Lokisse ja mõõdikud Prometheusesse.

<figure markdown="span">
  ![Vasakul rakendused ja andmebaasid, näiteks Linux, Kubernetes ja Kafka. Keskel Grafana Alloy, mis võtab telemeetria vastu või küsib seda ise. Paremal andmebaasid ja kogujad, kuhu Alloy andmed ja alarmireeglid edasi saadab](../images/n08_alloy.png)
  <figcaption>Joonis 8.5. Alloy on rakenduste ja andmebaaside vahel (<a href="https://grafana.com/docs/loki/latest/send-data/alloy/">Grafana Labs, 2026</a>).</figcaption>
</figure>

Suuremas keskkonnas töötab Alloy igas masinas ja loeb logifaile kohapeal. Praktikumis on üks Alloy `proxmox1`-s ja masinad saadavad logid sellele rsyslogiga, sest rsyslog on masinates juba olemas.

<figure markdown="span">
  ![Kahes masinas kirjutab rakendus logifaili, Alloy loeb faili ja saadab kirjed Lokisse. Loki salvestab logid tükkidena välisesse salvestusse, näiteks S3, ja Grafana näitab neid.](../images/n08_loki_arhitektuur.png){ width="620" }
  <figcaption>Joonis 8.6. Alloy igas masinas, Loki keskel ja Grafana logide vaatamiseks (<a href="https://devopscube.com/grafana-loki-architecture/">Vijayan, 2025</a>).</figcaption>
</figure>

??? info "Loe juurde: mis on Loki sees"
    Praktikumis töötab Loki ühe programmina. Selle sees on mitu osa, mida suures keskkonnas käivitatakse eraldi teenustena:

    - **distributor** võtab kirjed vastu ja kontrollib, et sildid ja ajatempel on korras;
    - **ingester** kogub kirjed tükkideks (chunk) ja kirjutab need kettale või objektisalvestusse;
    - **querier** täidab LogQL-päringu: loeb registrist, millistes tükkides õiged vood on, ja otsib tekstist;
    - **query frontend** jagab suure päringu väiksemateks osadeks;
    - **ruler** käivitab häirereeglite päringuid ja saadab häired Alertmanagerile.

    <figure markdown="span">
      ![Logid jõuavad distributorisse, mis saadab need ingesterisse. Ingester kirjutab registri ja tükid kettale. Päring tuleb query frontendi kaudu querierisse, mis loeb värsked kirjed ingesterist ja vanemad salvestusest. Ruler kontrollib reegleid.](../images/n08_loki_komponendid.png){ width="620" }
      <figcaption>Joonis 8.7. Loki osad ja kirje teekond nende vahel (<a href="https://devopscube.com/grafana-loki-architecture/">Vijayan, 2025</a>).</figcaption>
    </figure>

    Allikas: [Grafana Loki Architecture: A Comprehensive Guide](https://devopscube.com/grafana-loki-architecture/).

Logid saadetakse Lokisse, Loki neid ise ei küsi. See on saatmine (push) nagu N7 Telegrafi puhul.

## 4. LogQL

Lokis on päringukeel **LogQL**, mis on üles ehitatud PromQL-i sarnaselt ([LogQL](https://grafana.com/docs/loki/latest/query/)). Päring algab alati sildivalikuga loogelistes sulgudes:

```text
{app="sshd"}
```

See näitab kõiki `sshd` kirjeid kõigist masinatest. Teise sildi lisamisel jääb alles üks masin:

```text
{app="sshd", host="proxmox2"}
```

Sildivaliku järel tuleb **reafilter**, mis loeb teksti:

??? note "Tabel 8.2. Reafiltrid"
    | Filter | Tähendus | Näide |
    |---|---|---|
    | <code>&#124;=</code> | tekst sisaldab | <code>{app="sshd"} &#124;= "Invalid user"</code> |
    | `!=` | tekst ei sisalda | `{app="sshd"} != "Accepted"` |
    | <code>&#124;~</code> | tekst vastab regulaaravaldisele | <code>{app="sshd"} &#124;~ "Invalid user (admin&#124;root)"</code> |

Logidest saab teha ka graafiku. Funktsioon `count_over_time` loeb, mitu kirjet tuli igas ajavahemikus, ja `sum by (host)` liidab need masinate kaupa:

```text
sum by (host) (count_over_time({app="sshd"} |= "Invalid user" [5m]))
```

Tulemus on arv ajas, nagu Prometheuse mõõdik: mitu ebaõnnestunud sisselogimist tuli viimase 5 minuti jooksul igasse masinasse. Sellise päringu peale saab teha alarmi samamoodi nagu N6-s.

??? question "Kontrolli ennast"
    Kirjuta päring, mis näitab masina `proxmox3` kõik kirjed, kus on sõna `error`.

    ??? success "Vastus"
        `{host="proxmox3"} |= "error"`. Sildivalik on kohustuslik, ilma selleta Loki päringut ei tee.

??? info "Vaata juurde: Grafana veebiseminar Lokist"
    Grafana Labsi tasuta veebiseminar [Getting started with logging and Grafana Loki](https://grafana.com/go/webinar/getting-started-with-logging-and-grafana-loki/) on inglise keeles. Seal selgitatakse, mis on Loki ja kuidas see töötab, ning näidatakse, kuidas teha logidest mõõdikuid ja alarme.

??? info "Loe juurde: Alloy ja Loki Dockeri logidega"
    Sharon Shaji artikkel [Modern Logging with Grafana Alloy + Loki](https://dev.to/sharonkynu/modern-logging-with-grafana-alloy-loki-53ll) on inglise keeles. Seal kogub Alloy masina logifaile ja Dockeri konteinerite logisid, mitte syslogi kirjeid nagu praktikumis.

    Sruthi Ganeshi artikkel [A Simple Alloy + Loki + Grafana Logging Pipeline](https://medium.com/@sruthiganesh/a-simple-alloy-loki-grafana-logging-pipeline-6b35204d5d9f) on lühem. Seal loeb Alloy rakenduse logifaile ja võtab tekstist välja töö numbri, et selle järgi saaks Grafanas otsida.

    KodeKloudi leht [Processing Logs With Alloy Pipelines](https://notes.kodekloud.com/docs/Grafana-Loki/Grafana-Loki-on-Kubernetes/Processing-Logs-With-Alloy-Pipelines/page) näitab, kuidas Alloy võtab JSON-kujul logireast välja väljad, näiteks HTTP olekukoodi, ja teeb neist sildid. Seal on sama reegel mis loengu osas 2: sildiks sobib väli, millel on vähe väärtusi.

    Stack Harbori juhend [Ship Linux and Container Logs to Loki with Grafana Alloy](https://stackharbor.com/en/knowledge-base/grafana-alloy-loki-log-shipping/) on kõige põhjalikum. Seal paigaldatakse Alloy otse Linuxi masinasse ja see loeb logifaile, systemd journalit ja konteinerite väljundit. Lõpus on veaotsing ja selgitus, millal Loki ei ole õige valik.

    Windowsi masinate kohta loe ConSoli artiklit [Forwarding Windows Eventlogs to Loki with Alloy](https://omd.consol.de/blog/2025/02/27/forwarding-windows-eventlogs-to-loki-with-alloy/). Seal loeb Alloy Windowsi sündmuste logisid komponendiga `loki.source.windowsevent` ja saadab need Lokisse siltidega `job`, `instance` ja `channel`.

    Alex Umansky juhendis [How to collect system, service and kernel logs using Alloy, Loki and Grafana](https://dev.to/thebluedrara/how-to-collect-system-service-and-kernel-logs-using-alloy-loki-and-grafana-24fk) loeb Alloy igas masinas systemd journalit komponendiga `loki.source.journal`. Sildireeglid on samal kujul nagu praktikumis, ainult allikas on teine.

    MetricFire'i juhendis [How To Use Alloy and Hosted Graphite's Loki to Store and Visualize Logs](https://www.metricfire.com/blog/how-to-use-alloy-and-hosted-graphites-loki-to-store-and-visualize-logs/) paigaldatakse Alloy Ubuntusse paketina ja see loeb faile kaustast `/var/log`. Lõpus kogub Telegraf Alloy enda mõõdikuid.

??? info "Loe juurde: Loki ja täistekstiotsing"
    Loki ei tee tekstist registrit, seega otsing ilma heade siltideta loeb läbi palju andmeid. OpenSearch ja Elasticsearch teevad registri igast sõnast: otsing tekstist on kiire, aga andmebaas on mitu korda suurem ja vajab rohkem mälu. Loki valitakse siis, kui logisid on palju ja otsitakse peamiselt masina ja programmi järgi.

??? abstract "Kokkuvõte"
    | Mõiste | Inglise keeles | Tähendus |
    |---|---|---|
    | silt | label | kust kirje tuli, näiteks `host`, `app` |
    | voog | stream | sama siltidega kirjed |
    | Loki | | logide andmebaas, register ainult siltidest |
    | Alloy | | agent, mis võtab logid vastu ja saadab Lokisse |
    | LogQL | | Loki päringukeel |
    | sildivalik | stream selector | `{app="sshd"}` |
    | reafilter | line filter | <code>&#124;= "tekst"</code>, `!=`, <code>&#124;~</code> |
    | `count_over_time` | | mitu kirjet tuli ajavahemikus |

    Praktikumis vastad nendele küsimustele:

    1. Miks ei sobi kasutajanimi Lokis sildiks?
    2. Kumb osa päringust `{app="sshd"} |= "Invalid user"` kasutab registrit ja kumb loeb teksti?
    3. Kas Alloy küsib logisid masinatelt või saadavad masinad need ise?

---
tags:
  - Monitooring
  - Telegraf
  - InfluxDB
  - Loeng
---

# Loeng: agent saadab mõõdikud

N5-s ja N6-s käis Prometheus iga 15 sekundi järel node_exporteritelt mõõdikuid küsimas. Täna kogud sama mälunäidu teist teed pidi: masinas töötav Telegraf saadab mõõdikud ise InfluxDB andmebaasi. Mõõdik on sama, aga liikumise suund, andmete kuju ja päringukeel on teised.

??? abstract "Õpiväljundid"
    Pärast loengut ja praktikumi oskad:

    1. selgitada, mis vahe on küsimisel (pull) ja saatmisel (push) ning millal kumbagi kasutatakse;
    2. nimetada InfluxData komplekti osad ja selgitada, mis muutus versioonides 1, 2 ja 3;
    3. kirjeldada Telegrafi sisend- ja väljundpluginaid ning seadistada need konfiguratsioonifailis;
    4. lugeda InfluxDB reaprotokolli ja nimetada tabeli, siltide, väljade ja aja osa;
    5. küsida InfluxDB-st andmeid SQL-iga ja määrata andmebaasile säilitusaja;
    6. lisada InfluxDB Grafanasse teise andmeallikana ja võrrelda sama mõõdikut kahest allikast;
    7. selgitada, kuidas kummaski mudelis märgatakse, et masin on andmete saatmise lõpetanud.

## 1. Küsimine ja saatmine

Prometheuse mudelis alustab ühendust keskserver. Prometheus teab target'ite loendit ja küsib igalt neist kindla intervalliga `/metrics` lehte. Seda nimetatakse **küsimiseks** (pull). Jälgitav masin ei pea teadma, kus Prometheus asub, ta ainult avaldab mõõdikud pordil 9100.

Telegrafi mudelis alustab ühendust jälgitav masin. Telegraf kogub mõõdikud masinas ja saadab need ise andmebaasi aadressile. Seda nimetatakse **saatmiseks** (push). Keskserver ei pea teadma masinate loendit: iga masin, kellel on aadress ja õigus, saab andmeid kirjutada.

<figure markdown="span">
  ![Ülemine rida: Prometheus proxmox1-s küsib iga 15 sekundi järel node_exporterilt proxmox2-s pordil 9100, nool keskserverist masina poole. Alumine rida: Telegraf proxmox2-s saadab iga 15 sekundi järel mõõdikud InfluxDB-le proxmox1-s pordil 8181, nool masinast keskserveri poole, päringus on token](../images/n07_kaks_teed.svg)
  <figcaption>Joonis 7.1. Sama mõõdik kahte teed pidi (Talvik, 2026).</figcaption>
</figure>

Mõlemad mudelid on töökohtades kasutusel. Küsimine sobib, kui masinad on keskserverile kättesaadavad ja nende loend on teada. Saatmine sobib, kui masin on tulemüüri või NAT-i taga, kui see töötab ainult lühikest aega (näiteks ühekordne skript) või kui keskserver asub pilves ja masinad kontoris.

??? note "Tabel 7.1. Kaks mudelit kõrvuti"
    | | Küsimine (Prometheus) | Saatmine (Telegraf ja InfluxDB) |
    |---|---|---|
    | Kes alustab ühendust | keskserver | jälgitav masin |
    | Kus on masinate loend | `prometheus.yml` failis | loendit ei ole, masin kirjutab ise |
    | Kus on intervall | keskserveri seadetes | iga masina agendi seadetes |
    | Mis näitab, et masin ei vasta | mõõdik `up` on 0 | uusi andmeid ei tule |
    | Tulemüüris lahti | port masinas (9100) | port keskserveris (8181) |
    | Õigus | keskserver võib küsida igaüht | masin vajab tokenit |

??? question "Kontrolli ennast"
    Kontori masinad on NAT-i taga ja keskserver on pilves. Kumb mudel töötab ilma lisaseadistuseta?

    ??? success "Vastus"
        Saatmine. Masin saab ise ühenduse pilve luua, aga pilves olev Prometheus ei pääse NAT-i taga olevate masinate pordile 9100.

## 2. InfluxData komplekt

### 2.1 Miks eraldi aegrea andmebaas

Tootmisliinil on kakssada temperatuuriandurit ja igaüks saadab väärtuse iga sekund. Päevas teeb see umbes 17 miljonit mõõtmist. Iga mõõtmine on uus rida, vana väärtust keegi ei muuda. Küsimus ei ole „mis on praegune seis“, vaid „mis juhtus ajas“.

Relatsiooniline andmebaas nagu PostgreSQL on tehtud tehingute jaoks: tellimus lisatakse, muudetakse ja kustutatakse. Sellise voo all muutub see aeglaseks. **Aegrea andmebaas** on tehtud olukorraks, kus andmeid peamiselt lisatakse ja küsitakse ajavahemiku kaupa.

??? note "Tabel 7.2. Relatsiooniline ja aegrea andmebaas"
    | | PostgreSQL, MySQL | Aegrea andmebaas (InfluxDB, Prometheus) |
    |---|---|---|
    | mida hoiab | praegust seisu | sündmusi ajas |
    | kirjutamine | muudetakse ja kustutatakse | peamiselt lisatakse |
    | tüüpiline küsimus | „Mis on konto saldo?“ | „Mis oli keskmine temperatuur eile öösel?“ |
    | maht | sajad kirjed sekundis | miljonid kirjed sekundis |
    | vanad andmed | jäävad alles | kustuvad säilitusaja järel või tihendatakse |

### 2.2 TICK: neli programmi

2012. aastal töötas Paul Dix San Franciscos monitooringuettevõttes, mille kliendid tahtsid hoida miljoneid mõõtmisi. PostgreSQL ja MySQL ei jõudnud sellega toime. 2013. aastal ilmus **InfluxDB**, nimi tuleb ingliskeelsest sõnast *influx*, sissevool. Ettevõte sai hiljem nimeks InfluxData.

Andmebaasist üksi ei piisanud ja selle ümber tekkis neljast programmist komplekt **TICK** ([TICK stack](https://www.influxdata.com/time-series-platform/)):

- **T**elegraf kogub mõõdikud;
- **I**nfluxDB salvestab need, päringukeel on SQL-i sarnane InfluxQL;
- **C**hronograf on veebiliides graafikute jaoks;
- **K**apacitor töötleb andmeid ja saadab alarme.

Iga programm oli eraldi: oma seadistusfail, oma andmekaust, oma taaskäivitus. See on sama ülesehitus nagu Prometheuse komplektil, kus node_exporter, Prometheus, Grafana ja Alertmanager on eraldi programmid.

### 2.3 Kolm põlvkonda

Komplekt on muutunud kaks korda. Igal põlvkonnal on oma päringukeel, seega tuleb töökohas esimese asjana küsida, millise versiooniga on tegu.

<figure markdown="span">
  ![Kolm veergu. InfluxDB 1, 2013: Telegraf, InfluxDB 1 päringukeelega InfluxQL, Chronograf, Kapacitor, nimi TICK. InfluxDB 2, 2020: Telegraf ja üks programm InfluxDB 2, milles on andmebaas, veebiliides ja ajastatud ülesanded, päringukeel Flux. InfluxDB 3, 2025: Telegraf, InfluxDB 3 Core päringukeelega SQL ja InfluxQL, Grafana või Explorer, nimi TIG. Telegraf on kõigis kolmes sama](../images/n07_komplekt.svg)
  <figcaption>Joonis 7.2. InfluxData komplekt kolmes põlvkonnas (Talvik, 2026).</figcaption>
</figure>

??? note "Tabel 7.3. Põlvkonnad"
    | Põlvkond | Mis muutus | Päringukeel | Mootor |
    |---|---|---|---|
    | 1.x (2013) | neli eraldi programmi | InfluxQL | TSM |
    | 2.x (2020) | Chronograf ja Kapacitor tõsteti andmebaasi sisse, üks programm koos veebiliidesega | Flux ja InfluxQL | TSM |
    | 3.x (2025) | mootor kirjutati Rustis uuesti | SQL ja InfluxQL, Fluxi ei toeta | Apache Arrow ja Parquet |

**InfluxDB 2** tõi uue päringukeele **Flux**. See on funktsionaalne keel, kus andmed liiguvad läbi torude: `from(bucket: "seire") |> range(start: -1h) |> filter(...)`. Flux oli võimas, aga keeruline õppida ja teised tööriistad seda ei kasutanud. InfluxDB 3 Fluxi ei toeta, seega tuleb 2.x päringud migreerimisel SQL-i ümber kirjutada.

**InfluxDB 3** on uus mootor. Vanem mootor TSM hoidis iga siltide kombinatsiooni (seeria) kohta kirjet mälus ja seepärast oli seeriate arv range piirang. InfluxDB 3 hoiab andmeid **Apache Parqueti** failides veergude kaupa. Kui päring küsib ainult protsessori kasutust viimase tunni jooksul, loeb mootor ainult seda veergu, mitte terveid ridu. Veergude kaupa salvestatud andmed pakivad ka paremini kokku ja need võivad olla S3-sarnases objektihoidlas.

Telegraf on kõigis kolmes põlvkonnas sama ja kirjutab sama reaprotokolli nagu 2013. aastal. Chronografi asemel on InfluxDB 3 veebiliides **Explorer**. Kapacitori ülesanded tõsteti 2.x-s ajastatud ülesanneteks (tasks) ja 3.x-s **Processing Engine**'iks. Avatud lähtekoodiga versioon on **InfluxDB 3 Core** (2025), tasuline versioon on Enterprise. Versioonid 1.x ja 2.x saavad ainult parandusi, uued paigaldused tehakse 3.x peale.

**Processing Engine** käivitab Pythoni koodi andmebaasi sees ([Processing Engine](https://docs.influxdata.com/influxdb3/core/plugins/)). Kood on plugin ja selle käivitab **trigger**: andmete kirjutamine, ajakava või HTTP-päring. Nii saab andmeid tihendada (downsampling), saata teate välisele teenusele, leida ebatavalisi väärtusi või lisada andmetele infot teisest API-st, ilma et andmed liiguksid eraldi süsteemi. Valmis pluginad on InfluxData [pluginate kogus](https://github.com/influxdata/influxdb3_plugins) ja Exploreris.

Töökohtades kasutatakse InfluxDB kõrval sageli Grafanat. Seda komplekti nimetatakse **TIG**: Telegraf, InfluxDB, Grafana. Praktikumis teed just selle.

??? question "Kontrolli ennast"
    Leiad internetist InfluxDB juhendi, kus päring algab `from(bucket: ...)`. Kas see päring töötab praktikumi InfluxDB-s?

    ??? success "Vastus"
        Ei. See on Flux, InfluxDB 2 päringukeel. InfluxDB 3 kasutab SQL-i ja InfluxQL-i. Juhendi otsimisel vaata, millise versiooni kohta see on.

??? info "Loe juurde"
    - [InfluxData](https://www.influxdata.com/) ja [allalaadimised](https://www.influxdata.com/downloads/): kõigi komplekti osade praegused versioonid.
    - [Dokumentatsioon](https://docs.influxdata.com/): vali lehe ülaosas õige toode ja versioon, InfluxDB 3 Core.
    - [InfluxDB University](https://www.influxdata.com/university/) ja [üritused](https://www.influxdata.com/events/): tasuta kursused ja veebiseminarid, näiteks „Time Series Basics“ (aegrea andmete põhitõed) ja „Intro to the InfluxDB 3 Processing Engine“.

### 2.4 Kus InfluxDB-d kasutatakse

Prometheus ja InfluxDB ei ole konkurendid, need sobivad eri olukordadesse. Kubernetese klaster, kus iga teenus avaldab `/metrics` lehe, on Prometheuse tüüpiline koht. Tootmisliin, kus andurid saadavad andmeid MQTT kaudu (kerge sõnumiprotokoll), on InfluxDB tüüpiline koht: andurid saadavad MQTT brokerisse, Telegraf loeb sealt ja kirjutab InfluxDB-sse. Paljudes ettevõtetes on mõlemad kasutusel. Kui eesmärk on ainult serverite ja võrguseadmete seire, sobib tavaliselt paremini Prometheus. InfluxDB ei sobi ka andmetele, mis ei ole mõõdikud, näiteks dokumentidele, kasutajaprofiilidele või sõnumitele ([When not to use InfluxDB](https://www.stackhero.io/en-CA/services/InfluxDB/documentations/Introduction/When-not-to-use-InfluxDB)).

??? note "Tabel 7.4. Prometheus ja InfluxDB"
    | | Prometheus | InfluxDB ja Telegraf |
    |---|---|---|
    | mudel | server küsib | agent saadab |
    | tugev koht | Kubernetes, `/metrics`, PromQL | andurid, MQTT, pikk säilitusaeg |
    | agent | node_exporter ja teised exporterid | Telegraf |
    | pikk ajalugu | lisatööriistad Thanos, Mimir | andmebaas ise, objektihoidla |
    | graafikud | Grafana | Grafana või Explorer |
    | alarmid | Alertmanager | Grafana Alerting või Processing Engine |

InfluxDB-d kasutatakse võrgu- ja taristu seires, tööstuses andurite andmete hoidmiseks, energia- ja akusalvestussüsteemides ning satelliitide telemeetrias. DB-Enginesi edetabelis on InfluxDB aegrea andmebaaside seas pikalt olnud esikohal.

??? info "Näide: LeoLabs"
    LeoLabs jälgib madalal Maa orbiidil üle 25 000 objekti, aktiivsetest satelliitidest kosmoseprügini, ja hoiatab kokkupõrgete eest. Andmed tulevad radaritest Austraalias, Alaskal, Uus-Meremaal ja Hawaiil, kus kohapeal töötajaid ei ole. Radarite olukorda näeb ainult telemeetriast.

    Võrgus on 2000–3000 operatsioonisüsteemiga seadet ja tuhandeid riistvarakomponente. Andmeid hoitakse kolm aastat täies resolutsioonis, et uurida riistvara rikkeid ja võrrelda radari käitumist aastaaegade kaupa. Mõõdikuid kogub Telegraf, mille seadistusfailid loob ja paigaldab Ansible. Andmed on objektihoidlas, mis teeb kolme aasta ajaloo hoidmise odavaks.

    Kuju on sama, mille praktikumis väiksemana kokku paned: seadmed, Telegraf, InfluxDB, alarmid ja graafikud.

## 3. Telegraf

**Telegraf** on InfluxData agent, mis kogub, töötleb ja saadab mõõdikuid ([Telegraf](https://docs.influxdata.com/telegraf/v1/)). Selles on üle 300 plugina. **Sisendplugin** (input) kogub andmeid, näiteks `cpu`, `mem`, `disk`, aga ka `nginx`, `postgresql` või `snmp`. **Väljundplugin** (output) saadab andmed edasi, näiteks InfluxDB-sse, Kafkasse või faili. Üks Telegraf võib korraga lugeda mitmest allikast ja saata mitmesse kohta.

Seadistus on TOML-vormingus failis `/etc/telegraf/telegraf.conf`. Iga plugin on oma plokis kahekordsetes nurksulgudes:

```toml
[agent]
  interval = "15s"

[[inputs.mem]]

[[outputs.influxdb_v3]]
  urls = ["${INFLUX_URL}"]
  token = "${INFLUX_TOKEN}"
  database = "seire"
```

Kiri `${INFLUX_TOKEN}` tähendab keskkonnamuutujat. RPM-paketi teenus loeb muutujad failist `/etc/default/telegraf` ([Environment variables](https://docs.influxdata.com/telegraf/v1/configuration/environment-variables/)). Nii on `telegraf.conf` igas masinas sama ja võib olla repositooriumis, token on ainult masinas.

Iga mõõdik saab automaatselt sildi `host` masina hostinimega. Prometheuses tuli masina nimi target'i aadressist (`instance="192.168.x.x:9100"`), Telegrafis tuleb see masinast endast.

??? question "Kontrolli ennast"
    Mitu Telegrafi seadistusfaili on vaja kahe masina jaoks, mis saadavad samasse andmebaasi?

    ??? success "Vastus"
        Üks. Masina nimi tuleb automaatselt sildist `host` ja token keskkonnamuutujast. Sama fail läheb mõlemasse masinasse.

## 4. Reaprotokoll

Telegraf saadab mõõdikud InfluxDB-le tekstina. Selle teksti vorming on **reaprotokoll** (line protocol) ja iga rida on üks mõõtmine ([Line protocol](https://docs.influxdata.com/influxdb3/core/reference/line-protocol/)):

```text
mem,host=proxmox2 available=1470000000i,used_percent=41.2 1764500000000000000
```

<figure markdown="span">
  ![Reaprotokolli rida jagatud neljaks osaks: tabel mem, sildid host=proxmox2, väljad available=1470000000i ja used_percent=41.2, aeg nanosekundites 1764500000000000000. Tabeli ja siltide vahel on koma, siltide ja väljade vahel tühik, väljade ja aja vahel tühik](../images/n07_reaprotokoll.svg)
  <figcaption>Joonis 7.3. Reaprotokolli osad (Talvik, 2026).</figcaption>
</figure>

??? note "Tabel 7.5. Reaprotokoll ja Prometheus"
    | Osa | Näide | Prometheuses |
    |---|---|---|
    | tabel (measurement) | `mem` | mõõdiku nime algus `node_memory_` |
    | sildid (tags) | `host=proxmox2` | sildid `{instance="…"}` |
    | väljad (fields) | `available=1470000000i` | iga väli on eraldi mõõdik, näiteks `node_memory_MemAvailable_bytes` |
    | aeg | nanosekundid alates 1970 | kogumise aeg millisekundites |

Prometheuses on igal mõõdikul üks väärtus. InfluxDB reas võib olla mitu välja, seega tuleb üks mälurida korraga koos kõigi mäluväärtustega. Täht `i` arvu lõpus tähendab täisarvu. Sildid on tekst, mille järgi otsitakse ja grupeeritakse, väljad on mõõdetud väärtused.

Iga erinev siltide kombinatsioon on üks **seeria**. `mem,host=proxmox2` ja `mem,host=proxmox3` on kaks seeriat. Seeriate arvu nimetatakse **kardinaalsuseks**. Kui sildiks panna midagi, millel on miljoneid väärtusi, näiteks kasutaja ID või IP-aadress, kasvab seeriate arv nii suureks, et andmebaas muutub aeglaseks. Reegel on sama mis Prometheuse siltide puhul: sildiks pane see, mille järgi otsid ja millel on vähe väärtusi, kõik muu on väli.

Reaprotokolli saab saata ka ilma Telegrafita, näiteks `curl`-iga. Praktikumis kirjutad ühe rea käsitsi ja vaatad, kuidas InfluxDB loob tabeli ise.

??? question "Kontrolli ennast"
    Kumb peaks olema silt ja kumb väli: masina nimi või protsessori kasutus protsentides?

    ??? success "Vastus"
        Masina nimi on silt, sest selle järgi otsitakse ja väärtusi on vähe. Protsessori kasutus on väli, sest see on mõõdetud arv ja muutub iga mõõtmisega.

## 5. InfluxDB 3 ja SQL

InfluxDB 3 Core töötab ühe protsessina ja on mõeldud värskete andmete jälgimiseks. Pikaajalise ajaloo analüüs, kõrge käideldavus ja lugemiskoopiad on tasulises Enterprise versioonis ([Get started with InfluxDB 3 Core](https://docs.influxdata.com/influxdb3/core/get-started/)). Andmed on andmebaasides, andmebaasis on tabelid. Tabel tekib esimese kirjutatud reaga ise, skeemi ei pea ette kirjeldama. Andmebaas vastab InfluxDB 2 mõistele *bucket* ja tabel vanemate versioonide mõistele *measurement*. Tabeli sildid ja aeg moodustavad selle primaarvõtme ning siltide veerge hiljem muuta ei saa. Seepärast tasub sildid enne esimest kirjutamist läbi mõelda.

Päringukeel on **SQL**, sama keel, mida kasutatakse relatsioonilistes andmebaasides ([SQL](https://docs.influxdata.com/influxdb3/core/query-data/sql/)). Iga tabeli veerg `time` on mõõtmise aeg, sildid ja väljad on tavalised veerud:

```sql
SELECT host, round(avg(used_percent), 1) AS kasutus
FROM mem
WHERE time > now() - INTERVAL '5 minutes'
GROUP BY host
```

??? note "Tabel 7.6. Sama küsimus PromQL-is ja SQL-is"
    | Küsimus | PromQL | SQL |
    |---|---|---|
    | saadaval mälu igas masinas | `node_memory_MemAvailable_bytes` | `SELECT host, available FROM mem WHERE time > now() - INTERVAL '1 minute'` |
    | keskmine viimase 5 minuti jooksul | `avg_over_time(...[5m])` | `avg(...)` koos `WHERE time > now() - INTERVAL '5 minutes'` |
    | masina viimane mõõtmine | `timestamp(up)` | `SELECT host, max(time) FROM mem GROUP BY host` |

**Säilitusaeg** (retention period) ütleb, kui kaua andmeid hoitakse. InfluxDB 3-s määratakse see andmebaasi loomisel (`--retention-period 30d`), vanemad andmed kustutatakse ise. Prometheuses on säilitusaeg serveri käivitusvõti `--storage.tsdb.retention.time`, vaikimisi 15 päeva. Pikaajalise ajaloo jaoks tehakse **tihendamist** (downsampling): sekunditäpsusega andmeid hoitakse lühikest aega, minuti- või tunnikeskmisi kaua.

InfluxDB 3 nõuab igal päringul **tokenit**. Esimene token on administraatori token, mis luuakse käsuga `influxdb3 create token --admin` ja mida näidatakse ainult üks kord ([Admin token](https://docs.influxdata.com/influxdb3/core/admin/tokens/admin/)). Seda kasutavad praktikumis Telegraf (kirjutamiseks), Grafana ja käsurida (lugemiseks). Kuni esimest tokenit pole, annab server selle igaühele, kes seda küsib. Seepärast avatakse port võrku alles pärast tokeni loomist või antakse serverile token failist juba käivitamisel.

??? question "Kontrolli ennast"
    Miks ei ole InfluxDB-s vaja teha `CREATE TABLE mem`?

    ??? success "Vastus"
        Tabel tekib esimese reaprotokolli reaga. Rea tabeli nimi, sildid ja väljad määravad veerud.

## 6. Grafana: kaks andmeallikat

Grafana ei kogu andmeid, ta küsib neid andmeallikatelt. Teine andmeallikas lisatakse samamoodi failiga nagu N6-s. Tüüp on `influxdb` ja päringukeel `SQL` ([InfluxDB data source](https://grafana.com/docs/grafana/latest/datasources/influxdb/configure/)). Grafana loeb tokeni keskkonnamuutujast, mis tuleb Compose'i failis kaustast `saladus/`. Grafana seadistusfailid ([Provisioning](https://grafana.com/docs/grafana/latest/administration/provisioning/)) lubavad kirjet `${INFLUX_TOKEN}`.

Grafana SQL-päringus asendab makro `$__timeFilter(time)` töölaua ajavahemiku:

```sql
SELECT time, available FROM mem
WHERE host = 'proxmox2' AND $__timeFilter(time)
ORDER BY time
```

Kui samale töölauale panna Prometheuse ja InfluxDB paneel sama masina mäluga, on jooned peaaegu kattuvad. Mõlemad loevad sama väärtust failist `/proc/meminfo`, aga eri ajahetkedel.

## 7. Kuidas märgata, et masin vaikib

Prometheus teab, keda ta peab küsima. Kui node_exporter ei vasta, saab Prometheus vea ja mõõdik `up` muutub nulliks. N6 reegel `MasinEiVasta` kasutas just seda.

Saatmise mudelis ei tea InfluxDB, et proxmox3 peaks andmeid saatma. Kui Telegraf peatub, ei tule uusi ridu ja viga ei teki kuskil. Selle märkamiseks kontrollitakse viimase mõõtmise aega: kui masina viimane rida on vanem kui näiteks 2 minutit, on midagi valesti. Grafana alarmis on selleks olek **No data**, mida saab seadistada teateks ([No data and error handling](https://grafana.com/docs/grafana/latest/alerting/fundamentals/alert-rule-evaluation/nodata-and-error-states/)).

??? question "Kontrolli ennast"
    InfluxDB-s on 50 masina andmed. Üks masin lülitati välja eile. Kuidas sa seda SQL-iga leiad?

    ??? success "Vastus"
        Päring `SELECT host, max(time) AS viimane FROM mem GROUP BY host ORDER BY viimane` näitab iga masina viimast mõõtmist. Väljalülitatud masina aeg on teistest palju vanem.

??? abstract "Kokkuvõte"
    | Mõiste | Lühidalt |
    |---|---|
    | küsimine (pull) | keskserver küsib masinalt, Prometheus |
    | saatmine (push) | masin saadab keskserverile, Telegraf |
    | sisend- ja väljundplugin | Telegrafi plokid `[[inputs.x]]` ja `[[outputs.x]]` |
    | reaprotokoll | `tabel,sildid väljad aeg` |
    | silt ja väli | silt on otsimiseks, väli on mõõdetud väärtus |
    | säilitusaeg | määratakse andmebaasi loomisel, vanemad andmed kustuvad |
    | vaikiv masin | pull: `up == 0`, push: viimane aeg on vana |

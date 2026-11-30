---
tags:
  - Monitooring
  - Telegraf
  - InfluxDB
  - Loeng
---

# Loeng: andurid saadavad andmed

N5-s ja N6-s küsis Prometheus iga 15 sekundi järel serveritelt mõõdikuid. Täna on andmed teistsugused: ilmajaamad, temperatuuriandurid ja muud seadmed, mis saadavad väärtusi ise. Selliste andmete jaoks on loodud eraldi andmebaasid ja nende tuntuim esindaja on InfluxDB.

??? abstract "Õpiväljundid"
    Pärast loengut ja praktikumi oskad:

    1. selgitada, mis on aegrea andmed ja miks neid ei hoita tavalises relatsioonilises andmebaasis;
    2. selgitada, mis vahe on küsimisel (pull) ja saatmisel (push) ning millal kumbagi kasutatakse;
    3. nimetada InfluxData komplekti osad ja selgitada, mis muutus versioonides 1, 2 ja 3;
    4. kirjeldada InfluxDB andmemudelit: andmebaas, tabel, silt, väli, seeria, aeg ja säilitusaeg;
    5. selgitada, kuidas andurid saadavad andmeid MQTT kaudu ja kuidas Telegraf need andmebaasi viib;
    6. teha SQL-päringuid ja leida seade, mis on saatmise lõpetanud.

## 1. Aegrea andmed

### 1.1 Mis on aegrida

Serveriruumi temperatuuriandur mõõdab temperatuuri iga 10 sekundi järel. Iga mõõtmine on arv koos ajaga: 21,4 °C kell 10:00:00, 21,5 °C kell 10:00:10 ja nii edasi. Tekstis on kümnendmärk koma, andmebaasis, koodis ja joonistel punkt (21.4). Vana väärtust keegi ei muuda, iga mõõtmine on uus rida. Sellist andmete jada nimetatakse **aegreaks** (time series).

Aegrea andmed on kõikjal: serverite mõõdikud, andurite näidud, elektriarvesti lugemid, börsihinnad, sõidukite GPS-asukohad. Neil on kolm ühist omadust: igal väärtusel on aeg, andmeid peamiselt lisatakse ja küsimus on tavaliselt „mis juhtus ajas“, mitte „mis on praegu“. Aegrida näidatakse enamasti joongraafikuna, kus horisontaalteljel on aeg.

### 1.2 Regulaarne ja ebaregulaarne aegrida

Aegridu on kahte liiki. **Regulaarses** aegreas tuleb väärtus kindla intervalliga: andur iga 10 sekundi järel, Prometheus iga 15 sekundi järel. **Ebaregulaarses** aegreas tuleb väärtus siis, kui midagi juhtub: kasutaja klõps, makse, ukse avamine, alarm.

<figure markdown="span">
  ![Ülemine ajatelg 10:00 kuni 10:02: oranžid punktid iga 10 sekundi järel ühtlaste vahedega, silt regulaarne, näiteks andur ja serveri mõõdik. Alumine ajatelg: hallid punktid ebaühtlaste vahedega, mõnes kohas tihedalt, mõnes kohas pikk paus, silt ebaregulaarne, näiteks ukse avamine ja tellimus](../images/n07_regulaarne.svg)
  <figcaption>Joonis 7.1. Regulaarne ja ebaregulaarne aegrida (Talvik, 2026).</figcaption>
</figure>

Vahe on oluline kahes kohas. Regulaarses aegreas on puuduv väärtus märk probleemist: kui andur peaks saatma iga 10 sekundi järel ja viimane väärtus on minut vana, on midagi valesti. Ebaregulaarses aegreas on paus tavaline ja sellest järeldust teha ei saa. Teiseks saab regulaarseid andmeid kokku pakkida ja keskmistada lihtsamalt, sest punktide vahe on teada.

### 1.3 Tavaline tabel ja aegrea tabel

Relatsioonilises andmebaasis nagu PostgreSQL või MySQL hoitakse praegust seisu. Kasutajate tabelis on iga kasutaja üks kord ja kui ta muudab e-posti aadressi, muudetakse sama rida. Aegrea tabelis on iga mõõtmine eraldi rida ja ridu tuleb pidevalt juurde.

<figure markdown="span">
  ![Vasakul relatsiooniline tabel kasutajad, veerud nimi, e-post, roll, kolm rida, iga kasutaja üks kord, rida muudetakse. Paremal aegrea tabel kliima, veerud aeg, masin, temperatuur, kuus rida, iga 10 sekundi järel uus rida, vanu ridu ei muudeta](../images/n07_tabelid.svg)
  <figcaption>Joonis 7.2. Relatsiooniline tabel hoiab seisu, aegrea tabel hoiab ajalugu (Talvik, 2026).</figcaption>
</figure>

Aegrea andmeid võib panna ka PostgreSQL-i, lisades veeru `aeg`. See töötab, kuni andmeid on vähe. Kakssada andurit, mis saadavad väärtuse iga sekund, annavad päevas umbes 17 miljonit rida. Relatsiooniline andmebaas uuendab iga uue rea järel indekseid ja mida suurem on tabel, seda aeglasemalt see kirjutab. **Aegrea andmebaas** (time series database, TSDB) hoiab andmeid aja järgi järjestatult ja kirjutamise kiirus jääb samaks ka siis, kui andmeid on palju.

<figure markdown="span">
  ![Graafik: horisontaalteljel andmebaasi maht, vertikaalteljel kirjutamise kiirus. Aegrea andmebaasi joon jääb samale kõrgusele, relatsioonilise andmebaasi joon langeb mahu kasvades](../images/n07_kiirus.svg)
  <figcaption>Joonis 7.3. Kirjutamise kiirus andmete kasvades, põhimõtteline joonis (Talvik, 2026).</figcaption>
</figure>

??? note "Tabel 7.1. Relatsiooniline ja aegrea andmebaas"
    | | PostgreSQL, MySQL | Aegrea andmebaas (InfluxDB, Prometheus) |
    |---|---|---|
    | mida hoiab | praegust seisu | sündmusi ajas |
    | kirjutamine | muudetakse ja kustutatakse | peamiselt lisatakse |
    | tüüpiline küsimus | „Mis on konto saldo?“ | „Mis oli keskmine temperatuur eile öösel?“ |
    | maht | sajad kirjed sekundis | sajad tuhanded kirjed sekundis |
    | vanad andmed | jäävad alles | kustuvad säilitusaja järel või keskmistatakse |

Prometheus, mida kasutasid N5-s ja N6-s, on samuti aegrea andmebaas. Erinevus on selles, kuidas andmed sinna jõuavad.

??? question "Kontrolli ennast"
    Kumb sobib aegrea andmebaasi: e-poe klientide aadressid või e-poe serveri vastuse aeg iga päringu kohta? Kas vastuse aeg on regulaarne või ebaregulaarne aegrida?

    ??? success "Vastus"
        Vastuse aeg. See on mõõtmine koos ajaga ja seda ei muudeta. Kliendi aadressi muudetakse, kui klient kolib, ja vana aadressi pole vaja hoida. See sobib relatsioonilisse andmebaasi. Vastuse aeg on ebaregulaarne aegrida, sest väärtus tuleb iga päringu kohta, mitte kindla intervalliga.

## 2. Küsimine ja saatmine

Prometheuse mudelis alustab ühendust keskserver. Prometheus teab target'ite loendit ja küsib igalt neist kindla intervalliga `/metrics` lehte. Seda nimetatakse **küsimiseks** (pull). Jälgitav masin ei pea teadma, kus Prometheus asub, ta ainult avaldab mõõdikud pordil 9100.

InfluxDB mudelis alustab ühendust seade. Andur või agent kogub väärtused ja saadab need ise andmebaasi aadressile. Seda nimetatakse **saatmiseks** (push). Keskserver ei pea teadma seadmete loendit: iga seade, kellel on aadress ja õigus, saab andmeid kirjutada.

<figure markdown="span">
  ![Ülemine rida: Prometheus proxmox1-s küsib iga 15 sekundi järel node_exporterilt proxmox2-s pordil 9100, nool keskserverist masina poole. Alumine rida: Telegraf proxmox2-s saadab iga 15 sekundi järel mõõdikud InfluxDB-le proxmox1-s pordil 8181, nool masinast keskserveri poole, päringus on token](../images/n07_kaks_teed.svg)
  <figcaption>Joonis 7.4. Sama mõõdik kahte teed pidi (Talvik, 2026).</figcaption>
</figure>

Küsimine sobib, kui masinad on keskserverile kättesaadavad ja nende loend on teada, näiteks serveriruumis. Saatmine sobib, kui seade on tulemüüri või NAT-i taga, töötab ainult aeg-ajalt (aku säästmiseks ärkav andur, ühekordne skript) või kui keskserver asub pilves ja seadmed tehases. Ebaregulaarsed andmed, näiteks ukse avamine, tulevad alati saatmise teel, sest keegi ei tea ette, millal neid küsida.

??? note "Tabel 7.2. Kaks mudelit kõrvuti"
    | | Küsimine (Prometheus) | Saatmine (InfluxDB) |
    |---|---|---|
    | kes alustab ühendust | keskserver | seade |
    | kus on seadmete loend | `prometheus.yml` failis | loendit ei ole, seade kirjutab ise |
    | kus on intervall | keskserveri seadetes | iga seadme seadetes |
    | mis näitab, et seade ei vasta | mõõdik `up` on 0 | uusi andmeid ei tule |
    | tulemüüris lahti | port seadmes (9100) | port keskserveris (8181 või 1883) |
    | õigus | keskserver võib küsida igaüht | seade vajab tokenit või parooli |

??? question "Kontrolli ennast"
    Tehase andurid on NAT-i taga ja keskserver on pilves. Kumb mudel töötab ilma lisaseadistuseta?

    ??? success "Vastus"
        Saatmine. Andur saab ise ühenduse pilve luua, aga pilves olev server ei pääse NAT-i taga olevate seadmete juurde.

## 3. InfluxData komplekt

### 3.1 TICK: neli programmi

Paul Dix töötas 2012. aastal San Franciscos monitooringuettevõttes, mille kliendid tahtsid hoida miljoneid mõõtmisi. PostgreSQL ja MySQL ei jõudnud sellega toime. 2013. aastal ilmus **InfluxDB**, nimi tuleb ingliskeelsest sõnast *influx*, sissevool. Ettevõte sai hiljem nimeks InfluxData.

Andmebaasist üksi ei piisanud ja selle ümber tekkis neljast programmist komplekt **TICK** ([TICK stack](https://www.influxdata.com/time-series-platform/)):

- <strong>T</strong>elegraf kogub mõõdikud, see on Go keeles kirjutatud üks programm ilma lisasõltuvusteta;
- <strong>I</strong>nfluxDB salvestab need, päringukeel on SQL-i sarnane InfluxQL;
- <strong>C</strong>hronograf on veebiliides graafikute jaoks;
- <strong>K</strong>apacitor töötleb andmeid voona ja saadab alarme.

Iga programm oli eraldi: oma seadistusfail, oma andmekaust, oma taaskäivitus. See on sama ülesehitus nagu Prometheuse komplektil, kus node_exporter, Prometheus, Grafana ja Alertmanager on eraldi programmid.

Aegrea andmebaasi ümber on alati kaks rühma programme. Ühed toodavad andmeid: agendid ja seadmed. Teised kasutavad andmeid: graafikud, alarmid, analüüs. Andmebaas on nende vahel.

<figure markdown="span">
  ![Vasakul andmete tootjad: Telegraf, andurid MQTT kaudu, skriptid ja rakendused HTTP API kaudu. Keskel InfluxDB. Paremal andmete kasutajad: Grafana, Explorer, alarmid, Pythoni analüüs](../images/n07_ookosusteem.svg)
  <figcaption>Joonis 7.5. Andmete tootjad ja kasutajad (Talvik, 2026).</figcaption>
</figure>

### 3.2 Kolm põlvkonda

Komplekt on muutunud kaks korda. Igal põlvkonnal on oma päringukeel, seega tuleb töökohas ja juhendeid otsides esimese asjana küsida, millise versiooniga on tegu.

<figure markdown="span">
  ![Kolm veergu. InfluxDB 1, 2013: Telegraf, InfluxDB 1 päringukeelega InfluxQL, Chronograf, Kapacitor, nimi TICK. InfluxDB 2, 2020: Telegraf ja üks programm InfluxDB 2, milles on andmebaas, veebiliides ja ajastatud ülesanded, päringukeel Flux. InfluxDB 3, 2025: Telegraf, InfluxDB 3 Core päringukeelega SQL ja InfluxQL, Grafana või Explorer, Processing Engine. Telegraf on kõigis kolmes sama](../images/n07_komplekt.svg)
  <figcaption>Joonis 7.6. InfluxData komplekt kolmes põlvkonnas (Talvik, 2026).</figcaption>
</figure>

??? note "Tabel 7.3. Põlvkonnad"
    | Põlvkond | Mis muutus | Päringukeel | Mootor |
    |---|---|---|---|
    | 1.x (2013) | neli eraldi programmi | InfluxQL | TSM |
    | 2.x (2020) | Chronograf ja Kapacitor tõsteti andmebaasi sisse, üks programm koos veebiliidesega | Flux ja InfluxQL | TSM |
    | 3.x (2025) | mootor kirjutati Rustis uuesti | SQL ja InfluxQL, Fluxi ei toeta | Apache Arrow ja Parquet |

**InfluxDB 2** tõi uue päringukeele **Flux**. See on funktsionaalne keel, kus andmed liiguvad läbi torude: `from(bucket: "seire") |> range(start: -1h) |> filter(...)`. Flux oli võimas, aga keeruline õppida ja teised tööriistad seda ei kasutanud. InfluxDB 3 Fluxi ei toeta. Suur osa internetis olevatest juhenditest on kirjutatud InfluxDB 2 kohta ja nende päringud praktikumis ei tööta.

**InfluxDB 3** on uus mootor. Vanem mootor TSM hoidis iga seeria kohta kirjet mälus ja seepärast oli seeriate arv range piirang. InfluxDB 3 hoiab andmeid **Apache Parqueti** failides veergude kaupa. Kui päring küsib ainult temperatuuri viimase tunni jooksul, loeb mootor ainult seda veergu, mitte terveid ridu. Veergude kaupa salvestatud andmed pakivad ka paremini kokku ja need võivad olla S3-sarnases objektihoidlas.

Telegraf on kõigis kolmes põlvkonnas sama ja kirjutab sama reaprotokolli nagu 2013. aastal. Chronografi asemel on InfluxDB 3 veebiliides **Explorer**. Kapacitori ülesanded tõsteti 2.x-s ajastatud ülesanneteks (tasks) ja 3.x-s **Processing Engine**'iks. Avatud lähtekoodiga versioon on **InfluxDB 3 Core** (2025), mis on mõeldud värskete andmete jälgimiseks. Tasuline Enterprise lisab pikaajalise ajaloo analüüsi, kõrge käideldavuse ja lugemiskoopiad ([Get started with InfluxDB 3 Core](https://docs.influxdata.com/influxdb3/core/get-started/)).

**Processing Engine** käivitab Pythoni koodi andmebaasi sees ([Processing Engine](https://docs.influxdata.com/influxdb3/core/plugins/)). Kood on plugin ja selle käivitab **trigger**: andmete kirjutamine, ajakava või HTTP-päring. Nii saab andmeid keskmistada, saata teate välisele teenusele, leida ebatavalisi väärtusi või lisada andmetele infot teisest API-st. Valmis pluginad on InfluxData [pluginate kogus](https://github.com/influxdata/influxdb3_plugins) ja Exploreris.

Töökohtades kasutatakse InfluxDB kõrval sageli Grafanat. Seda komplekti nimetatakse **TIG**: Telegraf, InfluxDB, Grafana. Praktikumis teed just selle.

??? question "Kontrolli ennast"
    Leiad internetist InfluxDB juhendi, kus päring algab `from(bucket: ...)`. Kas see päring töötab praktikumi InfluxDB-s?

    ??? success "Vastus"
        Ei. See on Flux, InfluxDB 2 päringukeel. InfluxDB 3 kasutab SQL-i ja InfluxQL-i. Juhendi otsimisel vaata, millise versiooni kohta see on.

??? info "Loe juurde"
    - [InfluxData](https://www.influxdata.com/) ja [allalaadimised](https://www.influxdata.com/downloads/): kõigi komplekti osade praegused versioonid.
    - [Dokumentatsioon](https://docs.influxdata.com/): vali lehe ülaosas õige toode ja versioon, InfluxDB 3 Core.
    - [InfluxDB University](https://www.influxdata.com/university/) ja [üritused](https://www.influxdata.com/events/): tasuta kursused ja veebiseminarid, näiteks „Time Series Basics“ (aegrea andmete põhitõed) ja „Intro to the InfluxDB 3 Processing Engine“.

## 4. Andmemudel

### 4.1 Server, andmebaas, tabel

Üks InfluxDB server võib hoida mitut **andmebaasi**. Igas andmebaasis on **tabelid** ja iga tabel hoiab ühte liiki andmeid, näiteks ilmajaamade vaatlusi. Praktikumis on kaks andmebaasi: `seire` tegelike andmete jaoks ja `naidis` InfluxData näidisandmete jaoks.

<figure markdown="span">
  ![InfluxDB server proxmox1-s. Sellest kaks haru: andmebaas seire säilitusajaga 30 päeva, milles tabelid ilm, kliima ja katse; andmebaas naidis ilma säilitusajata, milles tabelid home ja weather](../images/n07_andmemudel.svg)
  <figcaption>Joonis 7.7. Server, andmebaasid ja tabelid praktikumis (Talvik, 2026).</figcaption>
</figure>

Tabelit ei pea ette looma, see tekib esimese kirjutatud reaga. Andmebaas vastab InfluxDB 2 mõistele *bucket* ja tabel vanemate versioonide mõistele *measurement*. Kui loed vanemat juhendit, on see sõnastik vajalik.

### 4.2 Silt, väli ja aeg

Tabelis on kolme liiki veerge. **Aeg** (`time`) on mõõtmise hetk. **Silt** (tag) ütleb, mida mõõdeti: millise jaama, seadme või ruumi kohta. **Väli** (field) on mõõdetud väärtus: temperatuur, niiskus, kiirus.

<figure markdown="span">
  ![Tabel ilm neljas veerus: time, jaam, temperatuur, niiskus. Veerg jaam on märgitud sildiks, selle väärtused Tallinn-Harku, Tartu-Tõravere, Pärnu on sildi väärtused. Veerud temperatuur ja niiskus on märgitud väljadeks. Sildid ja aeg koos on tabeli primaarvõti](../images/n07_tabel.svg)
  <figcaption>Joonis 7.8. Tabeli ilm veerud: aeg, silt ja väljad (Talvik, 2026).</figcaption>
</figure>

Siltide järgi otsitakse ja grupeeritakse (`WHERE jaam = 'Tallinn-Harku'`, `GROUP BY jaam`). Väljadega arvutatakse (`avg(temperatuur)`). Sildid ja aeg moodustavad koos tabeli **primaarvõtme**: sama jaama ja sama ajaga rida on üks ja uus kirjutamine asendab selle. Siltide veerge hiljem muuta ei saa, seega tasub need enne esimest kirjutamist läbi mõelda.

InfluxDB dokumentatsioonis ja juhendites kasutatakse nende osade kohta täpsemaid nimesid:

??? note "Tabel 7.4. Andmemudeli mõisted"
    | Mõiste | Tähendus | Näide tabelist `ilm` |
    |---|---|---|
    | sildi võti (tag key) | sildi veeru nimi | `jaam` |
    | sildi väärtus (tag value) | sildi väärtus reas | `Tallinn-Harku` |
    | siltide kogum (tag set) | kõik ühe rea sildid koos | `jaam=Tallinn-Harku` |
    | välja võti (field key) | välja veeru nimi | `temperatuur` |
    | välja väärtus (field value) | mõõdetud arv, tekst või tõeväärtus | `0.8` |
    | väljade kogum (field set) | kõik ühe rea väljad koos | `temperatuur=0.8,niiskus=96.7` |
    | aeg (timestamp) | mõõtmise hetk, Unixi aeg nanosekundites | `1796057730000000000` |
    | punkt (point) | üks rida: tabel, siltide kogum, väljade kogum ja aeg | üks vaatlus ühest jaamast |
    | seeria (series) | kõik punktid sama tabeli ja sama siltide kogumiga | kõik Tallinn-Harku vaatlused |

### 4.3 Seeria on graafikul üks joon

**Seeria** on kõik punktid, millel on sama tabel ja sama siltide kogum. Graafikul on iga seeria üks joon. Tabelis `kliima` on kaks seeriat, `masin=proxmox2` ja `masin=proxmox3`, ja temperatuuri graafikul on kaks joont.

<figure markdown="span">
  ![Graafik kliima temperatuur ajas. Kaks joont: sinine masin=proxmox2 kõigub 21 ja 23 kraadi vahel, oranž masin=proxmox3 kõigub 22 ja 24 kraadi vahel. Paremal legend: iga siltide kogum on eraldi seeria ja eraldi joon](../images/n07_seeriad.svg)
  <figcaption>Joonis 7.9. Tabelis kliima on kaks seeriat ja graafikul kaks joont (Talvik, 2026).</figcaption>
</figure>

Kui sildiks panna midagi, millel on palju väärtusi, tekib palju seeriaid. Seeriate arvu nimetatakse **kardinaalsuseks**. 150 ilmajaama annab 150 seeriat ja see on väike arv. Kui sildiks panna kasutaja ID või IP-aadress, võib seeriaid olla miljoneid ja andmebaas muutub aeglaseks. Sama reegel kehtis Prometheuse siltide kohta.

### 4.4 Silt või väli

Kui lisad uue veeru, tuleb otsustada, kas see on silt või väli. Otsuse aitab teha kaks küsimust.

<figure markdown="span">
  ![Otsustusskeem. Esimene küsimus: kas selle järgi otsitakse või grupeeritakse? Jah, siis teine küsimus: kas erinevaid väärtusi on vähe, näiteks jaamade nimed? Jah, siis silt. Ei, näiteks kasutaja ID või IP-aadress, siis väli. Esimese küsimuse vastus ei, näiteks mõõdetud temperatuur, siis väli](../images/n07_silt_vali.svg)
  <figcaption>Joonis 7.10. Silt või väli (Talvik, 2026).</figcaption>
</figure>

??? question "Kontrolli ennast"
    Andur saadab temperatuuri, aku pinge ja oma seerianumbri. Mis on silt ja mis on väli? Mitu seeriat tekib, kui andureid on 40?

    ??? success "Vastus"
        Seerianumber on silt: selle järgi otsitakse ja andureid on piiratud arv. Temperatuur ja aku pinge on väljad, need on mõõdetud väärtused. Seeriaid tekib 40, iga anduri kohta üks.

### 4.5 Reaprotokoll

Andurid ja Telegraf saadavad andmed InfluxDB-le tekstina. Selle teksti vorming on **reaprotokoll** (line protocol) ja iga rida on üks punkt ([Line protocol](https://docs.influxdata.com/influxdb3/core/reference/line-protocol/)):

```text
ilm,jaam=Tallinn-Harku temperatuur=0.8,niiskus=96.7 1796057730000000000
```

<figure markdown="span">
  ![Reaprotokolli rida jagatud neljaks osaks: tabel, sildid, väljad, aeg nanosekundites. Tabeli ja siltide vahel on koma, siltide ja väljade vahel tühik, väljade ja aja vahel tühik](../images/n07_reaprotokoll.svg)
  <figcaption>Joonis 7.11. Reaprotokolli osad (Talvik, 2026).</figcaption>
</figure>

Ühes reas võib olla mitu välja: üks rida toob korraga nii temperatuuri kui ka niiskuse. Prometheuses oleks need kaks eraldi mõõdikut. Täht `i` arvu lõpus tähendab täisarvu. Kui aeg puudub, paneb InfluxDB vastuvõtmise hetke. Tühik sildi väärtuses kirjutatakse kaldkriipsuga: `room=Living\ Room`. Reaprotokolli saab saata ka ilma Telegrafita, näiteks `curl`-iga, ja praktikumi esimene rida kirjutataksegi nii.

### 4.6 Säilitusaeg

**Säilitusaeg** (retention period) ütleb, kui kaua andmeid hoitakse. InfluxDB 3-s määratakse see andmebaasi loomisel, näiteks `--retention-period 30d`. Vanemad andmed kustuvad ise ja vanemaid ridu andmebaas ka vastu ei võta. InfluxDB 1 juhendites on sama mõiste nimi *retention policy*.

<figure markdown="span">
  ![Ajatelg 60 päeva tagasi kuni täna. Viimased 30 päeva on andmebaasis seire, vanemad andmed on läbi kriipsutatud ja kustutatud. All teine telg: keskmistamine, sekunditäpsusega andmed 7 päeva, tunnikeskmised 1 aasta](../images/n07_sailitus.svg)
  <figcaption>Joonis 7.12. Säilitusaeg ja keskmistamine (Talvik, 2026).</figcaption>
</figure>

Õige säilitusaeg sõltub andmete kasutusest. Serveri rikete jälgimiseks piisab mõnest nädalast. Tööstuse või teadusuuringu andmeid hoitakse aastaid. Kui ajalugu on vaja pikalt, tehakse **keskmistamist** (downsampling): täpseid andmeid hoitakse lühikest aega, minuti- või tunnikeskmisi kaua. Prometheuses on säilitusaeg serveri käivitusvõti `--storage.tsdb.retention.time`, vaikimisi 15 päeva.

??? question "Kontrolli ennast"
    Praktikumis on näidisandmed aastatest 2020–2022. Miks ei saa neid kirjutada andmebaasi `seire`?

    ??? success "Vastus"
        Andmebaasi `seire` säilitusaeg on 30 päeva. Vanemaid ridu InfluxDB vastu ei võta. Näidisandmete jaoks on andmebaas `naidis`, kus säilitusaega ei ole.

## 5. Andurid ja MQTT

### 5.1 Avaldamine ja tellimine

Andurid ei kirjuta tavaliselt otse andmebaasi. Need saadavad sõnumi **MQTT vahendajale** (broker), mis edastab selle kõigile, kes on vastava teema tellinud ([MQTT](https://mqtt.org/)). MQTT on kerge protokoll, mis töötab ka aeglases ja katkendlikus võrgus ning väikese mälu ja akuga seadmetes.

<figure markdown="span">
  ![Vasakul kaks andurit, proxmox2 ja proxmox3, mis avaldavad sõnumi teemasse andurid/proxmox2/kliima ja andurid/proxmox3/kliima. Keskel MQTT vahendaja Mosquitto pordil 1883. Paremal kaks tellijat: Telegraf tellib andurid/+/kliima ja kirjutab InfluxDB-sse, mosquitto_sub tellib andurid/# ja näitab sõnumeid ekraanil](../images/n07_mqtt.svg)
  <figcaption>Joonis 7.13. Avaldamine ja tellimine MQTT vahendaja kaudu (Talvik, 2026).</figcaption>
</figure>

Sõnumil on **teema** (topic), näiteks `andurid/proxmox2/kliima`. Teema osad on eraldatud kaldkriipsuga nagu failitee. Tellija võib kasutada metamärke: `+` tähendab üht suvalist taset (`andurid/+/kliima`) ja `#` kõiki järgmisi tasemeid (`andurid/#`).

Saatja ja tellija ei tea teineteisest. Andur ei tea, kas sõnumi loeb Telegraf, mõni teine programm või mitu programmi korraga. Andmebaasi võib vahetada, ilma et ühtegi andurit peaks ümber seadistama.

??? note "Tabel 7.5. MQTT mõisted"
    | Mõiste | Tähendus | Praktikumis |
    |---|---|---|
    | vahendaja (broker) | server, mis võtab sõnumid vastu ja edastab tellijatele | Mosquitto `proxmox1`-s, port 1883 |
    | avaldaja (publisher) | seade, mis saadab sõnumi | `saatja.sh` `proxmox2`-s ja `proxmox3`-s |
    | tellija (subscriber) | programm, mis loeb teema sõnumeid | Telegraf, `mosquitto_sub` |
    | teema (topic) | sõnumi aadress kaldkriipsudega | `andurid/proxmox2/kliima` |
    | sõnum (payload) | sõnumi sisu, sageli JSON | `{"temperatuur": 22.1, "niiskus": 38}` |

### 5.2 Telegraf

**Telegraf** on InfluxData agent, mis kogub, töötleb ja saadab andmeid ([Telegraf](https://docs.influxdata.com/telegraf/v1/)). Selles on üle 300 plugina. **Sisendplugin** (input) loeb andmeid: serveri mõõdikuid (`cpu`, `mem`), veebiaadressi (`http`), MQTT teemasid (`mqtt_consumer`), tööstusseadmeid (`modbus`, `opcua`). **Parser** muudab sisendi vormingu (XML, JSON, CSV) reaprotokolliks. **Väljundplugin** (output) saadab andmed edasi: InfluxDB-sse, Prometheusele, Kafkasse või faili.

<figure markdown="span">
  ![Telegraf kastina keskel. Vasakul kolm sisendpluginat: http loeb Ilmateenistuse XML-i, mqtt_consumer loeb Mosquitto teemasid, cpu ja mem loevad masina andmeid. Keskel parser muudab XML-i ja JSON-i reaprotokolliks. Paremal väljundplugin influxdb_v3 kirjutab InfluxDB-sse](../images/n07_telegraf.svg)
  <figcaption>Joonis 7.14. Telegrafi sisend- ja väljundpluginad praktikumis (Talvik, 2026).</figcaption>
</figure>

Seadistus on TOML-vormingus failis. Iga plugin on oma plokis kahekordsetes nurksulgudes:

```toml
[[inputs.mqtt_consumer]]
  servers = ["tcp://mosquitto:1883"]
  topics = ["andurid/+/kliima"]
  data_format = "json"

[[outputs.influxdb_v3]]
  urls = ["http://influxdb3:8181"]
  token = "${INFLUX_TOKEN}"
  database = "seire"
```

Kiri `${INFLUX_TOKEN}` tähendab keskkonnamuutujat. Token on ainult serveris failis ja `telegraf.conf` võib olla repositooriumis.

Telegraf oskab lugeda ka andmeid, mis ei ole mõeldud seireks. Keskkonnaagentuur avaldab Eesti ilmajaamade vaatlused XML-failina ([Ilmateenistuse avaandmed](https://www.ilmateenistus.ee/teenused/ilmainfo/eesti-vaatlusandmed-xml/)). Sisendplugin `http` loeb seda faili kindla intervalliga ja XPath-avaldised ütlevad, milline XML-i osa on silt ja milline väli.

??? question "Kontrolli ennast"
    Andmebaas vahetatakse InfluxDB-st teise vastu. Mida tuleb muuta: andureid või Telegrafi seadistust?

    ??? success "Vastus"
        Ainult Telegrafi väljundpluginat. Andurid saadavad sõnumid MQTT vahendajale ega tea, kuhu need edasi lähevad.

## 6. Päringud ja Grafana

### 6.1 SQL

InfluxDB 3 päringukeel on **SQL**, sama keel, mida kasutatakse relatsioonilistes andmebaasides ([SQL](https://docs.influxdata.com/influxdb3/core/query-data/sql/)). Iga tabeli veerg `time` on mõõtmise aeg, sildid ja väljad on tavalised veerud:

```sql
SELECT masin, round(avg(temperatuur), 1) AS keskmine
FROM kliima
WHERE time > now() - INTERVAL '5 minutes'
GROUP BY masin
```

Ajaga arvutamiseks on eraldi funktsioonid. `date_bin(INTERVAL '1 hour', time)` jagab aja võrdseteks vahemikeks, `date_trunc('month', time)` ümardab kuu alguseni ([Time and date functions](https://docs.influxdata.com/influxdb3/core/reference/sql/functions/time-and-date/)).

??? note "Tabel 7.6. Sama küsimus PromQL-is ja SQL-is"
    | Küsimus | PromQL | SQL |
    |---|---|---|
    | viimane väärtus igast seadmest | `temperatuur` | `SELECT masin, temperatuur FROM kliima WHERE time > now() - INTERVAL '1 minute'` |
    | keskmine viimase 5 minuti jooksul | `avg_over_time(temperatuur[5m])` | `SELECT avg(temperatuur) FROM kliima WHERE time > now() - INTERVAL '5 minutes'` |
    | tunni keskmised | `avg_over_time(...[1h])` graafikul | `GROUP BY date_bin(INTERVAL '1 hour', time)` |
    | seadme viimane mõõtmine | `timestamp(up)` | `SELECT masin, max(time) FROM kliima GROUP BY masin` |

InfluxDB 3 nõuab igal päringul **tokenit**. Esimene token on administraatori token, mis luuakse käsuga `influxdb3 create token --admin` ja mida näidatakse ainult üks kord ([Admin token](https://docs.influxdata.com/influxdb3/core/admin/tokens/admin/)). Kuni esimest tokenit pole, annab server selle igaühele, kes seda küsib. Seepärast avatakse port võrku alles pärast tokeni loomist.

### 6.2 Grafana

Grafana ühendub InfluxDB 3-ga kahel viisil ([Use Grafana with InfluxDB 3 Core](https://docs.influxdata.com/influxdb3/core/visualize-data/grafana/)). **SQL** kasutab gRPC protokolli. **InfluxQL** on InfluxDB 1 päringukeel, mis töötab tavalise HTTP kaudu, ja Grafanas saab InfluxQL-i päringu koostada klikkides. Mõlemad loevad samu andmeid.

Grafanas on kasutusel kõik N6 võimalused: paneelid, muutujad, alarmid. Andurite asukohaga andmetest saab teha kaardi (**Geomap**), kus iga ilmajaam on punkt ja värv näitab temperatuuri.

## 7. Kus InfluxDB-d kasutatakse

Prometheus ja InfluxDB ei ole konkurendid, need sobivad eri olukordadesse. Kubernetese klaster, kus iga teenus avaldab `/metrics` lehe, on Prometheuse tüüpiline koht. Kui eesmärk on ainult serverite ja võrguseadmete seire, sobib tavaliselt paremini Prometheus ([When not to use InfluxDB](https://www.stackhero.io/en-CA/services/InfluxDB/documentations/Introduction/When-not-to-use-InfluxDB)). InfluxDB on tugev seal, kus andmed tulevad seadmetest ja neid on vaja hoida kaua.

<figure markdown="span">
  ![Neli kasutusvaldkonda: tööstus ja targad tehased (masinate andurid, ennetav hooldus), asjade internet ja targad linnad (parkimine, liiklus, ilmajaamad), energia (elektriarvestid, päikesepargid, akud), taristu ja DevOps (serverid, võrk, rakendused)](../images/n07_kasutus.svg)
  <figcaption>Joonis 7.15. InfluxDB kasutusvaldkonnad (Talvik, 2026).</figcaption>
</figure>

??? note "Tabel 7.7. Prometheus ja InfluxDB"
    | | Prometheus | InfluxDB ja Telegraf |
    |---|---|---|
    | mudel | server küsib | seade saadab |
    | tugev koht | Kubernetes, `/metrics`, PromQL | andurid, MQTT, pikk säilitusaeg |
    | agent | node_exporter ja teised exporterid | Telegraf |
    | pikk ajalugu | lisatööriistad Thanos, Mimir | andmebaas ise, objektihoidla |
    | graafikud | Grafana | Grafana või Explorer |
    | alarmid | Alertmanager | Grafana Alerting või Processing Engine |

InfluxDB ei sobi andmetele, mis ei ole mõõtmised, näiteks dokumentidele, kasutajaprofiilidele või sõnumitele. Nende jaoks on PostgreSQL, MySQL või OpenSearch.

??? info "Näide: LeoLabs"
    LeoLabs jälgib madalal Maa orbiidil üle 25 000 objekti, aktiivsetest satelliitidest kosmoseprügini, ja hoiatab kokkupõrgete eest. Andmed tulevad radaritest Austraalias, Alaskal, Uus-Meremaal ja Hawaiil, kus kohapeal töötajaid ei ole. Radarite olukorda näeb ainult telemeetriast.

    Võrgus on 2000–3000 operatsioonisüsteemiga seadet ja tuhandeid riistvarakomponente. Andmeid hoitakse kolm aastat täies resolutsioonis, et uurida riistvara rikkeid ja võrrelda radari käitumist aastaaegade kaupa. Mõõdikuid kogub Telegraf, mille seadistusfailid loob ja paigaldab Ansible. Andmed on objektihoidlas, mis teeb kolme aasta ajaloo hoidmise odavaks.

    Kuju on sama, mille praktikumis väiksemana kokku paned: seadmed, Telegraf, InfluxDB, alarmid ja graafikud.

## 8. Kuidas märgata, et seade vaikib

Prometheus teab, keda ta peab küsima. Kui node_exporter ei vasta, saab Prometheus vea ja mõõdik `up` muutub nulliks. N6 reegel `MasinEiVasta` kasutas just seda.

Saatmise mudelis ei tea InfluxDB, et andur peaks andmeid saatma. Kui andur peatub või aku saab tühjaks, ei tule uusi ridu ja viga ei teki kuskil. Regulaarse aegrea puhul on lahendus lihtne: kontrollitakse viimase mõõtmise aega. Kui andur peaks saatma iga 10 sekundi järel ja viimane rida on vanem kui 2 minutit, on midagi valesti. Grafana alarmis on selleks olek **No data**, mida saab seadistada teateks ([No data and error handling](https://grafana.com/docs/grafana/latest/alerting/fundamentals/alert-rule-evaluation/nodata-and-error-states/)).

??? question "Kontrolli ennast"
    InfluxDB-s on 50 anduri andmed. Ühe anduri aku sai eile tühjaks. Kuidas sa seda SQL-iga leiad?

    ??? success "Vastus"
        Päring `SELECT masin, max(time) AS viimane FROM kliima GROUP BY masin ORDER BY viimane` näitab iga anduri viimast mõõtmist. Tühja akuga anduri aeg on teistest palju vanem.

??? abstract "Kokkuvõte"
    | Mõiste | Lühidalt |
    |---|---|
    | aegrida | väärtused koos ajaga, ridu ainult lisatakse; regulaarne või ebaregulaarne |
    | küsimine ja saatmine | Prometheus küsib, seade saadab InfluxDB-le ise |
    | TICK ja TIG | Telegraf, InfluxDB, Chronograf, Kapacitor; täna Telegraf, InfluxDB, Grafana |
    | andmebaas, tabel | andmebaasis on tabelid, tabel tekib esimese reaga |
    | silt ja väli | silt ütleb, mida mõõdeti, väli on mõõdetud väärtus |
    | punkt ja seeria | punkt on üks rida, seeria on sama siltide kogumiga punktid ehk graafikul üks joon |
    | reaprotokoll | `tabel,sildid väljad aeg` |
    | säilitusaeg | määratakse andmebaasi loomisel, vanemad andmed kustuvad |
    | MQTT | seade avaldab teemasse, tellija loeb, vahendaja on vahel |
    | vaikiv seade | pull: `up == 0`, push: viimane aeg on vana |

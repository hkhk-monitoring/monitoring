---
tags:
  - Monitooring
  - InfluxDB
  - Loeng
---

# Loeng: andurid saadavad andmed

N5-s ja N6-s küsis Prometheus serveritelt mõõdikuid. Täna on andmed teistsugused: andurid ja ilmajaamad, mis saadavad väärtusi ise. Kogu loengu ja praktikumi läbiv näide on serveriruumi temperatuuriandur.

??? abstract "Õpiväljundid"
    Pärast loengut ja praktikumi oskad:

    1. selgitada, mis on aegrida ja milleks seda vaja on;
    2. eristada, kas andmeid küsitakse (pull) või saadetakse (push);
    3. kirjutada InfluxDB-sse ühe rea ja lugeda see SQL-päringuga tagasi;
    4. selgitada, mis on silt ja väli;
    5. teha Grafanas graafiku.

## 1. Aegrida

Mis temperatuur on serveriruumis praegu? Sellele vastab andur. Mis temperatuur oli eile öösel kell kolm? Sellele saab vastata ainult siis, kui kõik mõõtmised on alles hoitud.

Andur mõõdab temperatuuri iga 10 sekundi järel ja iga mõõtmine on uus rida:

```text
aeg        ruum         temperatuur
10:00:00   serveriruum  21.4
10:00:10   serveriruum  21.5
10:00:20   serveriruum  21.5
10:00:30   serveriruum  21.7
```

Selline väärtuste jada ajas on **aegrida** (time series). Vanu ridu ei muudeta, uusi tuleb pidevalt juurde. Aegrida näidatakse tavaliselt joongraafikuna, kus horisontaalteljel on aeg, nagu N6 Grafana paneelidel. Tekstis on kümnendmärk koma (21,4 °C), andmebaasis ja koodis punkt (21.4).

Tavaline tabel, näiteks kasutajate tabel, hoiab praegust seisu: kui kasutaja muudab e-posti aadressi, muudetakse sama rida. Aegrea tabel hoiab ajalugu: uus väärtus on uus rida.

<figure markdown="span">
  ![Vasakul tavaline tabel kasutajad, iga kasutaja üks rida, e-posti muutmisel muudetakse sama rida. Paremal aegrea tabel kliima, serveriruumi temperatuur iga 10 sekundi järel uue reana](../images/n07_tabelid.svg)
  <figcaption>Joonis 7.1. Tavaline tabel hoiab seisu, aegrea tabel hoiab ajalugu (Talvik, 2026).</figcaption>
</figure>

Andur saadab väärtuse kindla intervalliga. Sellist aegrida nimetatakse **regulaarseks** ja kui väärtus jääb tulemata, on midagi valesti. Ukse avamine või makse tuleb sündmuse peale, see on **ebaregulaarne** aegrida ja paus on tavaline.

??? question "Kontrolli ennast"
    Kumb sobib aegreaks: e-poe klientide aadressid või e-poe serveri vastuse aeg iga päringu kohta?

    ??? success "Vastus"
        Vastuse aeg: see on mõõtmine koos ajaga ja seda ei muudeta. Kliendi aadress on seis, mida muudetakse, kui klient kolib.

Praktikumi osas 3 kirjutad serveriruumi temperatuuri ise ([praktikum, osa 3](lab.md#osa-3-uks-rida-kasitsi)).

## 2. Aegrea andmebaas

**Aegrea andmebaas** (time series database) on tehtud just selliste andmete jaoks. Ridu ainult lisatakse ja neid saab kiiresti kirjutada ka siis, kui neid on miljoneid. Päringud on ajavahemiku kohta: keskmine eile öösel, maksimum viimase tunni jooksul. Prometheus on samuti aegrea andmebaas.

Praktikumis kasutad **InfluxDB**-d. Selle juurde kuulub agent **Telegraf**, mis kogub andmeid ja saadab need andmebaasi, ning graafikud tulevad Grafanast. Seda komplekti nimetatakse **TIG**-iks: Telegraf, InfluxDB, Grafana. Praktikumis on InfluxDB 3, mille päringukeel on SQL. Internetis on palju vanemate versioonide juhendeid, mis ei tööta: vali juhendid, kus on InfluxDB 3 ja SQL ([InfluxDB 3 dokumentatsioon](https://docs.influxdata.com/influxdb3/core/)).

Praktikumi osas 2 käivitad InfluxDB ([praktikum, osa 2](lab.md#osa-2-influxdb)).

## 3. Küsimine ja saatmine

N5-s küsis Prometheus igalt masinalt mõõdikuid: ühendust alustas keskserver. Seda nimetatakse **küsimiseks** (pull). InfluxDB-s alustab ühendust seade: andur või Telegraf saadab väärtused ise andmebaasi. Seda nimetatakse **saatmiseks** (push).

<figure markdown="span">
  ![Ülemine rida: Prometheus proxmox1-s küsib node_exporterilt proxmox2-s, nool keskserverist masina poole. Alumine rida: Telegraf proxmox2-s saadab mõõdikud InfluxDB-le proxmox1-s, nool masinast keskserveri poole](../images/n07_kaks_teed.svg)
  <figcaption>Joonis 7.2. Küsimine ja saatmine (Talvik, 2026).</figcaption>
</figure>

??? note "Tabel 7.1. Küsimine ja saatmine"
    | | Küsimine (pull) | Saatmine (push) |
    |---|---|---|
    | näide | Prometheus | Telegraf ja InfluxDB |
    | kes alustab ühendust | keskserver | seade |
    | kui seade vaikib | Prometheus näeb viga (`up` on 0) | uusi ridu lihtsalt ei tule |

Saatmine sobib, kui seade on tulemüüri taga, töötab ainult aeg-ajalt või kui andmed tulevad sündmuse peale. Puudus on see, et vaikivat seadet ei näe veana: selle joon graafikul lihtsalt lõpeb.

<figure markdown="span">
  ![Graafik kahe joonega: ruum=serveriruum jätkub kogu aja, ruum=PH-301 lõpeb poole peal, kus andur peatus. Märge: viga ei tule, uusi ridu lihtsalt pole](../images/n07_vaikiv.svg)
  <figcaption>Joonis 7.3. Andur vaikib (Talvik, 2026).</figcaption>
</figure>

Praktikumi osas 5 saadab Telegraf andmed InfluxDB-sse ([praktikum, osa 5](lab.md#osa-5-ilmajaamad)).

## 4. Tabel, silt ja väli

InfluxDB andmebaasis on tabelid. Tabelit ei pea ette looma, see tekib esimese kirjutatud reaga. Igas tabelis on kolme liiki veerge:

- **aeg** (`time`) on mõõtmise hetk;
- **silt** (tag) ütleb, mida mõõdeti, näiteks `ruum=serveriruum` või `jaam=Tallinn-Harku`;
- **väli** (field) on mõõdetud väärtus, näiteks `temperatuur=21.5`.

<figure markdown="span">
  ![Tabel kliima neljas veerus: time, ruum, temperatuur, niiskus. Veerg ruum on silt, veerud temperatuur ja niiskus on väljad](../images/n07_tabel.svg)
  <figcaption>Joonis 7.4. Tabeli kliima veerud: aeg, silt ja väljad (Talvik, 2026).</figcaption>
</figure>

Lihtne reegel: **silt** vastab küsimusele „kust või mille kohta see tuli?“, **väli** küsimusele „mis väärtus mõõdeti?“ ([Schema design](https://docs.influxdata.com/influxdb3/core/write-data/best-practices/schema-design/)).

??? note "Tabel 7.2. Silt ja väli"
    | | Silt | Väli |
    |---|---|---|
    | vastab küsimusele | kust, mille kohta | mis väärtus |
    | näide | ruum, jaam, masin | temperatuur, niiskus |
    | muutub | harva | iga mõõtmisega |
    | kasutad | otsimiseks ja grupeerimiseks (`WHERE`, `GROUP BY`) | arvutamiseks (`avg`) |

Üks rida on **punkt** (point), graafikul üks täpp. Kui tabelis `kliima` on kolm rida serveriruumist ja üks rida ruumist PH-301, on seal neli punkti:

```text
aeg        ruum         temperatuur
10:00:00   serveriruum  21.5
10:00:10   serveriruum  22.0
10:00:20   serveriruum  21.8
10:00:00   PH-301       20.5
```

Kui paned graafikule kahe ruumi temperatuuri, tuleb kaks joont. Iga joon on üks **seeria** (series): sama tabeli ja sama sildiga punktid, näiteks `kliima,ruum=serveriruum` kolme punktiga. Teine sildi väärtus, `ruum=PH-301`, on uus seeria. Väljad uut seeriat ei tee: temperatuur ja niiskus samast ruumist on sama seeria.

<figure markdown="span">
  ![Graafik tabeli kliima temperatuurist ajas, kaks joont: ruum=serveriruum ja ruum=PH-301. Iga sildi väärtus on eraldi seeria ja eraldi joon](../images/n07_seeriad.svg)
  <figcaption>Joonis 7.5. Kaks ruumi, kaks seeriat, kaks joont (Talvik, 2026).</figcaption>
</figure>

??? info "Loe juurde: kardinaalsus"
    **Kardinaalsus** tähendab, mitu erinevat väärtust on veerus: ruume on paar (madal), ilmajaamu 150 (keskmine), kasutajaid võib olla miljon (kõrge). Aegrea andmebaas teeb iga erineva siltide kombinatsiooni jaoks graafikul eraldi joone. Kombinatsioonid korrutuvad: 10 ruumi ja 3 andurit ruumis annavad 30 joont. 150 ilmajaama annab 150 joont, aga kasutaja ID sildina annaks miljoneid. Prometheuses ning InfluxDB 1 ja 2 teeb väga suur arv erinevaid sildi väärtusi andmebaasi aeglaseks. InfluxDB 3 on selle probleemi suures osas lahendanud ([InfluxDB 3 architecture](https://www.influxdata.com/learn/architecture-overview-of-influxdb-3/)), aga hea silt on endiselt see, mille järgi otsid ja mille väärtusi on vähe, näiteks ruum või jaam, mitte kasutaja ID.

Andmed saadetakse InfluxDB-le tekstireana. Selle kuju nimi on **reaprotokoll** (line protocol): tabel ja silt komaga, siis tühik ja väljad ([Line protocol](https://docs.influxdata.com/influxdb3/core/reference/line-protocol/)). Aja paneb InfluxDB ise, kui seda reas pole.

```text
kliima,ruum=serveriruum temperatuur=21.5,niiskus=40
```

<figure markdown="span">
  ![Reaprotokolli rida osadena: tabel kliima, koma, silt ruum=serveriruum, tühik, väljad temperatuur=21.5,niiskus=40, tühik ja aeg, mis võib puududa. Värvid samad nagu tabeli joonisel](../images/n07_reaprotokoll.svg)
  <figcaption>Joonis 7.6. Reaprotokolli üks rida (Talvik, 2026).</figcaption>
</figure>

??? question "Kontrolli ennast"
    Andur saadab temperatuuri, aku pinge ja oma seerianumbri. Mis on silt ja mis on väli?

    ??? success "Vastus"
        Seerianumber on silt: selle järgi otsitakse ja andureid on vähe. Temperatuur ja aku pinge on väljad, need on mõõdetud väärtused.

Praktikumi osas 3 kirjutad just selle rea ja loed selle SQL-päringuga tagasi ([praktikum, osa 3](lab.md#osa-3-uks-rida-kasitsi)).

## 5. Säilitusaeg

Aegrida kasvab kogu aeg. **Säilitusaeg** (retention period) ütleb, kui kaua andmeid hoitakse, ja see määratakse andmebaasi loomisel, näiteks 30 päeva. Vanemad andmed kustuvad ise ja vanemaid ridu andmebaas vastu ei võta.

<figure markdown="span">
  ![Ajatelg 60 päeva tagasi kuni täna. Viimased 30 päeva on andmebaasis seire, vanem osa on punane: kustutatud, kirjutada ei saa](../images/n07_sailitus.svg)
  <figcaption>Joonis 7.7. Säilitusaeg 30 päeva (Talvik, 2026).</figcaption>
</figure>

Serveri mõõdikuid hoitakse tavaliselt mõni nädal, tööstuse andurite andmeid aastaid.

Praktikumi osa 3 lõpus proovid kirjutada vana rida ja osas 4 lood näidisandmete jaoks andmebaasi ilma säilitusajata ([praktikum, osa 4](lab.md#osa-4-naidisandmed)).

## 6. Telegraf ja Grafana

**Telegraf** loeb andmeid kindla intervalliga ja saadab need InfluxDB-sse. Praktikumis loeb see Ilmateenistuse ilmajaamade vaatlusi iga 10 minuti järel. Ilmajaamad uuendavad vaatlusi aga kord tunnis ja sama ajaga rida kirjutatakse üle, seega on graafikul punkt kord tunnis.

Grafana küsib InfluxDB-lt andmeid samamoodi nagu N6-s Prometheuselt. Praktikumis koostad päringu klikkides ja näed kahe ilmajaama temperatuuri samal graafikul ([praktikum, osa 6](lab.md#osa-6-grafana)).

??? abstract "Kokkuvõte"
    | Mõiste | Inglise keeles | Tähendus |
    |---|---|---|
    | aegrida | time series | väärtused koos ajaga, ridu ainult lisatakse |
    | aegrea andmebaas | time series database | hoiab aegridu, näiteks InfluxDB ja Prometheus |
    | küsimine, saatmine | pull, push | Prometheus küsib, andur ja Telegraf saadavad |
    | tabel | table | ühte liiki mõõtmised, näiteks `kliima` |
    | silt | tag | mida mõõdeti, näiteks `ruum=serveriruum` |
    | väli | field | mõõdetud väärtus, näiteks `temperatuur=21.5` |
    | punkt | point | üks rida, graafikul üks täpp |
    | seeria | series | sama tabeli ja sama sildiga read, graafikul üks joon |
    | reaprotokoll | line protocol | `tabel,silt väljad` |
    | säilitusaeg | retention period | kui kaua andmeid hoitakse |

    Praktikumis vastad nendele küsimustele:

    1. Mis juhtub, kui kirjutad 2022. aasta rea andmebaasi, mille säilitusaeg on 30 päeva?
    2. Kumb on ilmajaamade andmetes silt ja kumb väli: jaama nimi või temperatuur?
    3. Kas Telegraf küsib andmeid või saadab neid? Kes alustab ühendust?

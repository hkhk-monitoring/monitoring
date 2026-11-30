---
tags:
  - Monitooring
  - InfluxDB
  - Loeng
---

# Loeng: andurid saadavad andmed

N5-s ja N6-s küsis Prometheus serveritelt mõõdikuid. Täna on andmed teistsugused: ilmajaamad ja andurid, mis saadavad väärtusi ise. Selliste andmete jaoks on aegrea andmebaas ja praktikumis kasutad InfluxDB-d.

??? abstract "Õpiväljundid"
    Pärast loengut ja praktikumi oskad:

    1. selgitada, mis on aegrida ja miks seda hoitakse aegrea andmebaasis;
    2. selgitada, mis vahe on küsimisel (pull) ja saatmisel (push);
    3. kirjeldada InfluxDB tabelit: aeg, silt ja väli;
    4. lugeda ja kirjutada reaprotokolli rida ning selgitada säilitusaega.

## 1. Aegrida

**Aegrida** (time series) on väärtused koos ajaga. Serveriruumi andur mõõdab temperatuuri iga 10 sekundi järel ja iga mõõtmine on uus rida: 21,4 °C kell 10:00:00, 21,5 °C kell 10:00:10. Vanu ridu ei muudeta, uusi tuleb pidevalt juurde. Tekstis on kümnendmärk koma, andmebaasis ja koodis punkt (21.4).

**Regulaarses** aegreas tuleb väärtus kindla intervalliga, näiteks andur iga 10 sekundi järel. Kui väärtus jääb tulemata, on midagi valesti. **Ebaregulaarses** aegreas tuleb väärtus sündmuse peale, näiteks ukse avamisel, ja paus on tavaline.

<figure markdown="span">
  ![Ülemine ajatelg: oranžid punktid iga 10 sekundi järel ühtlaste vahedega, silt regulaarne. Alumine ajatelg: hallid punktid ebaühtlaste vahedega, silt ebaregulaarne](../images/n07_regulaarne.svg)
  <figcaption>Joonis 7.1. Regulaarne ja ebaregulaarne aegrida (Talvik, 2026).</figcaption>
</figure>

## 2. Aegrea andmebaas

Relatsiooniline andmebaas nagu PostgreSQL hoiab praegust seisu: kasutaja e-posti muutmisel muudetakse sama rida. **Aegrea andmebaas** (time series database) hoiab ajalugu: iga mõõtmine on uus rida ja ridu ainult lisatakse. See kirjutab kiiresti ka siis, kui ridu on miljoneid, ja vanad andmed kustutab ise. Prometheus on samuti aegrea andmebaas.

<figure markdown="span">
  ![Vasakul relatsiooniline tabel kasutajad, iga kasutaja üks rida, rida muudetakse. Paremal aegrea tabel kliima, iga 10 sekundi järel uus rida, vanu ridu ei muudeta](../images/n07_tabelid.svg)
  <figcaption>Joonis 7.2. Relatsiooniline tabel hoiab seisu, aegrea tabel hoiab ajalugu (Talvik, 2026).</figcaption>
</figure>

**InfluxDB** on enim kasutatud aegrea andmebaas andurite ja seadmete andmete jaoks. Selle juurde kuulub agent **Telegraf**, mis kogub andmeid ja saadab need andmebaasi. Graafikuid näidatakse Grafanas, nagu N6-s. Praktikumis on InfluxDB 3, mille päringukeel on SQL. Internetis on palju InfluxDB 2 juhendeid, mille päringud (keel Flux) praktikumis ei tööta ([InfluxDB 3 dokumentatsioon](https://docs.influxdata.com/influxdb3/core/)).

## 3. Küsimine ja saatmine

Prometheuse mudelis alustab ühendust keskserver: see teab masinate loendit ja küsib igalt mõõdikuid. Seda nimetatakse **küsimiseks** (pull). InfluxDB mudelis alustab ühendust seade: see saadab väärtused ise andmebaasi aadressile. Seda nimetatakse **saatmiseks** (push).

<figure markdown="span">
  ![Ülemine rida: Prometheus proxmox1-s küsib node_exporterilt proxmox2-s, nool keskserverist masina poole. Alumine rida: Telegraf proxmox2-s saadab mõõdikud InfluxDB-le proxmox1-s, nool masinast keskserveri poole](../images/n07_kaks_teed.svg)
  <figcaption>Joonis 7.3. Sama mõõdik kahte teed pidi (Talvik, 2026).</figcaption>
</figure>

Saatmine sobib, kui seade on NAT-i või tulemüüri taga, töötab ainult aeg-ajalt või kui andmed on ebaregulaarsed. Vahe on ka rikke korral. Prometheus märkab vaikivat masinat ise, sest ta teab, keda küsida. InfluxDB ei tea, et seade peaks saatma: kui andur peatub, uusi ridu lihtsalt ei tule. Seda näeb viimase rea ajast.

## 4. Tabel: aeg, silt ja väli

InfluxDB andmebaasis on tabelid. Tabelit ei pea ette looma, see tekib esimese kirjutatud reaga. Igas tabelis on kolme liiki veerge:

- **aeg** (`time`) on mõõtmise hetk;
- **silt** (tag) ütleb, mida mõõdeti, näiteks jaam või ruum, ja selle järgi otsitakse;
- **väli** (field) on mõõdetud väärtus, näiteks temperatuur.

<figure markdown="span">
  ![Tabel ilm neljas veerus: time, jaam, temperatuur, niiskus. Veerg jaam on silt, veerud temperatuur ja niiskus on väljad](../images/n07_tabel.svg)
  <figcaption>Joonis 7.4. Tabeli ilm veerud: aeg, silt ja väljad (Talvik, 2026).</figcaption>
</figure>

Sildiks pane see, mille väärtusi on vähe, näiteks jaamade nimed. Kasutaja ID või IP-aadress sildina teeb andmebaasi aeglaseks, sest iga väärtus on graafikul eraldi joon.

??? question "Kontrolli ennast"
    Andur saadab temperatuuri, aku pinge ja oma seerianumbri. Mis on silt ja mis on väli?

    ??? success "Vastus"
        Seerianumber on silt: selle järgi otsitakse ja andureid on piiratud arv. Temperatuur ja aku pinge on väljad, need on mõõdetud väärtused.

## 5. Reaprotokoll ja säilitusaeg

Andmed saadetakse InfluxDB-le tekstina, üks rida iga mõõtmise kohta. Vormingu nimi on **reaprotokoll** (line protocol): tabel ja sildid komaga, tühik, väljad ning vajaduse korral tühik ja aeg ([Line protocol](https://docs.influxdata.com/influxdb3/core/reference/line-protocol/)).

```text
ilm,jaam=Tallinn-Harku temperatuur=0.8,niiskus=96.7
```

Kui aeg puudub, paneb InfluxDB vastuvõtmise hetke. Praktikumis kirjutad esimese rea käsitsi `curl`-iga, hiljem teeb sama Telegraf.

**Säilitusaeg** (retention period) määratakse andmebaasi loomisel, näiteks 30 päeva. Vanemad andmed kustuvad ise ja vanemaid ridu andmebaas vastu ei võta. Andurite andmeid hoitakse sageli aastaid, serveri mõõdikuid mõni nädal.

??? abstract "Kokkuvõte"
    | Mõiste | Lühidalt |
    |---|---|
    | aegrida | väärtused koos ajaga, regulaarne või ebaregulaarne |
    | aegrea andmebaas | ridu ainult lisatakse, vanad kustuvad säilitusaja järel |
    | küsimine ja saatmine | Prometheus küsib, seade saadab InfluxDB-le ise |
    | silt ja väli | silt ütleb, mida mõõdeti, väli on mõõdetud väärtus |
    | reaprotokoll | `tabel,sildid väljad aeg` |

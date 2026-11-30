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

    1. selgitada, mis on aegrida ja mis vahe on regulaarsel ja ebaregulaarsel aegreal;
    2. selgitada, mis vahe on küsimisel (pull) ja saatmisel (push);
    3. nimetada InfluxData komplekti osad ja selgitada, miks vanemad juhendid ei sobi InfluxDB 3-ga;
    4. kirjeldada InfluxDB andmemudelit: tabel, silt, väli, punkt, seeria ja säilitusaeg;
    5. selgitada, kuidas andur saadab andmeid MQTT kaudu ja kuidas Telegraf need andmebaasi viib;
    6. leida SQL-päringuga seade, mis on saatmise lõpetanud.

## 1. Aegrida

**Aegrida** (time series) on väärtused koos ajaga. Serveriruumi andur mõõdab temperatuuri iga 10 sekundi järel ja iga mõõtmine on uus rida: 21,4 °C kell 10:00:00, 21,5 °C kell 10:00:10. Vanu ridu ei muudeta, uusi tuleb pidevalt juurde. Tekstis on kümnendmärk koma, andmebaasis ja koodis punkt (21.4).

**Regulaarses** aegreas tuleb väärtus kindla intervalliga, näiteks andur iga 10 sekundi järel. Siin on puuduv väärtus märk probleemist. **Ebaregulaarses** aegreas tuleb väärtus sündmuse peale, näiteks ukse avamisel. Siin on paus tavaline.

<figure markdown="span">
  ![Ülemine ajatelg 10:00 kuni 10:02: oranžid punktid iga 10 sekundi järel ühtlaste vahedega, silt regulaarne. Alumine ajatelg: hallid punktid ebaühtlaste vahedega, silt ebaregulaarne](../images/n07_regulaarne.svg)
  <figcaption>Joonis 7.1. Regulaarne ja ebaregulaarne aegrida (Talvik, 2026).</figcaption>
</figure>

Relatsiooniline andmebaas nagu PostgreSQL hoiab praegust seisu: kasutaja e-posti muutmisel muudetakse sama rida. **Aegrea andmebaas** hoiab ajalugu ja kirjutab ka suure andmemahu juures kiiresti. Prometheus, mida kasutasid N5-s ja N6-s, on samuti aegrea andmebaas.

<figure markdown="span">
  ![Vasakul relatsiooniline tabel kasutajad, iga kasutaja üks rida, rida muudetakse. Paremal aegrea tabel kliima, iga 10 sekundi järel uus rida, vanu ridu ei muudeta](../images/n07_tabelid.svg)
  <figcaption>Joonis 7.2. Relatsiooniline tabel hoiab seisu, aegrea tabel hoiab ajalugu (Talvik, 2026).</figcaption>
</figure>

## 2. Küsimine ja saatmine

Prometheuse mudelis alustab ühendust keskserver: see teab target'ite loendit ja küsib igalt neist mõõdikuid. Seda nimetatakse **küsimiseks** (pull). InfluxDB mudelis alustab ühendust seade: see saadab väärtused ise andmebaasi aadressile. Seda nimetatakse **saatmiseks** (push).

<figure markdown="span">
  ![Ülemine rida: Prometheus proxmox1-s küsib node_exporterilt proxmox2-s, nool keskserverist masina poole. Alumine rida: Telegraf proxmox2-s saadab mõõdikud InfluxDB-le proxmox1-s, nool masinast keskserveri poole](../images/n07_kaks_teed.svg)
  <figcaption>Joonis 7.3. Sama mõõdik kahte teed pidi (Talvik, 2026).</figcaption>
</figure>

??? note "Tabel 7.1. Kaks mudelit kõrvuti"
    | | Küsimine (pull) | Saatmine (push) |
    |---|---|---|
    | näide | Prometheus | Telegraf ja InfluxDB |
    | kes alustab ühendust | keskserver | seade |
    | seadmete loend | serveri seadetes | puudub, seade kirjutab ise |
    | mis näitab vaikivat seadet | mõõdik `up` on 0 | uusi andmeid ei tule |

Saatmine sobib, kui seade on NAT-i või tulemüüri taga, töötab ainult aeg-ajalt (aku säästmiseks ärkav andur) või kui andmed on ebaregulaarsed. Keegi ei tea ette, millal ust avatakse, seega ei saa seda ka küsida.

## 3. InfluxData komplekt

InfluxDB ilmus 2013. aastal. Selle ümber tekkis neljast programmist komplekt **TICK**: <strong>T</strong>elegraf kogub mõõdikud, <strong>I</strong>nfluxDB salvestab need, <strong>C</strong>hronograf näitab graafikuid ja <strong>K</strong>apacitor saadab alarme. See on sama ülesehitus nagu Prometheuse komplektil, kus node_exporter, Prometheus, Grafana ja Alertmanager on eraldi programmid.

Komplekt on muutunud kaks korda ja igal põlvkonnal on oma päringukeel. InfluxDB 2 (2020) tõi keele **Flux**. InfluxDB 3 (2025) kasutab **SQL**-i ja vanemat InfluxQL-i, Fluxi see ei toeta. Suur osa internetis olevatest juhenditest on kirjutatud InfluxDB 2 kohta ja nende päringud praktikumis ei tööta. Juhendit otsides vaata kõigepealt, millise versiooni kohta see on ([dokumentatsioon](https://docs.influxdata.com/influxdb3/core/)).

<figure markdown="span">
  ![Kolm veergu. InfluxDB 1, 2013: Telegraf, InfluxDB 1 InfluxQL-iga, Chronograf, Kapacitor, nimi TICK. InfluxDB 2, 2020: Telegraf ja üks programm, päringukeel Flux. InfluxDB 3, 2025: Telegraf, InfluxDB 3 Core SQL-i ja InfluxQL-iga, Grafana või Explorer, Processing Engine. Telegraf on kõigis kolmes sama](../images/n07_komplekt.svg)
  <figcaption>Joonis 7.4. InfluxData komplekt kolmes põlvkonnas (Talvik, 2026).</figcaption>
</figure>

Praktikumis on komplekt **TIG**: Telegraf, InfluxDB 3 Core ja Grafana. Kapacitori asemel on InfluxDB 3-s **Processing Engine**, mis käivitab andmebaasi sees Pythoni pluginaid ([Processing Engine](https://docs.influxdata.com/influxdb3/core/plugins/)).

## 4. Andmemudel

InfluxDB serveris on andmebaasid ja andmebaasis tabelid. Tabelit ei pea ette looma, see tekib esimese kirjutatud reaga. Igas tabelis on kolme liiki veerge:

- **aeg** (`time`) on mõõtmise hetk;
- **silt** (tag) ütleb, mida mõõdeti, näiteks jaam või masin, ja selle järgi otsitakse;
- **väli** (field) on mõõdetud väärtus, näiteks temperatuur.

<figure markdown="span">
  ![Tabel ilm neljas veerus: time, jaam, temperatuur, niiskus. Veerg jaam on silt, veerud temperatuur ja niiskus on väljad. Sildid ja aeg koos on tabeli primaarvõti](../images/n07_tabel.svg)
  <figcaption>Joonis 7.5. Tabeli ilm veerud: aeg, silt ja väljad (Talvik, 2026).</figcaption>
</figure>

Üks rida on **punkt** (point). **Seeria** (series) on kõik punktid, millel on sama tabel ja samad sildid, ja graafikul on see üks joon. Kui sildi väärtusi on palju, näiteks kasutaja ID või IP-aadress, tekib väga palju seeriaid ja andmebaas muutub aeglaseks. Seepärast pane sildiks see, mille väärtusi on vähe.

<figure markdown="span">
  ![Graafik kliima temperatuur ajas, kaks joont: masin=proxmox2 ja masin=proxmox3. Iga siltide kogum on eraldi seeria ja eraldi joon](../images/n07_seeriad.svg)
  <figcaption>Joonis 7.6. Tabelis kliima on kaks seeriat ja graafikul kaks joont (Talvik, 2026).</figcaption>
</figure>

Andmed saadetakse InfluxDB-le tekstina, mille vorming on **reaprotokoll** (line protocol): `tabel,sildid väljad aeg`. Näiteks `ilm,jaam=Tallinn-Harku temperatuur=0.8,niiskus=96.7`. Kui aeg puudub, paneb InfluxDB vastuvõtmise hetke ([Line protocol](https://docs.influxdata.com/influxdb3/core/reference/line-protocol/)).

**Säilitusaeg** (retention period) määratakse andmebaasi loomisel, näiteks 30 päeva. Vanemad andmed kustuvad ise ja vanemaid ridu andmebaas vastu ei võta.

??? question "Kontrolli ennast"
    Andur saadab temperatuuri, aku pinge ja oma seerianumbri. Mis on silt ja mis on väli?

    ??? success "Vastus"
        Seerianumber on silt: selle järgi otsitakse ja andureid on piiratud arv. Temperatuur ja aku pinge on väljad, need on mõõdetud väärtused.

## 5. MQTT ja Telegraf

Andur ei kirjuta tavaliselt otse andmebaasi. See **avaldab** sõnumi teemasse, näiteks `andurid/proxmox2/kliima`, ja **vahendaja** (broker) Mosquitto edastab selle igale **tellijale** ([MQTT](https://mqtt.org/)). Teemas tähendab `+` üht suvalist taset ja `#` kõiki järgmisi tasemeid. Andur ei tea, kes sõnumi loeb. Kui andmebaas vahetatakse, muudetakse ainult tellija seadeid, mitte andureid.

<figure markdown="span">
  ![Kaks andurit avaldavad sõnumi Mosquittole pordil 1883. Telegraf tellib andurid/+/kliima ja kirjutab InfluxDB-sse, mosquitto_sub tellib andurid/# ja näitab sõnumeid ekraanil](../images/n07_mqtt.svg)
  <figcaption>Joonis 7.7. Avaldamine ja tellimine MQTT vahendaja kaudu (Talvik, 2026).</figcaption>
</figure>

**Telegraf** on InfluxData agent, mis loeb andmeid sisendpluginatega, teisendab need parseriga reaprotokolliks ja saadab väljundpluginaga edasi ([Telegraf](https://docs.influxdata.com/telegraf/v1/)). Praktikumis loeb Telegraf Ilmateenistuse ilmajaamade XML-i ja lisaülesandes MQTT teemasid. Seadistus on TOML-failis ja token tuleb keskkonnamuutujast, nii et seadistusfail võib olla repositooriumis.

## 6. SQL ja Grafana

InfluxDB 3 päringukeel on SQL. Ajaga arvutamiseks on funktsioonid `date_bin()` (võrdsed vahemikud, näiteks tund) ja `date_trunc()` (kuu või päeva algus):

```sql
SELECT masin, round(avg(temperatuur), 1) AS keskmine
FROM kliima
WHERE time > now() - INTERVAL '5 minutes'
GROUP BY masin
```

Iga päring vajab **tokenit**. Kuni esimest administraatori tokenit pole, annab server selle igaühele, kes seda küsib. Seepärast avatakse port võrku alles pärast tokeni loomist ([Set up InfluxDB 3 Core](https://docs.influxdata.com/influxdb3/core/get-started/setup/)).

Grafana ühendub InfluxDB 3-ga kahel viisil: **SQL** kasutab gRPC protokolli, **InfluxQL** tavalist HTTP-d. InfluxQL-i päringu saab Grafanas koostada klikkides.

## 7. Vaikiv seade

Prometheus märkab vaikimist ise, sest ta teab, keda küsida: mõõdik `up` muutub nulliks. InfluxDB ei tea, et seade peaks saatma. Kui andur peatub, ei tule uusi ridu ja viga ei teki kuskil. Vaikimist näeb viimase mõõtmise ajast:

```sql
SELECT masin, max(time) AS viimane
FROM kliima GROUP BY masin ORDER BY viimane
```

Grafanas annab sama tulemuse alarm olekuga **No data** ([No data and error handling](https://grafana.com/docs/grafana/latest/alerting/fundamentals/alert-rule-evaluation/nodata-and-error-states/)).

Prometheus sobib serverite ja Kubernetese seireks. InfluxDB sobib seadmete ja andurite andmetele ning pikale ajaloole ([When not to use InfluxDB](https://www.stackhero.io/en-CA/services/InfluxDB/documentations/Introduction/When-not-to-use-InfluxDB)).

??? abstract "Kokkuvõte"
    | Mõiste | Lühidalt |
    |---|---|
    | aegrida | väärtused koos ajaga, regulaarne või ebaregulaarne |
    | küsimine ja saatmine | Prometheus küsib, seade saadab InfluxDB-le ise |
    | TICK ja TIG | Telegraf, InfluxDB, Chronograf, Kapacitor; praktikumis Telegraf, InfluxDB, Grafana |
    | silt ja väli | silt ütleb, mida mõõdeti, väli on mõõdetud väärtus |
    | punkt ja seeria | punkt on üks rida, seeria on graafikul üks joon |
    | reaprotokoll | `tabel,sildid väljad aeg` |
    | säilitusaeg | vanemad andmed kustuvad ja vanemaid ridu vastu ei võeta |
    | MQTT | andur avaldab teemasse, vahendaja edastab tellijale |
    | vaikiv seade | pull: `up == 0`, push: viimane aeg on vana |

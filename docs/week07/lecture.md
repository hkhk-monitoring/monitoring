---
tags:
  - Monitooring
  - Telegraf
  - InfluxDB
  - Loeng
---

# Loeng: teine kogumistee

N5-s ja N6-s käis Prometheus iga 15 sekundi järel node_exporteritelt mõõdikuid küsimas. Täna kogud sama mälunäidu teist teed pidi: masinas töötav Telegraf saadab mõõdikud ise InfluxDB andmebaasi. Mõõdik on sama, aga liikumise suund, andmete kuju ja päringukeel on teised.

??? abstract "Õpiväljundid"
    Pärast loengut ja praktikumi oskad:

    1. selgitada, mis vahe on küsimisel (pull) ja saatmisel (push) ning millal kumbagi kasutatakse;
    2. kirjeldada Telegrafi sisend- ja väljundpluginaid ning seadistada need konfiguratsioonifailis;
    3. lugeda InfluxDB reaprotokolli ja nimetada tabeli, siltide, väljade ja aja osa;
    4. küsida InfluxDB-st andmeid SQL-iga ja määrata andmebaasile säilitusaja;
    5. lisada InfluxDB Grafanasse teise andmeallikana ja võrrelda sama mõõdikut kahest allikast;
    6. selgitada, kuidas kummaski mudelis märgatakse, et masin on andmete saatmise lõpetanud.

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

## 2. Telegraf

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

## 3. Reaprotokoll

Telegraf saadab mõõdikud InfluxDB-le tekstina. Selle teksti vorming on **reaprotokoll** (line protocol) ja iga rida on üks mõõtmine ([Line protocol](https://docs.influxdata.com/influxdb3/core/reference/line-protocol/)):

```text
mem,host=proxmox2 available=1470000000i,used_percent=41.2 1764500000000000000
```

<figure markdown="span">
  ![Reaprotokolli rida jagatud neljaks osaks: tabel mem, sildid host=proxmox2, väljad available=1470000000i ja used_percent=41.2, aeg nanosekundites 1764500000000000000. Tabeli ja siltide vahel on koma, siltide ja väljade vahel tühik, väljade ja aja vahel tühik](../images/n07_reaprotokoll.svg)
  <figcaption>Joonis 7.2. Reaprotokolli osad (Talvik, 2026).</figcaption>
</figure>

??? note "Tabel 7.2. Reaprotokoll ja Prometheus"
    | Osa | Näide | Prometheuses |
    |---|---|---|
    | tabel (measurement) | `mem` | mõõdiku nime algus `node_memory_` |
    | sildid (tags) | `host=proxmox2` | sildid `{instance="…"}` |
    | väljad (fields) | `available=1470000000i` | iga väli on eraldi mõõdik, näiteks `node_memory_MemAvailable_bytes` |
    | aeg | nanosekundid alates 1970 | kogumise aeg millisekundites |

Prometheuses on igal mõõdikul üks väärtus. InfluxDB reas võib olla mitu välja, seega tuleb üks mälurida korraga koos kõigi mäluväärtustega. Täht `i` arvu lõpus tähendab täisarvu. Sildid on tekst, mille järgi otsitakse ja grupeeritakse, väljad on mõõdetud väärtused.

Reaprotokolli saab saata ka ilma Telegrafita, näiteks `curl`-iga. Praktikumis kirjutad ühe rea käsitsi ja vaatad, kuidas InfluxDB loob tabeli ise.

??? question "Kontrolli ennast"
    Kumb peaks olema silt ja kumb väli: masina nimi või protsessori kasutus protsentides?

    ??? success "Vastus"
        Masina nimi on silt, sest selle järgi otsitakse ja väärtusi on vähe. Protsessori kasutus on väli, sest see on mõõdetud arv ja muutub iga mõõtmisega.

## 4. InfluxDB 3 ja SQL

**InfluxDB** on aegridade andmebaas. Versioon 3 Core on avatud lähtekoodiga ja töötab ühe protsessina ([InfluxDB 3 Core](https://docs.influxdata.com/influxdb3/core/)). Andmed on andmebaasides, andmebaasis on tabelid. Tabel tekib esimese kirjutatud reaga ise, skeemi ei pea ette kirjeldama.

Päringukeel on **SQL**, sama keel, mida kasutatakse relatsioonilistes andmebaasides ([SQL](https://docs.influxdata.com/influxdb3/core/query-data/sql/)). Iga tabeli veerg `time` on mõõtmise aeg, sildid ja väljad on tavalised veerud:

```sql
SELECT host, round(avg(used_percent), 1) AS kasutus
FROM mem
WHERE time > now() - INTERVAL '5 minutes'
GROUP BY host
```

??? note "Tabel 7.3. Sama küsimus PromQL-is ja SQL-is"
    | Küsimus | PromQL | SQL |
    |---|---|---|
    | saadaval mälu igas masinas | `node_memory_MemAvailable_bytes` | `SELECT host, available FROM mem WHERE time > now() - INTERVAL '1 minute'` |
    | keskmine viimase 5 minuti jooksul | `avg_over_time(...[5m])` | `avg(...)` koos `WHERE time > now() - INTERVAL '5 minutes'` |
    | masina viimane mõõtmine | `timestamp(up)` | `SELECT host, max(time) FROM mem GROUP BY host` |

**Säilitusaeg** (retention period) ütleb, kui kaua andmeid hoitakse. InfluxDB 3-s määratakse see andmebaasi loomisel (`--retention-period 30d`), vanemad andmed kustutatakse ise. Prometheuses on säilitusaeg serveri käivitusvõti `--storage.tsdb.retention.time`, vaikimisi 15 päeva.

InfluxDB 3 nõuab igal päringul **tokenit**. Esimene token on administraatori token, mis luuakse käsuga `influxdb3 create token --admin` ja mida näidatakse ainult üks kord ([Admin token](https://docs.influxdata.com/influxdb3/core/admin/tokens/admin/)). Seda kasutavad praktikumis Telegraf (kirjutamiseks), Grafana ja käsurida (lugemiseks).

??? question "Kontrolli ennast"
    Miks ei ole InfluxDB-s vaja teha `CREATE TABLE mem`?

    ??? success "Vastus"
        Tabel tekib esimese reaprotokolli reaga. Rea tabeli nimi, sildid ja väljad määravad veerud.

## 5. Grafana: kaks andmeallikat

Grafana ei kogu andmeid, ta küsib neid andmeallikatelt. Teine andmeallikas lisatakse samamoodi failiga nagu N6-s. Tüüp on `influxdb` ja päringukeel `SQL` ([InfluxDB data source](https://grafana.com/docs/grafana/latest/datasources/influxdb/configure/)). Grafana loeb tokeni keskkonnamuutujast, mis tuleb Compose'i failis kaustast `saladus/`. Grafana seadistusfailid ([Provisioning](https://grafana.com/docs/grafana/latest/administration/provisioning/)) lubavad kirjet `${INFLUX_TOKEN}`.

Grafana SQL-päringus asendab makro `$__timeFilter(time)` töölaua ajavahemiku:

```sql
SELECT time, available FROM mem
WHERE host = 'proxmox2' AND $__timeFilter(time)
ORDER BY time
```

Kui samale töölauale panna Prometheuse ja InfluxDB paneel sama masina mäluga, on jooned peaaegu kattuvad. Mõlemad loevad sama väärtust failist `/proc/meminfo`, aga eri ajahetkedel.

## 6. Kuidas märgata, et masin vaikib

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

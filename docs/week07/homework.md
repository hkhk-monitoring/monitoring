---
tags:
  - Kodutöö
  - Monitooring
  - InfluxDB
---

# Kodutöö: ilm kolme aasta jooksul

Praktikumis olid näidisandmed ühe päeva kohta. Kodutöös laadid kolme aasta ilmaandmed ja leiad SQL-päringuga, kuidas temperatuur kuude kaupa muutub. Kodutöö on boonus. Tähtaja näed Classroom 50-s.

## Osa 1 · Andmed

Fail `bay-area-weather.lp` on kolme San Francisco lahe ääres oleva ilmajaama päevased andmed aastatest 2020–2022 ([Sample data](https://docs.influxdata.com/influxdb3/core/reference/sample-data/)). Temperatuur on Fahrenheiti kraadides (`temp_avg`), jaama nimi on silt `location`. Laadi see andmebaasi `naidis` samamoodi nagu praktikumi osas 4:

```bash
ssh proxmox1 'cd /tmp && curl -sSO https://docs.influxdata.com/downloads/bay-area-weather.lp'
ssh proxmox1 '. ~/prometheus/saladus/influx.env && curl -sS -w "%{http_code}\n" -X POST "localhost:8181/api/v3/write_lp?db=naidis&precision=auto" -H "Authorization: Bearer $INFLUX_TOKEN" --data-binary @/tmp/bay-area-weather.lp'
```

## Osa 2 · Päring

Kirjuta päring, mis näitab San Francisco iga kuu keskmise temperatuuri Celsiuse kraadides 2022. aastal, järjestatud kuu järgi, ühe komakohaga. Celsiuse valem on `(F - 32) * 5 / 9`, kuu alguse annab funktsioon `date_trunc('month', time)` ([Time and date functions](https://docs.influxdata.com/influxdb3/core/reference/sql/functions/time-and-date/)). Salvesta tulemus:

```bash
ssh proxmox1 "~/prometheus/iq query --database naidis \"<sinu päring>\"" > logid/n7-kuud.txt
```

## Osa 3 · Vastused

Vasta failis `BOONUS.md`:

1. Sinu päring.
2. Milline kuu oli kõige soojem?
3. Miks ei saanud neid andmeid kirjutada andmebaasi `seire`?

## Töö esitamine

```bash
git add BOONUS.md logid/n7-kuud.txt
git commit -m "Praktikum 7: kodutöö"
git push
```

Tulemuse näed Classroom 50-s.

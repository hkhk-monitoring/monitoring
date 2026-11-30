---
tags:
  - Kodutöö
  - Monitooring
  - Telegraf
---

# Kodutöö: üks agent, kaks teed

Praktikumis saatis Telegraf mõõdikud InfluxDB-sse. Telegraf oskab mõõdikud ka avaldada Prometheuse vormingus, nii et Prometheus saab neid küsida nagu node_exporterilt. Kodutöös lisad Telegrafile teise väljundi ja Prometheusele uue job'i. Kodutöö on boonus.

Eeldus on praktikumi osad 4 ja 5: Telegraf töötab `proxmox2`-s ja `proxmox3`-s. Tähtaja näed Classroom 50-s.

## Osa 1 · Teine väljund

Väljundplugin [prometheus_client](https://docs.influxdata.com/telegraf/v1/output-plugins/prometheus_client/) avab pordi, kus on mõõdikud Prometheuse vormingus. Lisa faili `konf/telegraf.conf` plokk:

```toml
[[outputs.prometheus_client]]
  listen = ":9273"
```

Lisa playbook'i `konf/telegraf.yml` ülesanne, mis avab tulemüüris pordi `9273/tcp`, nagu N5 playbook avas pordi 9100. Käivita playbook ja kontrolli:

```bash
ssh proxmox2 "curl -s localhost:9273/metrics | grep ^mem_available"
```

??? success "Oodatav tulemus"
    Rida `mem_available{host="..."}` ja arv. Sama Telegraf saadab andmed InfluxDB-sse ja avaldab need pordil 9273.

## Osa 2 · Prometheus küsib Telegrafilt

Lisa faili `konf/config/prometheus.yml` job `telegraf`, mille target'id on `proxmox2` ja `proxmox3` port 9273. Kopeeri fail `proxmox1`-sse ja taaskäivita Prometheus nagu N5-s.

Kontrolli Prometheuse lehel **Status → Target health**, et job `telegraf` on olekus `UP`. Kirjuta päring, mis näitab `mem_available` ja `node_memory_MemAvailable_bytes` samal graafikul.

## Osa 3 · Vastused

Vasta failis `BOONUS.md`:

1. Mis nime all on Telegrafi mälu mõõdik Prometheuses?
2. Mis vahe on sildil `host` ja sildil `instance` sama masina kohta?
3. Kumba teed valiksid 50 masinaga ettevõttes, kus Prometheus juba töötab, ja miks?

## Töö esitamine

Repositooriumis on muudetud `telegraf.conf`, `telegraf.yml`, `prometheus.yml` ja vastused `BOONUS.md`-s.

```bash
git add BOONUS.md konf
git commit -m "Praktikum 7: kodutöö"
git push
```

Tulemuse näed Classroom 50-s.

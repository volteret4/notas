---
title : "Seguir precios en Keepa: módulos Zigbee y la wantlist de Discogs"
slug : "keepa-zigbee-wantlist-discogs"
date : "2026-12-10"
image : ""
tags : ["keepa", "amazon", "discogs", "zigbee", "home assistant", "python"]
categories : ["scripts"]
description : "Un script que saca mi wantlist de Discogs y una lista de módulos Zigbee para cajetín, y genera una página con enlaces de Keepa y Amazon para añadir los seguimientos a mano, sin pagar la API de Keepa."
---

# Idea

Quería tener en [Keepa](https://keepa.com) avisos de precio para dos cosas:

- **Módulos Zigbee para meter dentro del cajetín** de enchufes e interruptores, y manejarlos desde Home Assistant.
- **Todos los discos de mi wantlist de Discogs**, con el mismo precio objetivo (20 €).

Lo ideal era un script que buscase los productos y los añadiese a seguimiento él solo.

Relacionado: [Tuya y Xiaomi en Home Assistant](/p/tuya-y-xiaomi-en-home-assistant/) y [presencia por Bluetooth en Home Assistant](/p/presencia-bluetooth-home-assistant/).

# Por qué no por la API

Keepa tiene API para buscar productos (`/search`) y para añadir seguimientos (`/tracking?type=add`), pero:

- Es **de pago y aparte** de la suscripción normal: unos 49 €/mes el plan más bajo.
- Los seguimientos que se crean por la API **no aparecen en la cuenta web** ni mandan correo. Los avisos solo se recogen por la propia API (webhook o `tracking?type=notification`).

Así que el script se queda en lo gratis: saca la lista de cosas a seguir y genera una página con los enlaces. El seguimiento lo añado a mano en Keepa y los avisos llegan por correo como siempre.

# Cambios

## El script

`~/Scripts/tools/keepa/keepa_enlaces.py`:

- Lee la wantlist con la API de Discogs (token en `.env` junto al script, `DISCOGS_TOKEN=...`). El usuario lo saca de `/oauth/identity`, así que no hace falta ponerlo.
- Para cada disco monta la búsqueda `artista título vinilo` (o `cd`, según el formato en Discogs). En los recopilatorios («Various») busca solo por el título.
- Para los módulos usa una lista fija de búsquedas: Sonoff ZBMINI R2 y ZBMINI-L2, Aqara T1 con y sin neutro, Moes, de 2 canales, de persiana, regulador y con medición de consumo.
- Genera `keepa.html` con un enlace a la búsqueda en Keepa (`https://keepa.com/#!search/9-<términos>`, 9 = amazon.es), otro a Amazon.es (en la sección de música para los discos) y otro a la ficha del disco en Discogs.
- Cada fila tiene una casilla «hecho» que se guarda en el `localStorage` del navegador, para ir por partes.

Solo necesita `requests`.

```python
#!/usr/bin/env python3
"""Genera una página HTML con enlaces de Keepa y Amazon para añadir seguimientos a mano
(sin la API de pago de Keepa):

  - módulos Zigbee para empotrar en el cajetín del enchufe/interruptor
  - todos los discos de la wantlist de Discogs, con el mismo precio objetivo

Cada fila tiene una casilla «hecho» que se recuerda en el navegador.
DISCOGS_TOKEN va en .env junto al script.

  ./keepa_enlaces.py --precio 20            # genera keepa.html y lo abre
  ./keepa_enlaces.py --precio 20 --no-abrir
"""

import argparse
import html
import os
import re
import subprocess
import time
from pathlib import Path
from urllib.parse import quote

import requests

DIR = Path(__file__).resolve().parent
DOMINIO = 9  # amazon.es en Keepa

ENCHUFES = [
    ("Sonoff ZBMINI-L2 (sin neutro)", "sonoff zbminil2"),
    ("Sonoff ZBMINI R2 (con neutro)", "sonoff zbmini r2"),
    ("Aqara Single Switch Module T1 (con neutro)", "aqara single switch module t1"),
    ("Aqara T1 sin neutro", "aqara switch module t1 no neutral"),
    ("Moes módulo interruptor Zigbee", "moes zigbee switch module"),
    ("Módulo Zigbee sin neutro genérico", "zigbee modulo interruptor sin neutro"),
    ("Módulo Zigbee 2 canales", "zigbee modulo interruptor 2 canales"),
    ("Módulo Zigbee persiana", "zigbee modulo persiana empotrable"),
    ("Regulador Zigbee empotrable", "zigbee dimmer modulo empotrable"),
    ("Mini relé Zigbee con medición de consumo", "zigbee mini rele medidor consumo"),
]


def cargar_env():
    f = DIR / ".env"
    if f.exists():
        for linea in f.read_text().splitlines():
            if "=" in linea and not linea.lstrip().startswith("#"):
                k, v = linea.split("=", 1)
                os.environ.setdefault(k.strip(), v.strip().strip("'\""))


def wantlist(token):
    s = requests.Session()
    s.headers.update({"Authorization": f"Discogs token={token}", "User-Agent": "keepa-enlaces/1.0"})
    usuario = s.get("https://api.discogs.com/oauth/identity", timeout=30).json()["username"]
    url, items = f"https://api.discogs.com/users/{usuario}/wants?per_page=100", []
    while url:
        r = s.get(url, timeout=30)
        if r.status_code == 429:
            time.sleep(60)
            continue
        r.raise_for_status()
        j = r.json()
        for w in j["wants"]:
            b = w["basic_information"]
            artista = ", ".join(re.sub(r"\s*\(\d+\)$", "", a["name"]) for a in b.get("artists", []))
            formatos = sorted({f["name"] for f in b.get("formats", [])})
            items.append({"id": b["id"], "artista": artista, "titulo": b["title"],
                          "año": b.get("year") or "", "formatos": formatos})
        url = j["pagination"]["urls"].get("next")
    items.sort(key=lambda d: (d["artista"].lower(), d["titulo"].lower()))
    return usuario, items


def enlaces(termino, amazon_cat=""):
    q = quote(termino)
    cat = f"&i={amazon_cat}" if amazon_cat else ""
    return (f'<a href="https://keepa.com/#!search/{DOMINIO}-{q}" target="_blank">Keepa</a> · '
            f'<a href="https://www.amazon.es/s?k={q}{cat}" target="_blank">Amazon</a>')


def fila(clave, celdas):
    tds = "".join(f"<td>{c}</td>" for c in celdas)
    return f'<tr data-k="{html.escape(clave)}"><td><input type="checkbox"></td>{tds}</tr>'


def generar(precio, usuario, discos):
    e = html.escape
    filas_enchufes = [fila(f"z:{t}", [e(n), enlaces(t)]) for n, t in ENCHUFES]
    filas_discos = []
    for d in discos:
        fmt = "vinilo" if "Vinyl" in d["formatos"] else ("cd" if "CD" in d["formatos"] else "")
        artista = "" if d["artista"].lower().startswith("various") else d["artista"]
        termino = f"{artista} {d['titulo']} {fmt}".strip()
        filas_discos.append(fila(f"d:{d['id']}", [
            f'<a href="https://www.discogs.com/release/{d["id"]}" target="_blank">{e(d["artista"])} – {e(d["titulo"])}</a>',
            e(str(d["año"])), e("/".join(d["formatos"])), enlaces(termino, "popular")]))
    return f"""<!DOCTYPE html>
<html lang="es"><head><meta charset="utf-8"><title>Keepa: seguimientos pendientes</title>
<style>
body{{font:15px/1.4 system-ui,sans-serif;max-width:1000px;margin:2em auto;padding:0 1em;background:#16181c;color:#ddd}}
a{{color:#7cb7ff}} table{{border-collapse:collapse;width:100%;margin-bottom:2em}}
td{{padding:.35em .6em;border-bottom:1px solid #2a2d33;vertical-align:top}}
tr.hecho{{opacity:.35}} .precio{{font-size:1.3em;color:#ffcf5c}} small{{color:#999}}
</style></head><body>
<h1>Seguimientos para Keepa</h1>
<p>Precio objetivo de los discos: <span class="precio">{precio:.2f} €</span>.
En Keepa: abre el producto → <i>Track product</i> → precio deseado en «Amazon» y «New» → <i>Start tracking</i>.
Marca la casilla al terminar; se recuerda en este navegador.</p>
<h2>Módulos Zigbee para cajetín</h2>
<p><small>Con neutro: ZBMINI R2, Aqara T1. Si en la caja no hay neutro: ZBMINI-L2 o un módulo «sin neutro».
Todos funcionan con Zigbee2MQTT/ZHA en Home Assistant.</small></p>
<table>{''.join(filas_enchufes)}</table>
<h2>Wantlist de {e(usuario)} ({len(discos)} discos)</h2>
<table>{''.join(filas_discos)}</table>
<script>
const K='keepa-hechos', h=new Set(JSON.parse(localStorage.getItem(K)||'[]'));
document.querySelectorAll('tr[data-k]').forEach(tr=>{{
  const c=tr.querySelector('input'), k=tr.dataset.k;
  c.checked=h.has(k); tr.classList.toggle('hecho',c.checked);
  c.onchange=()=>{{c.checked?h.add(k):h.delete(k); tr.classList.toggle('hecho',c.checked);
    localStorage.setItem(K,JSON.stringify([...h]));}};
}});
</script></body></html>
"""


def main():
    cargar_env()
    ap = argparse.ArgumentParser(description=__doc__, formatter_class=argparse.RawDescriptionHelpFormatter)
    ap.add_argument("--precio", type=float, default=20)
    ap.add_argument("--salida", default=str(DIR / "keepa.html"))
    ap.add_argument("--no-abrir", action="store_true")
    a = ap.parse_args()
    token = os.environ.get("DISCOGS_TOKEN")
    if not token:
        raise SystemExit(f"Falta DISCOGS_TOKEN en {DIR / '.env'}")
    usuario, discos = wantlist(token)
    Path(a.salida).write_text(generar(a.precio, usuario, discos))
    print(f"{a.salida}: {len(ENCHUFES)} búsquedas de módulos, {len(discos)} discos")
    if not a.no_abrir:
        subprocess.Popen(["xdg-open", a.salida], stdout=subprocess.DEVNULL, stderr=subprocess.DEVNULL)


if __name__ == "__main__":
    main()
```

## Uso

Genera la página y la abre en el navegador:

```bash
~/Scripts/tools/keepa/keepa_enlaces.py --precio 20
```

Sin abrirla:

```bash
~/Scripts/tools/keepa/keepa_enlaces.py --precio 20 --no-abrir
```

En cada fila: abrir el producto en Keepa → *Track product* → precio deseado en «Amazon» y «New» → *Start tracking* → marcar la casilla. Cuando cambie la wantlist se vuelve a generar; las casillas marcadas se conservan porque la clave es el id del disco en Discogs.

## Qué módulo elegir

- **Hay neutro en la caja:** ZBMINI R2 o Aqara T1 (con neutro). Además hacen de repetidor de la red Zigbee.
- **No hay neutro** (lo normal en cajas de interruptor antiguas): ZBMINI-L2 o un módulo «sin neutro». Estos no hacen de repetidor.

Todos funcionan con Zigbee2MQTT o ZHA.

# Deshacer

Borrar la carpeta del script (con su `.env` y la página generada):

```bash
rm -r ~/Scripts/tools/keepa
```

Los seguimientos ya añadidos se quitan desde la cuenta de Keepa, en *Tracking*.

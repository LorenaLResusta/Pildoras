---
title: "Subnetting IPv4"
weight: 30
bookToc: true
---

# Subnetting IPv4

**Duración:** 45 minutos · **Nivel:** básico-intermedio · **Necesitas:** papel y lápiz. Para comprobar tus resultados: `ipcalc` (`sudo apt install ipcalc`) o `python3`.

## Para qué sirve

Una dirección IPv4 tiene dos partes: la **red** (a qué «calle» pertenece) y el **host** (qué «portal» es). La **máscara** dice dónde acaba una y empieza la otra. Saber partir una red en trozos del tamaño justo es lo que te permite repartir direcciones en una empresa, diseñar VLAN, escribir reglas de cortafuegos y entender por qué dos equipos «no se ven».

Con un método fijo y cuatro números de memoria se calcula **a mano en menos de un minuto**.

{{< animacion titulo="Trocear una red: del /24 a subredes más pequeñas" alto="270" >}}
nodos:
  - {id: a, x: 320, y: 40, t: "192.168.1.0/24", sub: "256 direcciones · 254 hosts", w: 600, h: 42, c: 4}
  - {id: b1, x: 170, y: 120, t: "192.168.1.0/25", sub: "128 · 126 hosts", w: 290, h: 42, c: 1}
  - {id: b2, x: 470, y: 120, t: "192.168.1.128/25", sub: "128 · 126 hosts", w: 290, h: 42, c: 2}
  - {id: c1, x: 95, y: 200, t: ".0/26", sub: "64 · 62", w: 140, h: 42, c: 1}
  - {id: c2, x: 245, y: 200, t: ".64/26", sub: "64 · 62", w: 140, h: 42, c: 3}
  - {id: c3, x: 395, y: 200, t: ".128/26", sub: "64 · 62", w: 140, h: 42, c: 2}
  - {id: c4, x: 545, y: 200, t: ".192/26", sub: "64 · 62", w: 140, h: 42, c: 5}
  - {id: m, x: 320, y: 250, t: "", forma: texto, w: 620, h: 20}
pasos:
  - texto: "Partimos de una red `/24`: los 24 primeros bits son la red y quedan 8 para hosts → 2⁸ = **256 direcciones**. La primera es la de red y la última el *broadcast*: **254 hosts**."
    mostrar: [a, m]
    cambiar: {m: "Cada bit que añadimos a la máscara divide el bloque entre 2"}
  - texto: "Pasamos a `/25`: un bit más para red → **2 subredes** de 128 direcciones (126 hosts). La segunda empieza en el **.128**."
    mostrar: [b1, b2]
    resaltar: [b1, b2]
    cambiar: {m: "/25 → bloque de 128 → saltos de 128 (0, 128)"}
  - texto: "Con `/26` → **4 subredes** de 64 direcciones (62 hosts). Los bloques empiezan en 0, 64, 128 y 192."
    mostrar: [c1, c2, c3, c4]
    ocultar: [b1, b2]
    resaltar: [c1, c2, c3, c4]
    cambiar: {m: "/26 → bloque de 64 → saltos de 64 (0, 64, 128, 192)"}
  - texto: "Regla: **tamaño de bloque = 2^(32 − n)**. Hosts útiles = bloque − 2. Cada subred empieza en un **múltiplo** del tamaño de bloque."
    resaltar: [a]
    cambiar: {m: "/26 → 2^(32−26) = 64 · hosts = 64 − 2 = 62"}
{{< /animacion >}}

## 1. Lo mínimo para empezar

**La máscara y el prefijo.** `/26` significa «los 26 primeros bits son de red». En decimal con puntos:

| Prefijo | Máscara | Tamaño de bloque | Hosts útiles |
|---|---|---|---|
| `/24` | 255.255.255.0 | 256 | 254 |
| `/25` | 255.255.255.128 | 128 | 126 |
| `/26` | 255.255.255.192 | 64 | 62 |
| `/27` | 255.255.255.224 | 32 | 30 |
| `/28` | 255.255.255.240 | 16 | 14 |
| `/29` | 255.255.255.248 | 8 | 6 |
| `/30` | 255.255.255.252 | 4 | 2 |

Los valores `128, 192, 224, 240, 248, 252` salen de sumar bits desde la izquierda (`128`, `128+64`, `128+64+32`…). Apréndete esa fila: es la única memoria que hace falta.

**Tres direcciones especiales de cada subred:**

- **Dirección de red:** la primera (todos los bits de host a 0). No se asigna a ningún equipo.
- **Dirección de *broadcast*:** la última (todos los bits de host a 1). Llega a todos.
- **Hosts útiles:** todas las de en medio → `2^(32−n) − 2`.

{{< ilustra id="subred-bits" alt="La dirección 192.168.10.77 con prefijo 26. Los primeros 26 bits son de red y los 6 últimos de equipo. Con 6 bits hay 64 combinaciones, menos dos reservadas: 62 equipos." pie="El prefijo dice dónde está el corte entre red y equipo." >}}

## 2. El método rápido: «dada una IP, ¿cuál es su red?»

Ejemplo: **`192.168.10.77/26`**.

1. **Bloque:** `/26` → 64.
2. **Octeto «interesante»:** el último (porque `/26` cae dentro del 4.º octeto). Busca el **múltiplo de 64** que no pase de 77 → 0, 64, 128, 192 → **64**.
3. **Red:** `192.168.10.64`.
4. **Broadcast:** el siguiente bloque menos 1 → `128 − 1 =` **`192.168.10.127`**.
5. **Rango útil:** `192.168.10.65` – `192.168.10.126` → **62 hosts**.

Si el prefijo cae en el 3.º octeto, el método es igual pero el «salto» se aplica a ese octeto. Ejemplo: **`172.16.35.9/21`** → 21 = 8 + 8 + 5 → el 3.er octeto tiene 5 bits de red y salto `2^3 = 8`: múltiplos de 8 → 32 ≤ 35 < 40. Red **`172.16.32.0`**, broadcast **`172.16.39.255`**, rango `172.16.32.1 – 172.16.39.254` → **2046 hosts**.

{{< ilustra id="subred-saltos" alt="Con prefijo 26 las redes van de 64 en 64: 0, 64, 128 y 192. La dirección que acaba en 77 cae entre 64 y 128, así que su red es la 64 y su difusión la 127." pie="El 77 cae en el tramo que empieza en 64." >}}

> [!TIP]
> **Comprueba con una resta.** *Broadcast* menos red, más uno, tiene que dar el tamaño del bloque. En el ejemplo: 127 − 64 + 1 = 64. Si no cuadra, repasa el múltiplo.

## 3. Partir una red en subredes iguales

Necesitas **5 subredes** a partir de `192.168.1.0/24`:

1. ¿Cuántos bits? Busca la potencia de 2 que llegue a 5: `2³ = 8 ≥ 5` → **3 bits**.
2. Nuevo prefijo: `24 + 3 =` **`/27`** (bloque de 32, 30 hosts cada una).
3. Las subredes empiezan en los múltiplos de 32: `192.168.1.0`, `.32`, `.64`, `.96`, `.128`, `.160`, `.192`, `.224` (te sobran 3 para crecer).

## 4. Calcular qué prefijo necesita un número de equipos

«Necesito sitio para **50** equipos.» Busca el menor bloque cuyo `bloque − 2 ≥ 50`:

| Equipos | Bloque | Prefijo |
|---|---|---|
| hasta 2 | 4 | `/30` |
| hasta 6 | 8 | `/29` |
| hasta 14 | 16 | `/28` |
| hasta 30 | 32 | `/27` |
| hasta 62 | 64 | `/26` ← **50 equipos** |
| hasta 126 | 128 | `/25` |
| hasta 254 | 256 | `/24` |

Cuando las subredes tienen **tamaños distintos** (200, 100, 50 equipos y enlaces de 2), se reparten de **mayor a menor** sin solaparlas: eso es **VLSM**, y lo practicas con una red completa en la unidad 6 de [Planificación y administración de redes](https://lorenalresusta.github.io/Planificacion-Redes/).

## 5. Comprobar con una herramienta

```bash
ipcalc 192.168.10.77/26
python3 -c 'import ipaddress as i; n=i.ip_network("192.168.10.77/26", strict=False); print(n, n.broadcast_address, n.num_addresses-2)'
```

```text
192.168.10.64/26  192.168.10.127  62
```

{{< sabias titulo="Por qué se pierden dos direcciones en cada red" fuente="RFC 950 · Internet Standard Subnetting Procedure" url="https://www.rfc-editor.org/rfc/rfc950" >}}
La primera dirección de cada subred **identifica la red** y la última es el **broadcast**, por eso no se pueden asignar a equipos. Las redes `/31` (RFC 3021) son una excepción pensada para enlaces punto a punto: usan las dos direcciones, sin red ni broadcast.
{{< /sabias >}}

## Práctica guiada

{{< practica num="3" tipo="Guiada" duracion="30 min" nivel="2" entorno="Papel · ipcalc o python3" entrega="no" >}}

Resuelve **a mano** y comprueba después con `ipcalc`. Para cada IP calcula: **red, broadcast, rango útil y número de hosts**.

1. `192.168.1.130/25`
2. `10.0.0.77/28`
3. `172.20.200.5/22`
4. `192.168.0.200/30`

Después responde:

5. ¿Están `192.168.5.130` y `192.168.5.190` en la **misma red** con máscara `/26`?
6. ¿Y `192.168.5.60` con `192.168.5.70`, también con `/26`?
7. Escribe la máscara decimal de `/27`, `/21` y la prefijo de `255.255.255.240`.
8. ¿Qué prefijo necesitas para **300**, **60** y **1000** equipos?
9. **Reto.** Parte `10.10.0.0/16` en **6 subredes iguales**. ¿Qué prefijo usas? ¿Dónde empieza la cuarta?

<details>
<summary><strong>Ver soluciones</strong> (inténtalo antes)</summary>

1. Red `192.168.1.128`, broadcast `192.168.1.255`, rango `.129–.254`, 126 hosts.
2. Red `10.0.0.64`, broadcast `10.0.0.79`, rango `.65–.78`, 14 hosts.
3. Red `172.20.200.0`, broadcast `172.20.203.255`, rango `172.20.200.1 – 172.20.203.254`, 1022 hosts.
4. Red `192.168.0.200`, broadcast `192.168.0.203`, rango `.201–.202`, 2 hosts.
5. **Sí**: ambas están en el bloque `.128–.191` (red `192.168.5.128/26`).
6. **No**: `.60` está en `.0–.63` y `.70` en `.64–.127`.
7. `/27` = 255.255.255.224 · `/21` = 255.255.248.0 · 255.255.255.240 = `/28`.
8. 300 → `/23` (510 hosts) · 60 → `/26` (62) · 1000 → `/22` (1022).
9. 6 subredes → 3 bits (2³ = 8 ≥ 6) → `/19`. Bloque de 32 en el 3.er octeto; la cuarta (índice 3) empieza en `10.10.96.0/19`.

</details>

**Lista de comprobación:** tus resultados coinciden con `ipcalc` · sabes explicar por qué en el ejercicio 6 no hay comunicación directa (necesitan un router).

## Errores típicos

| Error | Cómo evitarlo |
|---|---|
| Asignar a un equipo la dirección de red o el *broadcast* | Hosts útiles = **bloque − 2**: empieza en red + 1 y acaba en broadcast − 1 |
| Calcular el salto en el octeto equivocado | Pregunta: ¿en qué octeto cae el prefijo? (`/8` → 1.º, `/16` → 2.º, `/24` → 3.º…) |
| Elegir `/27` para exactamente 30 equipos y luego añadir 1 | Deja **margen de crecimiento** (aprox. 20-30 %) |
| Solapar subredes en VLSM | Reparte de **mayor a menor** y anota dónde acaba cada una |

## Autoevaluación

{{< quiz >}}
- q: "¿Cuántos hosts útiles tiene una red `/27`?"
  options: ["32", "30", "28"]
  answer: 1
  explain: "2^(32−27) = 32 direcciones; menos red y broadcast = 30."
- q: "¿Cuál es la dirección de red de `192.168.10.77/26`?"
  options: ["192.168.10.0", "192.168.10.64", "192.168.10.77"]
  answer: 1
  explain: "El bloque es 64; el múltiplo de 64 que no pasa de 77 es 64."
- q: "¿Qué prefijo necesitas para 50 equipos?"
  options: ["/25", "/26", "/27"]
  answer: 1
  explain: "`/26` da 62 hosts útiles; `/27` solo 30."
- q: "¿Cuál es el *broadcast* de `10.0.0.64/28`?"
  options: ["10.0.0.79", "10.0.0.80", "10.0.0.78"]
  answer: 0
  explain: "El bloque es 16: la red 64 acaba en 79."
- q: "Dividir un `/24` en 4 subredes iguales da…"
  options: ["4 redes `/25`", "4 redes `/26`", "4 redes `/27`"]
  answer: 1
  explain: "4 = 2² → 2 bits más: 24 + 2 = `/26`."
{{< /quiz >}}

## Resumen

- **Bloque = 2^(32 − prefijo)** · **hosts = bloque − 2**.
- La red es el **múltiplo del bloque** más cercano por debajo de la IP; el broadcast, el siguiente múltiplo menos 1.
- Para N subredes iguales: busca `2^k ≥ N` y suma **k** bits al prefijo.
- Para N equipos: el menor bloque con `bloque − 2 ≥ N`.
- Comprueba siempre con `ipcalc`.

> [!TIP]
> **Ponte a prueba.** ¿Has terminado la píldora? Intenta ganar la medalla en el [juego](/subnetting-juego/): quiz, parejas y caza de errores.

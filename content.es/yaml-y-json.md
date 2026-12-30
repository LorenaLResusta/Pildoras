---
title: "YAML y JSON"
weight: 20
bookToc: true
---

# YAML y JSON

**Duración:** 35 minutos · **Nivel:** básico · **Necesitas:** una terminal Linux con `python3`; opcional: `jq` y `yamllint` (`sudo apt install jq yamllint python3-yaml`).

## Para qué sirve

Casi todo lo que vas a configurar como informático está escrito en **YAML** o **JSON**: los servicios de Docker Compose, los manifiestos de Kubernetes, los flujos de GitHub Actions, los *playbooks* de Ansible, el `package.json`, las respuestas de una API… Son dos formas de escribir **los mismos datos** (textos, números, listas y diccionarios), y casi todos los errores de configuración que verás son un **espacio de más**, una **coma de menos** o una **comilla** olvidada.

{{< animacion titulo="Los mismos datos, escritos en YAML y en JSON" alto="260" >}}
nodos:
  - {id: y, x: 150, y: 135, t: "YAML", sub: "nombre: web   ·   puertos: [80, 443]", w: 270, h: 60, c: 1}
  - {id: j, x: 490, y: 135, t: "JSON", sub: '{"nombre": "web", "puertos": [80, 443]}', w: 290, h: 60, c: 2}
  - {id: arb, x: 320, y: 40, t: "", forma: texto, w: 620, h: 20}
  - {id: r, x: 320, y: 195, t: "servicio", forma: etiqueta, c: 5}
  - {id: n, x: 220, y: 235, t: "nombre = «web»", forma: etiqueta, w: 140, h: 24, c: 3}
  - {id: p, x: 420, y: 235, t: "puertos = [80, 443]", forma: etiqueta, w: 160, h: 24, c: 3}
flechas:
  - {id: f1, de: r, a: n, sin: true}
  - {id: f2, de: r, a: p, sin: true}
pasos:
  - texto: "Esto es YAML: **indentación** para anidar, `clave: valor` y listas entre corchetes o con guiones."
    mostrar: [y, arb]
    cambiar: {arb: "Legible para personas · admite comentarios con #"}
  - texto: "Y esto es JSON: **llaves**, **comillas dobles** en todo y comas entre elementos. Más estricto y fácil de generar por programas."
    mostrar: [j]
    cambiar: {arb: "Estricto · sin comentarios · ideal para APIs"}
  - texto: "Los dos describen **el mismo árbol de datos**: un servicio con un nombre y una lista de puertos."
    mostrar: [r, n, p, f1, f2]
    resaltar: [r]
    cambiar: {arb: "Un diccionario con un texto y una lista"}
  - texto: "Por eso se puede convertir de uno a otro sin perder nada (YAML es casi un superconjunto de JSON). Cambia lo cómodo de escribirlo, no lo que significa."
    resaltar: [y, j]
{{< /animacion >}}

## 1. JSON en un minuto

```json
{
  "nombre": "web",
  "activo": true,
  "replicas": 3,
  "version": "1.4",
  "puertos": [80, 443],
  "limites": { "cpu": "500m", "memoria": "256Mi" },
  "comentario": null
}
```

Seis tipos de valor: **texto** (siempre entre comillas dobles), **número**, **`true`/`false`**, **`null`**, **lista** `[ ]` y **objeto** `{ }` con pares `"clave": valor`.

Reglas que rompen ficheros:

- Comillas **dobles**, nunca simples.
- **Sin coma final** después del último elemento.
- **No hay comentarios**.

Para verlo ordenado desde la terminal: `jq . fichero.json` (o `python3 -m json.tool fichero.json`). Para sacar un campo: `jq '.limites.cpu' fichero.json`.

## 2. YAML en cinco reglas

```yaml
# Esto es un comentario
nombre: web
activo: true
replicas: 3
version: "1.4"          # entrecomillado: es un texto, no el número 1,4
puertos:
  - 80
  - 443
limites:
  cpu: 500m
  memoria: 256Mi
descripcion: |
  Varias líneas
  respetando los saltos.
```

{{< ilustra id="yaml-sangria" alt="La sangría decide a quién pertenece cada línea. Con puertos dos espacios más adentro que web, los puertos son de web. Si puertos está al mismo nivel que web, ya no le pertenece." pie="Dos espacios de diferencia cambian el significado." >}}

1. **Se anida con espacios** (normalmente 2). **Nunca con tabuladores**: el fichero no es válido.
2. `clave: valor` — **un espacio después de los dos puntos**.
3. Una **lista** se escribe con un guion por elemento (`- `), o en una línea `[80, 443]`.
4. Los **comentarios** empiezan por `#`.
5. `|` conserva los saltos de línea de un texto largo; `>` los une en una sola línea.

### Trampas clásicas

| Escribes | YAML lo entiende como | Solución |
|---|---|---|
| `version: 3.10` | El número `3.1` (se pierde el cero) | `version: "3.10"` |
| `pais: NO` | `false` (en YAML 1.1 `no`, `yes`, `on`, `off` son booleanos: el «problema de Noruega») | `pais: "NO"` |
| `hora: 22:30` | A veces un número en base 60 | `hora: "22:30"` |
| `mensaje: hola: mundo` | Error: dos `:` seguidos | `mensaje: "hola: mundo"` |
| Mezclar 2 y 4 espacios | Error de indentación | Un solo estilo en todo el fichero |

{{< ilustra id="yaml-trampas" alt="Tres valores que YAML puede interpretar de otra manera: no puede acabar como falso, 3.10 como 3.1 y 012 como 10 u otro número. Con comillas se quedan como texto." pie="Ante la duda, comillas." >}}

> [!TIP]
> **Ante la duda, entrecomilla los textos.** `"3.10"`, `"NO"`, `"22:30"` son siempre textos.

## 3. Validar antes de usar

```bash
yamllint fichero.yaml                                   # estilo y errores de sintaxis
python3 -c 'import yaml,sys; yaml.safe_load(open(sys.argv[1])); print("YAML correcto")' fichero.yaml
jq . fichero.json > /dev/null && echo "JSON correcto"   # o: python3 -m json.tool fichero.json
```

Y para convertir de uno a otro con Python:

```bash
python3 -c 'import yaml,json,sys; print(json.dumps(yaml.safe_load(sys.stdin), indent=2))' < fichero.yaml
```

> [!TIP]
> **Convierte el YAML a JSON cuando no entiendas un error.** En JSON se ven las llaves y las comillas, y salta a la vista qué ha quedado dentro de qué.

## 4. Dónde te los vas a encontrar

| Herramienta | Fichero | Formato |
|---|---|---|
| Docker Compose | `compose.yaml` | YAML |
| Kubernetes | manifiestos `*.yaml` | YAML |
| GitHub Actions | `.github/workflows/*.yml` | YAML |
| Ansible | *playbooks* | YAML |
| Node.js / npm | `package.json` | JSON |
| Terraform / OpenTofu | `*.tf.json` (opcional), salidas `-json` | JSON |
| APIs web | respuestas y peticiones | JSON |

{{< caso titulo="Un espacio que paró un despliegue" fuente="Buenas prácticas de CI/CD" url="https://yamllint.readthedocs.io/" >}}
Un error de indentación de **un solo espacio** en un fichero de flujo de CI hace que una clave quede dentro de otra y la herramienta ignore parte de la configuración o falle con un mensaje confuso. Por eso los equipos pasan `yamllint` en un *pre-commit* o en el propio CI: es mucho más barato que depurar un despliegue.
{{< /caso >}}

## Práctica guiada

{{< practica num="2" tipo="Guiada" duracion="25 min" nivel="1" entorno="Terminal Linux · python3 · yamllint" entrega="no" >}}

1. **Arregla este JSON** (tiene tres errores). Guárdalo como `roto.json` y compruébalo con `jq .`:
   ```text
   {
     'nombre': "tienda",
     "puertos": [80, 443,],
     "debug": true   // solo en pruebas
   }
   ```
   *Pista:* comillas simples, coma final y comentario.
2. **Arregla este YAML** (cuatro errores). Guárdalo como `roto.yaml` y pásale `yamllint`:
   ```text
   servicio:
   	nombre: web
     puertos: [80, 443
     version: 3.10
     pais:NO
   ```
   *Pista:* tabulador, corchete sin cerrar, `3.10` sin comillas y falta el espacio tras los dos puntos.
3. **Convierte** `roto.yaml` ya corregido a JSON con la orden de Python de la sección 3.
4. **Escribe un `compose.yaml` mínimo** (un servicio `web` con la imagen `nginx:1.27`, el puerto `8080:80` y la variable de entorno `MODO=produccion`), valídalo con `yamllint` y, si tienes Docker, comprueba que se entiende con `docker compose config`.
5. **Reto.** Con `jq`, saca de este JSON la lista de nombres de los pods:
   ```json
   {"items":[{"metadata":{"name":"web-1"}},{"metadata":{"name":"web-2"}}]}
   ```
   *Pista:* `jq -r '.items[].metadata.name'`.

**Lista de comprobación:** los ficheros corregidos pasan `jq`/`yamllint` sin errores · la conversión a JSON conserva los datos · `version` sale como texto `"3.10"`.

## Errores típicos

| Mensaje | Qué ha pasado |
|---|---|
| `found character '\t' that cannot start any token` | Hay un **tabulador** en el YAML |
| `mapping values are not allowed here` | `:` en un sitio donde no toca (texto sin entrecomillar) |
| `did not find expected '-' indicator` | Los elementos de una lista no están alineados |
| `Expecting property name enclosed in double quotes` (JSON) | Comillas simples o coma final |
| `Expecting ',' delimiter` (JSON) | Falta una coma entre elementos |

## Autoevaluación

{{< quiz >}}
- q: "¿Cuál de estas cosas **no** se puede hacer en JSON?"
  options: ["Usar listas", "Poner comentarios", "Anidar objetos"]
  answer: 1
  explain: "JSON no admite comentarios. YAML sí, con `#`."
- q: "¿Cómo se indenta en YAML?"
  options: ["Con tabuladores", "Con espacios, sin mezclar estilos", "Da igual"]
  answer: 1
  explain: "Los tabuladores no son válidos en YAML."
- q: "`version: 3.10` en YAML se interpreta como…"
  options: ["El texto `3.10`", "El número `3.1`", "Un error"]
  answer: 1
  explain: "Es un número y pierde el cero final. Escribe `\"3.10\"`."
- q: "¿Qué comando valida que un fichero es JSON correcto?"
  options: ["`jq . fichero.json`", "`cat fichero.json`", "`ls fichero.json`"]
  answer: 0
  explain: "`jq` falla con un mensaje claro si el JSON no es válido."
- q: "Ante la duda sobre un valor de texto en YAML, lo más seguro es…"
  options: ["Ponerlo sin comillas", "Entrecomillarlo", "Escribirlo en mayúsculas"]
  answer: 1
  explain: "Entre comillas es siempre un texto."
{{< /quiz >}}

## Resumen

- **JSON:** estricto (comillas dobles, sin comas finales, sin comentarios). **YAML:** legible (indentación con espacios, `#`, listas con `-`).
- Los dos describen listas, diccionarios, textos, números, booleanos y `null`.
- **Valida siempre**: `jq .`, `yamllint`, `yaml.safe_load`.
- Entrecomilla lo que parezca un número, una hora o un booleano pero sea un texto.

> [!TIP]
> **Ponte a prueba.** ¿Has terminado la píldora? Intenta ganar la medalla en el [juego](/yaml-juego/): quiz, parejas y caza de errores.

---
title: "Wireshark: leer una captura"
weight: 40
bookToc: true
---

# Wireshark: leer una captura

**Duración:** 45 minutos · **Nivel:** básico-intermedio · **Necesitas:** una máquina Linux con Wireshark (`sudo apt install wireshark`; cuando pregunte si los usuarios no root pueden capturar, responde **Sí** y añade tu usuario al grupo con `sudo usermod -aG wireshark $USER`, cerrando sesión después).

> [!WARNING]
> **Captura solo en redes y equipos que sean tuyos o para los que tengas autorización.** Interceptar el tráfico de otras personas es delito. En las prácticas usaremos tu propio equipo.

## Para qué sirve

**Wireshark** es un analizador de protocolos: **escucha una interfaz de red** y te enseña cada paquete que pasa, descompuesto por capas. Es la herramienta con la que se descubre *por qué* una aplicación no conecta, qué manda realmente un programa a Internet o si un tráfico «raro» es un ataque. Quien sabe leer una captura **deja de adivinar** y empieza a ver.

{{< animacion titulo="El saludo en tres pasos de TCP (three-way handshake)" alto="250" >}}
nodos:
  - {id: cli, x: 90, y: 110, t: "Cliente", sub: "192.168.56.10", forma: pc, w: 130, h: 66, c: 1}
  - {id: srv, x: 550, y: 110, t: "Servidor web", sub: "192.168.56.20 : 80", forma: cilindro, w: 150, h: 80, c: 3}
  - {id: f, x: 320, y: 40, t: "", forma: texto, w: 600, h: 20}
  - {id: w, x: 320, y: 215, t: "", forma: texto, w: 620, h: 20}
pasos:
  - texto: "Antes de enviar una sola página web, el cliente y el servidor tienen que **ponerse de acuerdo** para abrir una conexión TCP. En Wireshark verás **tres paquetes seguidos**."
    mostrar: [cli, srv, f, w]
    cambiar: {w: "Filtro para verlo:  tcp.port == 80"}
  - texto: "**SYN**: el cliente pide abrir conexión y propone su número de secuencia inicial."
    cambiar: {f: "1 · Cliente → Servidor   [SYN]   Seq=0", w: "En Wireshark: Flags = SYN"}
    viaje: [{de: cli, a: srv, t: "SYN", c: 1}]
  - texto: "**SYN, ACK**: el servidor acepta (ACK) y propone el suyo (SYN)."
    cambiar: {f: "2 · Servidor → Cliente   [SYN, ACK]   Seq=0 Ack=1", w: "En Wireshark: Flags = SYN, ACK"}
    viaje: [{de: srv, a: cli, t: "SYN, ACK", c: 3}]
  - texto: "**ACK**: el cliente confirma. Conexión **establecida**."
    cambiar: {f: "3 · Cliente → Servidor   [ACK]   Seq=1 Ack=1", w: "En Wireshark: Flags = ACK"}
    viaje: [{de: cli, a: srv, t: "ACK", c: 2}]
  - texto: "Ahora sí viaja la petición (`GET / HTTP/1.1`) y la respuesta. Si ves muchos `SYN` sin `SYN, ACK`, el servidor no responde o un cortafuegos los descarta."
    cambiar: {f: "4 · GET / HTTP/1.1   →   200 OK", w: "SYN repetidos sin respuesta = puerto cerrado o filtrado"}
    viaje: [{de: cli, a: srv, t: "GET /", c: 5, dur: 800}, {de: srv, a: cli, t: "200 OK", c: 2, tras: 850, dur: 800}]
{{< /animacion >}}

## 1. La ventana de Wireshark

1. Abre Wireshark y **elige la interfaz** (`eth0`, `enp0s3`, `wlan0`, o `lo` para el tráfico interno de tu equipo). Pulsa la **aleta azul** para empezar a capturar y el **cuadro rojo** para parar.
2. La pantalla tiene tres paneles:

| Panel | Qué enseña |
|---|---|
| **Lista de paquetes** (arriba) | Una línea por paquete: nº, tiempo, origen, destino, protocolo, resumen |
| **Detalle** (centro) | El paquete seleccionado, **capa por capa** (Ethernet → IP → TCP → HTTP…) |
| **Bytes** (abajo) | El contenido en hexadecimal y texto |

{{< ilustra id="wireshark-ventana" alt="La ventana de Wireshark tiene tres paneles. Arriba, la lista de paquetes, uno por línea. En medio, el detalle del paquete elegido, por capas. Abajo, sus bytes en hexadecimal." pie="Se elige arriba, se despliega en medio y abajo están los bytes." >}}

3. Guarda la captura (`.pcapng`) para analizarla luego o enseñársela a alguien.

**En terminal**, la versión sin ventanas es `tshark`: `sudo tshark -i lo -f "port 8000" -c 20`.

## 2. Filtros: lo que más vale

Hay **dos tipos** y no se escriben igual:

| Tipo | Cuándo | Ejemplo |
|---|---|---|
| **Filtro de captura** | Antes de empezar: solo guarda lo que cumple | `port 80` · `host 192.168.56.20` |
| **Filtro de visualización** | Con la captura hecha: oculta lo que no te interesa (la barra verde de arriba) | `http` · `ip.addr == 192.168.56.20` |

Los de **visualización** son los que más usarás:

```text
ip.addr == 192.168.56.20          tráfico desde o hacia esa IP
ip.src == 10.0.0.5 && tcp.port == 443
tcp.flags.syn == 1 && tcp.flags.ack == 0     solo los SYN iniciales
dns                               consultas y respuestas DNS
icmp                              pings
http.request.method == "POST"     envíos de formularios
!arp && !mdns                     oculta el ruido
frame contains "password"         paquetes con ese texto
```

La barra se pone **verde** si el filtro es válido y **roja** si no.

**Truco imprescindible:** clic derecho sobre un paquete → **Seguir → Flujo TCP**. Te muestra la conversación entera (petición y respuesta) como texto legible.

> [!TIP]
> **Captura poco y con una pregunta.** Escribe qué quieres saber, empieza a capturar, repite el fallo una vez y para. Es más fácil leer 50 paquetes que 50 000.

## 3. Qué mirar en cada protocolo

| Protocolo | Qué buscar | Pista de problema |
|---|---|---|
| **ARP** | «¿Quién tiene la IP X?» → respuesta con la MAC | Sin respuesta: el equipo no está en la red |
| **ICMP** | `Echo request` / `Echo reply` (el *ping*) | Solo *request*: no hay respuesta o hay un cortafuegos |
| **DNS** | Consulta (`A example.com`) y respuesta con la IP | `NXDOMAIN` = no existe · sin respuesta = DNS caído |
| **TCP** | El saludo SYN → SYN,ACK → ACK; `RST` = conexión rechazada | Muchos `SYN` sin respuesta; `Retransmission` = pérdida |
| **HTTP** | Método, ruta, código (200, 301, 404, 500) | 4xx = error del cliente · 5xx = del servidor |

{{< ilustra id="wireshark-encapsular" alt="Un mensaje HTTP viaja metido en cuatro cajas: HTTP dentro de TCP, TCP dentro de IP e IP dentro de Ethernet. Wireshark las muestra en ese orden." pie="Cada capa mete a la anterior en su propia caja." >}}

> [!IMPORTANT]
> **HTTPS no se puede leer** (está cifrado): verás el saludo TLS y bytes ilegibles. Lo que se ve «en claro» en HTTP es justo la razón por la que **hay que usar HTTPS**.

{{< caso titulo="Un fallo que solo Wireshark encuentra" fuente="Wireshark User's Guide" url="https://www.wireshark.org/docs/wsug_html_chunked/" >}}
Una aplicación «tarda mucho en conectar» y los logs no dicen nada. Una captura muestra que el cliente hace una **consulta DNS** que no recibe respuesta, espera 5 segundos y **repite con otro servidor DNS**. El problema no era la aplicación, sino el primer servidor DNS configurado. Sin la captura se habría perdido horas tocando el programa.
{{< /caso >}}

## Práctica guiada

{{< practica num="4" tipo="Guiada" duracion="30 min" nivel="2" entorno="Linux · Wireshark · curl · python3" entrega="no" >}}

Todo en tu **propio equipo**, sin tocar la red de nadie.

1. **Ping a ti mismo.** Abre Wireshark, elige la interfaz **`lo`** y empieza a capturar. En una terminal: `ping -c 4 127.0.0.1`. Filtra por `icmp`. ¿Cuántos paquetes ves? ¿Qué diferencia hay entre *request* y *reply*?
2. **Un servidor web de juguete.** En una terminal, en una carpeta con cualquier fichero: `python3 -m http.server 8000`. Captura en `lo` con el filtro de captura `port 8000`.
3. **El saludo TCP.** Desde otra terminal: `curl http://127.0.0.1:8000/`. Localiza los **tres paquetes** SYN, SYN-ACK y ACK. Aplica `tcp.flags.syn == 1` para encontrar el primero.
4. **Sigue el flujo.** Clic derecho en un paquete HTTP → *Seguir → Flujo TCP*. ¿Qué cabecera `Server:` responde? ¿Qué código de estado?
5. **Un 404.** Haz `curl -i http://127.0.0.1:8000/no-existe` y localiza la respuesta con el filtro `http.response.code == 404`.
6. **DNS.** Cambia a tu interfaz principal (por ejemplo `enp0s3`) y ejecuta `dig example.com` (o `nslookup`). Filtra por `dns`: localiza la consulta y la respuesta, y la IP que devuelve.
7. **Reto.** Con `tshark`, cuenta los paquetes SYN de una captura guardada: `tshark -r captura.pcapng -Y "tcp.flags.syn==1 && tcp.flags.ack==0" | wc -l`.

**Lista de comprobación:** has localizado los tres paquetes del saludo TCP · el flujo TCP muestra la petición y la respuesta en texto · has visto una consulta DNS con su respuesta.

## Errores típicos

| Problema | Causa | Solución |
|---|---|---|
| «No hay interfaces para capturar» | Falta de permisos | Grupo `wireshark` y volver a iniciar sesión |
| No veo nada en `lo` | Estás capturando en otra interfaz | Elige la interfaz por la que pasa el tráfico |
| El filtro se pone rojo | Sintaxis incorrecta | Mira el ejemplo; `==` con dos signos, `&&` y `||` |
| Demasiado ruido | Muchos protocolos de fondo | `!arp && !mdns && !ssdp` o un filtro de captura |
| No leo el contenido de una web | Es HTTPS | Es lo esperado: está cifrado |

## Autoevaluación

{{< quiz >}}
- q: "¿Qué tres paquetes forman el saludo de TCP?"
  options: ["GET, 200, ACK", "SYN, SYN-ACK, ACK", "ARP, ICMP, DNS"]
  answer: 1
  explain: "El cliente envía SYN, el servidor responde SYN-ACK y el cliente confirma con ACK."
- q: "¿Cuál es un **filtro de visualización**?"
  options: ["`port 80`", "`tcp.port == 80`", "`host 10.0.0.1`"]
  answer: 1
  explain: "Los de visualización usan la sintaxis `protocolo.campo == valor`. `port 80` es de captura."
- q: "¿Para qué sirve «Seguir → Flujo TCP»?"
  options: ["Para ver la conversación completa como texto", "Para bloquear el tráfico", "Para guardar la captura"]
  answer: 0
  explain: "Reconstruye la petición y la respuesta de esa conexión."
- q: "Ves muchos `SYN` sin ningún `SYN, ACK`. ¿Qué pasa lo más probable?"
  options: ["El servidor no responde o el puerto está filtrado/cerrado", "La web va rápida", "Es tráfico cifrado"]
  answer: 0
  explain: "Nadie contesta al intento de conexión."
- q: "¿Por qué no puedes leer el contenido de una web con HTTPS?"
  options: ["Wireshark no funciona con Internet", "Porque va cifrado con TLS", "Porque es demasiado grande"]
  answer: 1
  explain: "Solo ves el saludo TLS y los datos cifrados."
{{< /quiz >}}

## Resumen

- Wireshark **captura** en una interfaz y **descompone** cada paquete por capas.
- **Filtro de captura** (antes, `port 80`) y **filtro de visualización** (después, `tcp.port == 80`).
- **Seguir → Flujo TCP** convierte una conexión en una conversación legible.
- Aprende a reconocer: ARP (quién tiene la IP), DNS (nombre → IP), el saludo TCP y los códigos HTTP.
- Captura **solo donde tengas permiso**.

> [!TIP]
> **Ponte a prueba.** ¿Has terminado la píldora? Intenta ganar la medalla en el [juego](/wireshark-juego/): quiz, parejas y caza de errores.

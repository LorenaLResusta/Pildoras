---
title: "SSH y claves"
weight: 10
bookToc: true
---

# SSH y claves

**Duración:** 40 minutos · **Nivel:** básico · **Necesitas:** dos máquinas Linux (o una máquina y una máquina virtual) con `openssh-client` y `openssh-server`.

## Para qué sirve

**SSH** (*Secure Shell*) te da una terminal en otro ordenador a través de la red, con todo el tráfico **cifrado**. Es la forma normal de administrar servidores, de subir código a GitHub y de que una herramienta (Ansible, un *runner* de CI) ejecute órdenes en una máquina remota. Sustituyó a `telnet`, que enviaba usuario y contraseña **en claro**.

Se puede entrar con contraseña, pero lo habitual (y lo más seguro) es entrar con un **par de claves**: una **privada**, que nunca sale de tu ordenador, y una **pública**, que dejas en el servidor. Sin contraseña que adivinar, no hay ataque de fuerza bruta que valga.

{{< animacion titulo="Cómo entra SSH con una clave, sin enviar ninguna contraseña" alto="260" >}}
nodos:
  - {id: cli, x: 90, y: 110, t: "Cliente", sub: "tiene la clave privada", forma: pc, w: 140, h: 68, c: 1}
  - {id: srv, x: 550, y: 110, t: "Servidor", sub: "tiene la clave pública", forma: cilindro, w: 150, h: 80, c: 3}
  - {id: ak, x: 550, y: 205, t: "~/.ssh/authorized_keys", forma: etiqueta, w: 190, h: 26, c: 5}
  - {id: m, x: 320, y: 40, t: "", forma: texto, w: 560, h: 20}
flechas:
  - {id: f1, de: cli, a: srv, sin: true, discont: true}
pasos:
  - texto: "Tú tienes la **clave privada**; el servidor tiene tu **clave pública** apuntada en `authorized_keys`. Se generaron a la vez y solo funcionan juntas."
    mostrar: [cli, srv, ak, f1, m]
    cambiar: {m: "Antes de nada: se cifra el canal y se comprueba la huella del servidor"}
  - texto: "El cliente dice: «quiero entrar como `lorena` y mi clave pública es esta»."
    cambiar: {m: "1 · El cliente ofrece su clave pública"}
    viaje: [{de: cli, a: srv, t: "clave pública", c: 1}]
  - texto: "El servidor busca esa clave en `authorized_keys`. Si está, **lanza un reto**: un dato aleatorio que solo el dueño de la privada sabrá firmar."
    cambiar: {m: "2 · El servidor envía un reto aleatorio"}
    resaltar: [ak]
    viaje: [{de: srv, a: cli, t: "reto", c: 3}]
  - texto: "El cliente **firma el reto con su clave privada** y devuelve la firma. La clave privada **no viaja nunca** por la red."
    cambiar: {m: "3 · El cliente devuelve el reto firmado"}
    resaltar: [cli]
    viaje: [{de: cli, a: srv, t: "firma", c: 1}]
  - texto: "El servidor comprueba la firma con la clave pública. Si encaja, **te deja pasar**. Nadie que escuche la red puede repetir el truco."
    cambiar: {m: "4 · Firma válida: acceso concedido"}
    resaltar: [srv]
    viaje: [{de: srv, a: cli, t: "bienvenido", c: 2}]
{{< /animacion >}}

## 1. Generar tu par de claves

En **tu ordenador** (el cliente):

```bash
ssh-keygen -t ed25519 -C "lorena@aula"
```

- `-t ed25519` elige un algoritmo moderno, corto y rápido. Es la opción recomendada hoy.
- `-C` es solo un comentario para que reconozcas la clave.
- Te pregunta dónde guardarla (acepta el valor por defecto, `~/.ssh/id_ed25519`) y una **frase de paso** (*passphrase*). **Ponla**: protege la clave privada si alguien roba el fichero.

```text
~/.ssh/id_ed25519       ← clave PRIVADA (permisos 600, no se comparte jamás)
~/.ssh/id_ed25519.pub   ← clave PÚBLICA (se puede enviar y publicar)
```

> [!WARNING]
> **La clave privada no se manda por correo, no se sube a GitHub, no se pega en un chat.** Si lo haces por error, genera un par nuevo y retira la pública de todos los sitios.

{{< ilustra id="ud05-ssh" alt="Un par de claves SSH. La privada se queda en tu equipo y no sale nunca. La pública se copia en GitHub. Al conectar, GitHub lanza un reto que solo puede resolver quien tiene la privada." pie="La pública se reparte; la privada no sale de tu equipo." >}}

## 2. Copiar la clave pública al servidor

```bash
ssh-copy-id usuario@192.168.56.20
```

Te pide la contraseña **por última vez** y añade tu clave pública al final del fichero `~/.ssh/authorized_keys` del usuario en el servidor. Después:

```bash
ssh usuario@192.168.56.20
```

Entras pidiendo solo la frase de paso (que se queda en tu equipo; el servidor no la ve).

### La primera vez: la huella del servidor

```text
The authenticity of host '192.168.56.20 (192.168.56.20)' can't be established.
ED25519 key fingerprint is SHA256:Qk3j…
Are you sure you want to continue connecting (yes/no/[fingerprint])?
```

{{< ilustra id="ssh-huella" alt="La primera vez, SSH enseña la huella del servidor y pregunta. Si dices que sí, la guarda en known_hosts. Las siguientes veces la compara: si coincide entra y si cambia avisa, porque puede ser otro equipo." pie="La huella es el DNI del servidor: se apunta la primera vez y se comprueba siempre." >}}

SSH te enseña la **huella** del servidor y la guarda en `~/.ssh/known_hosts` si dices `yes`. La próxima vez, si la huella **cambia**, te avisa con un enorme `WARNING: REMOTE HOST IDENTIFICATION HAS CHANGED`. Puede ser una reinstalación legítima… o alguien suplantando al servidor. Si no esperabas el cambio, **no sigas**.

## 3. Cómodo y seguro: `ssh-agent` y `~/.ssh/config`

Para no teclear la frase de paso en cada conexión, el **agente** la recuerda mientras dure tu sesión:

```bash
eval "$(ssh-agent -s)"
ssh-add ~/.ssh/id_ed25519
```

Y para no repetir usuario, IP y puerto, crea alias en `~/.ssh/config`:

```text
Host web
    HostName 192.168.56.20
    User usuario
    Port 22
    IdentityFile ~/.ssh/id_ed25519
```

Ahora basta con `ssh web`. El mismo alias funciona con `scp`, `sftp` y `rsync`.

> [!TIP]
> **Una clave por equipo.** Crea una en el portátil y otra en el ordenador de clase. Si pierdes uno, retiras solo esa clave y sigues trabajando con la otra.

## 4. Copiar ficheros y abrir túneles

```bash
scp informe.pdf web:/tmp/            # copiar un fichero al servidor
scp web:/var/log/syslog .            # traerse un fichero
ssh -L 8080:localhost:80 web         # túnel: tu puerto 8080 → el puerto 80 del servidor
```

Con el túnel abierto, `http://localhost:8080` en tu navegador te enseña la web que solo escucha en el servidor. Así se llega a paneles de administración sin exponerlos a Internet.

{{< ilustra id="ssh-tunel" alt="Un túnel SSH. La base de datos solo acepta conexiones desde el propio servidor. El túnel une el puerto 3307 de tu equipo con el 3306 del servidor y todo viaja cifrado por SSH." pie="Tu programa se conecta a su propio equipo y el túnel lo lleva hasta la base de datos." >}}

## 5. Dejar el servidor bien cerrado

Cuando las claves funcionan, **apaga las contraseñas**. En el servidor edita `/etc/ssh/sshd_config`:

```text
PasswordAuthentication no
PermitRootLogin no
PubkeyAuthentication yes
```

```bash
sudo sshd -t                     # comprueba que el fichero no tiene errores
sudo systemctl reload ssh        # aplica el cambio (en algunas distros, sshd)
```

> [!IMPORTANT]
> **No cierres la sesión que tienes abierta hasta haber probado otra nueva.** Si te equivocas, la sesión abierta es tu única forma de volver a entrar y arreglarlo.

{{< sabias titulo="GitHub usa exactamente esto" fuente="GitHub Docs · Connecting to GitHub with SSH" url="https://docs.github.com/en/authentication/connecting-to-github-with-ssh" >}}
Cuando haces `git clone git@github.com:…` o `git push` por SSH, GitHub aplica lo mismo que has visto: tú subes tu **clave pública** en *Settings → SSH and GPG keys* y tu cliente demuestra que tiene la privada. Para comprobarlo: `ssh -T git@github.com`.
{{< /sabias >}}

## Práctica guiada

{{< practica num="1" tipo="Guiada" duracion="25 min" nivel="1" entorno="2 máquinas Linux" entrega="no" >}}

Necesitas dos máquinas: **cliente** y **servidor** (pueden ser dos VM, o tu equipo y una VM).

1. **En el servidor**, instala el servicio y crea un usuario de prueba:
   ```bash
   sudo apt install openssh-server
   sudo adduser alumno
   ip -br a        # anota su IP
   ```
2. **En el cliente**, comprueba que entras con contraseña: `ssh alumno@IP-DEL-SERVIDOR`. Sal con `exit`.
3. **Genera el par** de claves con `ssh-keygen -t ed25519` (con frase de paso) y mira los dos ficheros creados con `ls -l ~/.ssh`. ¿Qué permisos tiene la privada?
4. **Copia la pública** con `ssh-copy-id alumno@IP`. En el servidor, mira `cat ~alumno/.ssh/authorized_keys`: ¿reconoces tu comentario?
5. **Crea un alias** `servidor` en `~/.ssh/config` y entra con `ssh servidor`.
6. **Cierra las contraseñas.** En el servidor, pon `PasswordAuthentication no`, comprueba con `sudo sshd -t` y recarga el servicio. *Sin cerrar la sesión actual*, abre otra terminal y entra de nuevo.
7. **Comprueba que el cierre funciona.** Desde el cliente: `ssh -o PubkeyAuthentication=no alumno@IP`. Debe responder `Permission denied (publickey)`.
8. **Reto.** Abre un túnel `-L 8080:localhost:80` hacia el servidor, instala `nginx` allí y abre `http://localhost:8080` en tu navegador.

**Lista de comprobación:** entras sin contraseña del usuario · la privada es `600` · con `PasswordAuthentication no` no se puede entrar con contraseña · el alias funciona.

## Errores típicos

| Síntoma | Causa | Arreglo |
|---|---|---|
| `Permission denied (publickey)` | La clave no está en el servidor, o está en otro usuario | `ssh-copy-id`, y revisar el usuario con el que entras |
| `WARNING: UNPROTECTED PRIVATE KEY FILE!` | La privada la puede leer otra gente | `chmod 600 ~/.ssh/id_ed25519` |
| Pide contraseña aunque has copiado la clave | Permisos del servidor: `~` o `~/.ssh` demasiado abiertos | `chmod 700 ~/.ssh && chmod 600 ~/.ssh/authorized_keys` |
| `Connection refused` | El servicio no está en marcha o hay un cortafuegos | `systemctl status ssh` · puerto 22 abierto |
| No sabes qué falla | — | Conecta con **`ssh -v`** (o `-vvv`): te cuenta cada paso |

## Autoevaluación

{{< quiz >}}
- q: "¿Qué fichero **no** debes compartir nunca?"
  options: ["`id_ed25519.pub`", "`id_ed25519`", "`known_hosts`"]
  answer: 1
  explain: "`id_ed25519` es la clave **privada**. La `.pub` se puede publicar."
- q: "¿Qué hace `ssh-copy-id usuario@servidor`?"
  options: ["Copia tu clave privada al servidor", "Añade tu clave pública a `authorized_keys` del servidor", "Crea un usuario nuevo en el servidor"]
  answer: 1
  explain: "Solo viaja la clave pública, y se apunta en `~/.ssh/authorized_keys`."
- q: "Al conectar con una clave, ¿viaja la clave privada por la red?"
  options: ["Sí, cifrada", "No: solo se envía una firma de un reto", "Solo la primera vez"]
  answer: 1
  explain: "El cliente firma un reto con la privada; el servidor lo verifica con la pública."
- q: "Aparece `REMOTE HOST IDENTIFICATION HAS CHANGED`. ¿Qué haces?"
  options: ["Borras `known_hosts` y sigues", "Compruebas por otra vía si el servidor se ha reinstalado antes de continuar", "Pones `StrictHostKeyChecking no` para siempre"]
  answer: 1
  explain: "Puede ser una suplantación. Verifica la huella antes de aceptarla."
- q: "Quieres desactivar las contraseñas en el servidor. ¿Qué es lo más prudente?"
  options: ["Reiniciar el servidor sin probar", "Mantener una sesión abierta y probar el acceso desde otra antes de cerrar", "Borrar `authorized_keys`"]
  answer: 1
  explain: "Si te equivocas, la sesión abierta te permite arreglarlo."
{{< /quiz >}}

## Resumen

- **Par de claves** = privada (secreta) + pública (compartible). `ssh-keygen -t ed25519`.
- La pública va a `~/.ssh/authorized_keys` del servidor (`ssh-copy-id`).
- Protege la privada con **frase de paso** y permisos `600`.
- `~/.ssh/config` para alias; `ssh-agent` para no repetir la frase.
- En el servidor: `PasswordAuthentication no`, `PermitRootLogin no`, y **prueba antes de cerrar**.

> [!TIP]
> **Ponte a prueba.** ¿Has terminado la píldora? Intenta ganar la medalla en el [juego](/ssh-juego/): quiz, parejas y caza de errores.

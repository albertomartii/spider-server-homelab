# spider-server_S

Home lab doméstico montado sobre un portátil antiguo, con filtrado de publicidad y rastreadores en toda la red, acceso privado desde fuera de casa y una familia de servicios propios (mapa colaborativo, visor de noticias y comunicaciones en campo) pensados para ejecutarse en hardware modesto.

> **Por qué «spider»:** el proyecto nace de la idea de una red en malla como una tela de araña, y el servidor es la araña que conecta a todos. Todo lo que pertenece a este proyecto lleva el prefijo `spider-`.

Última actualización: diciembre de 2026.

---

## Estado del proyecto

| Componente | Estado |
|---|---|
| Servidor Ubuntu Server en portátil antiguo | Funcionando |
| Filtrado DNS con AdGuard Home | Funcionando |
| Acceso privado desde fuera de casa con Tailscale | Funcionando |
| Mapa colaborativo (`mapa/`) | Diseñado: esquema de datos y API cerrados, prototipo pendiente |
| Visor de noticias con aviso de sesgo (`noticias/`) | Diseñado |
| Chat y posiciones en campo con Meshtastic (`chat/`) | Diseñado, independiente del servidor |
| Vigilante de AdGuard (detección de consultas anómalas) | Planificado |
| Rack de móviles como nodos de cómputo | En preparación |

---

## Qué hay montado

### Hardware y sistema operativo
- **Servidor (`spider-server`):** portátil Asus con procesador Intel Pentium y 2 GB de RAM, que corre las 24 horas con la tapa cerrada.
- **Sistema:** Ubuntu Server. El equipo empezó con Arch Linux (i3 + Xorg, sin entorno de escritorio por las limitaciones de memoria) y se migró a Ubuntu Server para tener soporte a largo plazo.
- **Red:** conexión inalámbrica con IP fija configurada con netplan; el paso a cable está previsto.
- **Consumo de recursos:** todo el diseño parte de que la máquina es limitada, así que se prefieren servicios ligeros (SQLite, procesos únicos, clientes que hacen el trabajo visual).

### Red y privacidad
- **AdGuard Home** actúa como servidor DNS y bloquea dominios de publicidad y rastreo. El router del operador no permite cambiar el DNS que reparte, así que el filtrado se activa dispositivo a dispositivo, y las reglas se pueden ajustar por cliente.
- **Tailscale** da acceso privado al servidor desde fuera de casa. Se descartó WireGuard puro porque el acceso directo depende de tener IP pública (hay conexiones detrás de CGNAT), y Tailscale lo resuelve sin abrir puertos.
- **Principio:** los servicios internos solo son alcanzables dentro de la VPN; sin ella, no existen para nadie.

### Servicios

**Mapa colaborativo (`mapa/`)** — Un mapa compartido, tipo Google Maps modificado, donde un grupo de unas 14 personas crea rutas, checkpoints y zonas de aviso de clase A y B, y ve la posición de los demás. Todo se guarda en el servidor y se edita a la vez.
- PWA con Leaflet y tres pantallas separadas (Mapa, Lista y Ajustes), sin nada superpuesto al mapa.
- Backend previsto con FastAPI y SQLite, con WebSockets para el tiempo real.
- Los colores de los avisos los decide el cliente, así que el servidor solo guarda la clase, no imágenes.
- Todos los usuarios pueden editar todo (grupo de confianza); el borrado es lógico, para poder recuperar elementos, y las zonas de aviso no caducan solas.
- La posición de cada persona es la del GPS de su propio móvil.

**Visor de noticias (`noticias/`)** — Un mapa de avisos («!») con noticias relevantes de ciberseguridad, conflictos, geopolítica, legislación sobre automoción y mercados, a nivel global y nacional o autonómico.
- Imparcialidad entendida como transparencia: lista blanca de fuentes elegida a mano, etiqueta de sesgo por fuente (con su origen), varias fuentes por aviso y aviso explícito cuando solo hay una o todas se inclinan al mismo lado.
- Solo se guardan titular y enlace. Los avisos llegan por un bot de Telegram.

**Comunicación en campo (`chat/`)** — Chat de grupo y posiciones por malla LoRa con **Meshtastic** (placas Heltec V3 en la banda legal de 868 MHz), sin depender del servidor ni de cobertura. El servidor queda como espectador opcional.

**Vigilante de AdGuard** — Un pequeño servicio que usa la API de AdGuard para detectar dispositivos con consultas inusuales y avisar en el móvil.

### Nodos de cómputo con móviles
Se está montando un rack con móviles antiguos como nodos de cómputo, con **Termux** como entorno. La idea es que cada servicio corra en un móvil (más potente que el portátil) y el servidor haga de puerta de entrada y reparta las conexiones, con todo comunicado por Tailscale.

---

## Arquitectura

```
                      Internet
                          │
                   Router doméstico
                          │
        ┌─────────────────┴──────────────────┐
        │          spider-server             │
        │  Ubuntu Server · AdGuard Home      │
        │  Tailscale · puerta de entrada     │
        └───────┬────────────────┬───────────┘
                │ Tailscale      │ Tailscale
        ┌───────┴──────┐  ┌──────┴───────┐
        │ Móvil nodo A │  │ Móvil nodo B │   (Termux)
        │ mapa/        │  │ noticias/    │
        └──────────────┘  └──────────────┘

   Fuera de cobertura:  Meshtastic (LoRa 868 MHz) ← independiente del servidor
```

---

## Decisiones de diseño

- **Imparcialidad visible, no prometida:** ninguna fuente es neutral del todo, así que el sistema enseña de dónde viene cada dato y qué inclinación declara.
- **Sin dependencia del servidor en campo:** la comunicación crítica va por Meshtastic, que funciona sin red.
- **Hecho para hardware limitado:** el cliente hace el trabajo visual y el servidor solo sirve datos.
- **Un servicio por nodo:** no se balancea la carga entre móviles, porque los servicios guardan datos en SQLite con un único dueño.
- **Seguridad primero:** acceso solo por VPN, avisos de peligro que no caducan solos y secretos fuera del repositorio.

---

## Estructura del repositorio

```
spider-server_S/
├── infra/     Configuración y plantillas del servidor y de la red
├── mapa/      Mapa colaborativo (backend y PWA)
├── noticias/  Visor de noticias y bot de Telegram
└── chat/      Notas sobre la malla Meshtastic
```

---

## Seguridad y privacidad

- Los secretos (tokens, claves, configuraciones con contraseñas) no se suben al repositorio.
- El registro de consultas de AdGuard es información personal de quienes usan el servidor, y se trata como tal.
- Los servicios no se exponen a internet: solo se accede a ellos a través de Tailscale.

---

## Proyectos relacionados

- **Home lab securizado:** este repositorio es la parte de servidor y servicios de ese proyecto. [Home lab](ENLACE_PENDIENTE)
- **RutApp:** PWA de mapas compartidos para excursiones, con el mismo enfoque que el mapa colaborativo (Leaflet, puntos de interés y avisos por zona). [RutApp](ENLACE_PENDIENTE)
- **Asistente de voz con ESP32:** mini-asistente que usa el mismo portátil como equipo base. [Asistente de voz](ENLACE_PENDIENTE)
- **Trading Alert Bot:** comparte el patrón de avisos por Telegram que usa el visor de noticias. [Trading Alert Bot](ENLACE_PENDIENTE)
- **Móvil seguro:** proyecto de móvil anti-espionaje que comparte la idea de privacidad y red de confianza. [Móvil seguro](ENLACE_PENDIENTE)

---

## Autor

Alberto ([@albertomartii](https://github.com/albertomartii)), estudiante de Desarrollo de Aplicaciones Web.

## Licencia

Pendiente de elegir.

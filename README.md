# Red empresarial multiprotocolo en Cisco Packet Tracer

Proyecto final del curso de Redes: una red con **13 routers, 4 switches de capa 3 y 11 switches de acceso** que integra tres protocolos de enrutamiento con redistribución entre ellos, 17 VLANs, tres formas de enrutamiento entre VLANs, DHCP, telefonía IP, servidores DNS, web, correo y FTP, acceso por SSH, NAT y 10 listas de control de acceso.

**Autor:** Jónatan Arauz Jarquín (proyecto individual) · **Herramienta:** Cisco Packet Tracer 8.2.2

| | |
|---|---|
| [`red-empresarial.pkt`](red-empresarial.pkt) | La topología completa, con las ACL y el NAT. Se abre con Packet Tracer 8.2 o superior. |
| [`configs/`](configs) | La `running-config` de los 28 equipos de red en texto plano, para leerla sin abrir Packet Tracer. |

## Topología

```mermaid
flowchart LR
  subgraph EXT["Internet simulada · OSPF 1"]
    R51[Router5-1] --- R52[Router5-2]
    R52 --- V200["VLAN 200 · 200.10.82.0/24<br/>Web redes.com .100 · DNS .150"]
    R52 --- V40["VLAN 40 · 200.10.40.0/24"]
  end
  ISP((ISP)) ---|41.41.82.0/30| R51
  ISP ---|210.10.82.0/30<br/>ruta por defecto + NAT| C[central]

  subgraph OSPF["OSPF 1"]
    C ---|1.1.1.0/30| R2
    R2 ---|1.32.82.0/30| R3
    R3 ---|1.39.82.0/30| R31[R3-1<br/>router-on-a-stick]
    R2 ---|1.33.82.0/30| M1[M1 · capa 3]
    R3 ---|1.31.82.0/30| R4
  end
  R31 --- V21["VLAN 21–24 · 192.82.21–24.0/24<br/>voz VLAN 100 · nativa 89<br/>correo, FTP, archivos, 2 teléfonos IP"]
  M1 --- V19["VLAN 19 y 20 · 192.82.19–20.0/24<br/>M2 · M3"]

  subgraph EIGRP["EIGRP 100"]
    C ---|2.2.2.0/30| R1
    R1 ---|1.34.82.0/30| MM[mm · capa 3]
    C ---|1.35.82.0/30| R10
    R10 ---|1.37.82.0/30| LEG[LEGACY]
  end
  R2 ---|1.36.82.0/30| R10
  MM --- V4["VLAN 4 y 5 · 192.82.4–5.0/24"]
  LEG --- V6["VLAN 6–9 · 192.168.6–9.0/24<br/>una interfaz física por VLAN"]

  subgraph RIP["RIP v2"]
    R4 ---|1.30.82.0/30| R5
    R5 ---|1.20.82.0/30| R6
  end
  R6 --- V30["VLAN 30 · 192.82.30.0/24<br/>servidorvlan30.redes.com"]
  C ---|192.82.90.0/30| SSH[Laptop de administración<br/>SSH]
```

## Enrutamiento

| Dominio | Equipos | Detalle |
|---|---|---|
| **OSPF 1** (área 0) | central, R2, R3, R3-1, R4, R10, M1 | Núcleo de la red interna |
| **EIGRP 100** | central, R1, R10, mm, LEGACY | |
| **RIP v2** | R4, R5, R6 | |
| **OSPF 1** (externo) | ISP, Router5-1, Router5-2 | Lado "internet" con los servidores públicos |
| **Estáticas** | central, ISP | Ruta por defecto de central hacia el ISP; el ISP regresa con estáticas a las redes internas |

**Redistribución:**
- **R10:** OSPF ↔ EIGRP, en los dos sentidos. En EIGRP con métrica `10000 100 255 1 1500`.
- **R4:** OSPF ↔ RIP. En RIP con métrica 1.
- **central:** la ruta estática por defecto se redistribuye en EIGRP.
- **ISP:** sus rutas estáticas se redistribuyen en su OSPF, para que Router5-x sepa volver a la red interna.

## VLANs y enrutamiento entre VLANs

La red usa las **tres formas** de enrutar entre VLANs:

| Forma | Equipo | VLANs | Redes |
|---|---|---|---|
| Router-on-a-stick (subinterfaces 802.1Q) | R3-1 | 21, 22, 23, 24, voz 100; nativa 89 | 192.82.21–24.0/24, 192.82.100.0/24 |
| Router-on-a-stick | Router5-2 | 40, 200 | 200.10.40.0/24, 200.10.82.0/24 |
| SVI en switch de capa 3 (`ip routing`) | M1 | 19, 20 | 192.82.19–20.0/24 |
| SVI en switch de capa 3 | mm | 4, 5 | 192.82.4–5.0/24 |
| *Legacy*: una interfaz física del router por VLAN | LEGACY | 6, 7, 8, 9 | 192.168.6–9.0/24 |

Las VLANs se distribuyen con **VTP** desde un switch servidor. Los enlaces entre switches son **troncales 802.1Q** con la VLAN nativa 89, y los switches tienen enlaces redundantes que resuelve STP.

## Servicios

| Servicio | Dónde | Detalle |
|---|---|---|
| **DHCP** | R1 (VLAN 4, 5), R2 (VLAN 19, 20), R3-1 (VLAN 21–24 y 100) | Los switches de capa 3 lo reenvían con `ip helper-address`. Cada pool entrega puerta de enlace y DNS `200.10.82.150`. |
| **DNS** | 200.10.82.150 | Resuelve el dominio `redes.com` |
| **Web** | redes.com, 200.10.82.100 | |
| **Correo (SMTP/POP3)** | Servidor de correo, VLAN 24 | Usuarios `majid1@redes.com` y `majidj2@redes.com` |
| **FTP** y **archivos** | VLAN 23 y VLAN 22 | |
| **Telefonía IP** | R3-1 (`telephony-service`) | 2 teléfonos Cisco 7960 en la VLAN de voz 100, extensiones 201 y 202 |
| **SSH** | central | Acceso de administración desde la red 192.82.90.0/30; las líneas VTY solo aceptan SSH |
| **NAT con sobrecarga (PAT)** | central | Las redes internas salen al ISP con la IP de `Serial0/0/1` |

## Listas de control de acceso

| # | Requisito | ACL | Dónde se aplica |
|---|---|---|---|
| 1 | Bloqueo total de un usuario de la VLAN 6 al servidor web 200.10.82.100 | 100 (extendida) | LEGACY, `Ethernet0/1/0` in |
| 2 | Un usuario de la VLAN 7 no puede hacer ping al servidor DNS, pero el DNS sí a él | 107 (`icmp echo`) | LEGACY, `Ethernet0/3/0` in |
| 3 | La zona RIP (192.82.30.0/24) y el servidor web no pueden hacerse ping en ninguna dirección | 102 | R6, `FastEthernet0/0` in |
| 4 | Un usuario de la VLAN 20 no puede usar FTP (puerto 21) | 103 | M1, `Vlan20` in |
| 5 | NAT con sobrecarga en central | 1 (estándar) | central, `ip nat inside source list 1 … overload` |
| 6 | Bloquear el envío de correo (SMTP, puerto 25) a un usuario de la VLAN 4 y otro de la VLAN 5 | 130 | mm, `Vlan4` y `Vlan5` in |
| 7 | Un usuario de la VLAN 19 no puede consultar el DNS (UDP 53) | 106 | M1, `Vlan19` in |
| 8 | Un usuario de la VLAN 7 no puede abrir el servidor web (TCP 80) | 107 | LEGACY, `Ethernet0/3/0` in |
| 9 | *Propia:* un usuario de la VLAN 8 no puede hacer ping a servidorvlan30.redes.com, pero el servidor sí a él | 118 (`icmp echo`) | LEGACY, `FastEthernet0/0` in |
| 10 | *Propia:* bloqueo total de un usuario de la VLAN 21 a un usuario de la VLAN 40 | 151 | R3-1, `FastEthernet0/1.21` in |

Todas las ACL extendidas se aplican **de entrada en la interfaz más cercana al origen**, para descartar el tráfico antes de que recorra la red, y terminan con `permit ip any any` para no cortar el resto del tráfico.

## Direccionamiento

**Enlaces punto a punto (/30)**

| Red | Extremos |
|---|---|
| 1.1.1.0/30 | central S0/0/0 `.1` ↔ R2 S0/0/0 `.2` |
| 2.2.2.0/30 | central S0/1/0 `.2` ↔ R1 S0/1/0 `.1` |
| 1.35.82.0/30 | central S0/1/1 `.2` ↔ R10 S0/1/1 `.1` |
| 210.10.82.0/30 | central S0/0/1 `.1` ↔ ISP S0/0/1 `.2` |
| 192.82.90.0/30 | central Fa0/0 `.1` ↔ laptop SSH `.2` |
| 1.32.82.0/30 | R2 S0/1/0 `.1` ↔ R3 S0/1/0 `.2` |
| 1.33.82.0/30 | R2 Fa0/1 `.1` ↔ M1 Fa0/1 `.2` |
| 1.36.82.0/30 | R2 S0/0/1 `.2` ↔ R10 S0/0/1 `.1` |
| 1.34.82.0/30 | R1 Fa0/1 `.2` ↔ mm Fa0/1 `.1` |
| 1.37.82.0/30 | R10 S0/0/0 `.1` ↔ LEGACY S0/0/0 `.2` |
| 1.39.82.0/30 | R3 S0/0/1 `.2` ↔ R3-1 S0/0/1 `.1` |
| 1.31.82.0/30 | R3 S0/0/0 `.1` ↔ R4 S0/0/0 `.2` |
| 1.30.82.0/30 | R4 S0/2/0 `.1` ↔ R5 S0/2/0 `.2` |
| 1.20.82.0/30 | R5 S0/2/1 `.2` ↔ R6 S0/2/1 `.1` |
| 41.41.82.0/30 | ISP S0/0/0 `.1` ↔ Router5-1 S0/0/0 `.2` |
| 40.40.82.0/30 | Router5-1 S0/0/1 `.1` ↔ Router5-2 S0/0/1 `.2` |

**Redes de usuarios (/24).** La puerta de enlace siempre es la `.1`.

| VLAN | Red | Puerta de enlace en | Direcciones |
|---|---|---|---|
| 4, 5 | 192.82.4.0, 192.82.5.0 | mm | DHCP (R1) |
| 6, 7, 8 | 192.168.6.0 – 192.168.8.0 | LEGACY | Estáticas: PC `.10` |
| 9 | 192.168.9.0 | LEGACY | servidorvlan9.redes.com `.90` |
| 19, 20 | 192.82.19.0, 192.82.20.0 | M1 | DHCP (R2) |
| 21–24 | 192.82.21.0 – 192.82.24.0 | R3-1 | DHCP (R3-1) |
| 100 (voz) | 192.82.100.0 | R3-1 | DHCP (R3-1) |
| 30 | 192.82.30.0 | R6 | PC `.10`, servidorvlan30.redes.com `.20` |
| 40 | 200.10.40.0 | Router5-2 | Laptop `.10` |
| 200 | 200.10.82.0 | Router5-2 | Web `.100`, DNS `.150` |

Los enlaces entre routers usan direcciones como `1.x.82.0/30`, que en internet son públicas. En este laboratorio solo identifican cada enlace; en una red real irían en un rango privado.

## Cómo probarlo

1. Abrí `red-empresarial.pkt` con Cisco Packet Tracer 8.2 o superior.
2. Esperá a que los enlaces se pongan en verde y a que converjan los protocolos. En el modo *Realtime* tarda alrededor de un minuto; con **Fast Forward Time** es más rápido.
3. Algunas pruebas:
   - `show ip route` en **R3**: rutas `O` (OSPF) y `O E2` (las que llegan redistribuidas desde EIGRP y RIP). En **R1**: rutas `D` y `D EX`.
   - `show ip nat translations` en **central**, después de un ping desde una PC interna al servidor web.
   - `show access-lists` en **LEGACY**, **M1**, **mm**, **R6** o **R3-1**: los contadores de coincidencias suben con cada prueba bloqueada.
   - Desde una PC de la VLAN 4: `ipconfig /renew` recibe la dirección por DHCP, y `http://redes.com` abre la página.
   - Una llamada entre las extensiones 201 y 202.

> Las contraseñas que aparecen en las notas del archivo `.pkt` son solo del laboratorio. En las configuraciones de `configs/` se reemplazaron por `<omitida>`.

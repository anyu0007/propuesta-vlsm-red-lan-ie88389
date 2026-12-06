# Propuesta de optimización del direccionamiento de la red LAN mediante subnetting VLSM para mejorar la administración de la I.E. N.° 88389 “Juan Valer Sandoval”, Nuevo Chimbote, 2026

Repositorio de respaldo correspondiente a la simulación lógica del Proyecto de Mejora desarrollado para la **I.E. N.° 88389 “Juan Valer Sandoval”** (Nuevo Chimbote, Áncash, Perú).

## Datos del Proyecto
- **Institución Educativa:** I.E. N.° 88389 “Juan Valer Sandoval”
- **Carrera:** Ingeniería de Ciberseguridad – SENATI
- **Autores:** Anggie Celeste Calderón Meris, Alexander Esteban Sánchez Liau
- **Asesor:** Juan Carlos Vega Luces
- **Herramienta de validación:** Cisco Packet Tracer (versión 9.0 o superior)
- **Alcance:** Propuesta de implementación validada mediante simulación lógica (sin intervención física en producción)

## Esquema de Direccionamiento VLSM
| Área | VLAN | Subred / Prefijo | Máscara | Gateway | Rango Utilizable |
| :--- | :---: | :---: | :---: | :---: | :---: |
| Primaria (20 PCs + S1) | VLAN 10 | `192.168.1.0/27` | `255.255.255.224` | `192.168.1.1` | `192.168.1.2 – 192.168.1.30` |
| Administración (4 PCs + S3) | VLAN 20 | `192.168.2.0/29` | `255.255.255.248` | `192.168.2.1` | `192.168.2.2 – 192.168.2.6` |
| Secundaria (20 PCs + S2) | VLAN 30 | `192.168.3.0/27` | `255.255.255.224` | `192.168.3.1` | `192.168.3.2 – 192.168.3.30` |
| Dirección (1 PC – bloque reservado) | — | `192.168.4.0/30` | `255.255.255.252` | `192.168.4.1` | `192.168.4.2` |

## Contenido del Repositorio
- `README.md`: Ficha descriptiva de la simulación y bloques IPv4.
- Archivo `.pkt`: Topología lógica validada en Cisco Packet Tracer (router principal, tres switches de distribución, tres puntos de acceso y estaciones de prueba).

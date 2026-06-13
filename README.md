# Producto 1 – Conmutación y Enrutamiento (TI-203)

**Instituto Tecnológico de las Américas (ITLA)**
Centro de Excelencia de Redes y Seguridad
Materia: Conmutación y Enrutamiento (TI-203)
Profesor: Onel Luis Pelegrino
Grupo: #5

## Descripción del proyecto

Implementación de una red empresarial confiable, segura y escalable que soporta:

- Segmentación por departamentos mediante VLANs
- Alta disponibilidad de gateway con HSRP
- Redundancia de enlaces con EtherChannel y STP
- Enrutamiento interior con OSPFv2 (IPv4 e IPv6)
- Políticas de seguridad mediante ACLs
- Simulación completa en PNETLab

## Direccionamiento asignado (Equipo 5)

- IPv4: `172.24.0.0/15`
- IPv6: `2001:25:24::/48`

## Topología y VLANs

### Lado izquierdo (R1-Core)

| VLAN | Nombre        | Hosts |
|------|---------------|-------|
| 10   | Estudiantes   | 1500  |
| 20   | Docentes      | 164   |
| 30   | Gestión       | 29    |
| 40   | Voz           | 16    |
| 50   | Blackhull     | 10    |

### Lado derecho (R2 - Sucursal)

| VLAN | Nombre          | Hosts |
|------|-----------------|-------|
| 60   | Finanzas        | 64    |
| 70   | Académicos      | 80    |
| 80   | Datacenter      | 44    |
| 90   | Blackhull-R2    | 10    |

## Dispositivos

| Dispositivo | Función                                              |
|-------------|-------------------------------------------------------|
| R1-Core     | Router núcleo, subinterfaces VLAN, OSPF, ACLs, NAT/ISP |
| R2          | Router sucursal, subinterfaces VLAN 60/70/80/90, OSPF  |
| SWM1        | Switch multicapa principal, HSRP activo, EtherChannel  |
| SWM2        | Switch multicapa secundario, HSRP standby              |
| SWA-C1      | Switch de acceso – Docentes                            |
| SWA-C2      | Switch de acceso – Estudiantes                         |
| SWA-C3      | Switch de acceso – Gestión                             |
| SWA13       | Switch de acceso (sucursal) – Finanzas/Académicos      |
| PCs         | Equipos finales (EST1, DOC1, GES1, FIN1, ACA1)         |

## Características implementadas

- **VLANs**: Estudiantes, Docentes, Gestión, Voz, Blackhull, Finanzas, Académicos, Datacenter, Blackhull-R2
- **VTP**: SWM1 (server), SWM2 (client), SWA-C1/C2/C3 (client), SWA13 (transparent)
- **EtherChannel**: Port-channel1 (LACP - mode active) entre SWM1 y SWM2
- **Spanning Tree**: Rapid-PVST+ con prioridades configuradas (SWM1 root)
- **HSRP**: Configurado en todas las VLANs entre R1-Core/SWM1 (activos) y SWM2 (standby)
- **OSPFv2**: Área 0, router-id único por dispositivo, default-information originate en R1-Core
- **IPv6**: Direccionamiento dual-stack en todas las interfaces
- **ACLs extendidas**: VLAN10-ESTUDIANTES, VLAN20-DOCENTES, VLAN30-GESTION, VLAN60-FINANZAS

## Estructura del repositorio

```
.
├── README.md
├── configs/
│   ├── R1-Core.txt
│   ├── R2.txt
│   ├── SWM1.txt
│   ├── SWM2.txt
│   ├── SWA-C1.txt
│   ├── SWA-C2.txt
│   ├── SWA-C3.txt
│   ├── SWA13.txt
│   └── PCs.txt
└── docs/
    └── Producto_1.docx
```

## Pruebas de aceptación

- Conectividad inter-VLAN según políticas de ACL definidas
- Failover de HSRP probado (caída de SWM1 → SWM2 toma el rol activo)
- Convergencia de OSPF y propagación de ruta default
- Verificación de accesos restringidos según ACLs

## Integrantes – Grupo 5

_(completar con los nombres del equipo)_

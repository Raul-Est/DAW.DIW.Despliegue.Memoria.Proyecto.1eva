# Memoria técnica — Proyecto 1ª evaluación de Despliegue de Aplicaciones Web (REP)

Documentación de mi infraestructura web de alta disponibilidad en 4 máquinas virtuales (VMware, subred `10.16.9.0/24`, usuario `DAW26REP`):

| Nodo | Función                                 | IP           |
| ---- | --------------------------------------- | ------------ |
| VM1  | Balanceador NGINX + HTTPS con CA propia | `10.16.9.10` |
| VM2  | Backend Ubuntu + Apache + PHP           | `10.16.9.20` |
| VM3  | Backend Windows Server 2022 + IIS + PHP | `10.16.9.30` |
| VM4  | MariaDB centralizada                    | `10.16.9.40` |

- 📄 **Memoria completa:** [Memoria_Tecnica_Despliegue_REP.md](Memoria_Tecnica_Despliegue_REP.md)
- 🖼️ **Capturas del despliegue:** [capturas/](capturas)

Pass de tod@s user y maquinas: Admin1234

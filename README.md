# ☁️ Pentesting en AWS: Escalada de privilegios IAM (CloudGoat `iam_privesc_by_attachment`)

[![AWS](https://img.shields.io/badge/AWS-IAM_·_EC2_·_STS-FF9900?logo=amazonaws&logoColor=white)](https://aws.amazon.com/)
[![CloudGoat](https://img.shields.io/badge/Rhino-CloudGoat-8B0000)](https://github.com/RhinoSecurityLabs/cloudgoat)
[![Terraform](https://img.shields.io/badge/Terraform-7B42BC?logo=terraform&logoColor=white)](https://www.terraform.io/)
[![Kali Linux](https://img.shields.io/badge/Kali_Linux-557C94?logo=kalilinux&logoColor=white)](https://www.kali.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](./LICENSE)
[![Status](https://img.shields.io/badge/Status-Completed-success)]()

> Laboratorio de **pentesting cloud** en un entorno vulnerable desplegado con **CloudGoat** (Rhino Security Labs). Partiendo de las credenciales de un usuario IAM con pocos privilegios, enumeré la cuenta, accedí a una instancia EC2 y usé el **Instance Metadata Service (IMDS)** para obtener credenciales temporales de un rol con **permisos administrativos (`Action: *`, `Resource: *`)**.

---

## 📋 Tabla de contenidos

- [Escenario](#-escenario)
- [Cadena de ataque](#️-cadena-de-ataque)
- [Herramientas](#️-herramientas)
- [Hallazgos](#-hallazgos)
- [Recomendaciones de remediación](#️-recomendaciones-de-remediación)
- [Estructura del repositorio](#-estructura-del-repositorio)
- [Aprendizajes](#-aprendizajes)
- [Autora](#-autora)

---

## 🎯 Escenario

`iam_privesc_by_attachment` simula un error común: un usuario IAM que *parece* limitado logra acceso privilegiado gracias a un **rol IAM asociado a una instancia EC2**.

CloudGoat despliega con **Terraform** usuarios y roles IAM, políticas, una VPC con subred y gateway, una instancia EC2 y un Security Group restringido a la IP del atacante (*whitelist* `/32`).

---

## ⚔️ Cadena de ataque

```mermaid
flowchart TD
    A[Credenciales del usuario IAM<br/>con pocos privilegios] --> B[Enumeración IAM<br/>roles · instance profiles · políticas]
    B --> C[Enumeración EC2<br/>instancia · IP pública · Security Group]
    C --> D[Acceso SSH a la instancia]
    D --> E[IMDS: 169.254.169.254<br/>nombre del rol + credenciales STS]
    E --> F[Perfil 'pwned' en AWS CLI<br/>sts get-caller-identity = assumed-role]
    F --> G[Política del rol:<br/>Action * · Resource *<br/>= control total de la cuenta]
```

| Fase | Acción | Resultado |
|---|---|---|
| 1. Preparación | `cloudgoat config` + `cloudgoat create iam_privesc_by_attachment` | Infraestructura desplegada con Terraform |
| 2. Acceso inicial | Perfil de AWS CLI con las credenciales del usuario vulnerable | `sts get-caller-identity` confirma la identidad |
| 3. Enumeración IAM | `list-roles`, `list-instance-profiles`, `list-attached-user-policies` | Se identifica un rol "débil" y uno "poderoso" |
| 4. Enumeración EC2 | `describe-instances`, `describe-security-groups` | Instancia activa, SSH permitido solo desde la IP del atacante, salida `0.0.0.0/0` |
| 5. Acceso a la instancia | `ssh -i <llave>.pem ubuntu@<IP>` | Shell en Ubuntu 22.04 |
| 6. Robo de credenciales | `curl` al IMDS (`/latest/meta-data/iam/security-credentials/`) | `AccessKeyId`, `SecretAccessKey`, `Token` |
| 7. Escalada | Perfil `pwned` + `sts get-caller-identity` | Opero como `assumed-role/...` |
| 8. Impacto | `list-attached-role-policies` + `get-policy-version` | Política con **`"Action": "*"`, `"Resource": "*"`** |
| 9. Limpieza | `cloudgoat destroy` | Recursos eliminados, sin costos residuales |

📄 Los comandos paso a paso, con valores genéricos, están en [`docs/comandos.md`](./docs/comandos.md).

---

## 🛠️ Herramientas

| Herramienta | Uso |
|---|---|
| **CloudGoat** | Despliegue del escenario vulnerable |
| **Terraform** | Infraestructura como código (la usa CloudGoat) |
| **AWS CLI v2** | Enumeración y explotación |
| **Poetry / Docker** | Dependencias de CloudGoat |
| **Kali Linux** | Máquina atacante |

---

## 🚨 Hallazgos

| # | Hallazgo | Severidad | Impacto |
|---|---|---|---|
| 1 | Rol de instancia EC2 con política **`*:*`** | 🔴 Crítica | Cualquiera que acceda a la instancia controla toda la cuenta |
| 2 | **IMDSv1** accesible sin token de sesión | 🟠 Alta | Credenciales del rol obtenibles con un simple `curl` desde la instancia |
| 3 | Usuario IAM con permisos que permiten moverse hacia el rol privilegiado | 🟠 Alta | Escalada de privilegios desde una identidad "limitada" |
| 4 | Security Group con **egress `0.0.0.0/0`** | 🟡 Media | Facilita la exfiltración y las shells reversas |

---

## 🛡️ Recomendaciones de remediación

- **Mínimo privilegio:** prohibir políticas `Action: "*"` / `Resource: "*"` en roles de instancia y otorgar solo las acciones que la carga de trabajo necesita.
- **Exigir IMDSv2:**
  ```bash
  aws ec2 modify-instance-metadata-options --instance-id <ID> \
      --http-tokens required --http-put-response-hop-limit 1
  ```
- **Restringir** `iam:PassRole`, `iam:AddRoleToInstanceProfile` e `iam:RemoveRoleFromInstanceProfile` con condiciones sobre el ARN del recurso.
- **Detección:** CloudTrail + GuardDuty (alerta `InstanceCredentialExfiltration` cuando se usan credenciales de una instancia fuera de AWS).
- **Revisión periódica con IAM Access Analyzer** y limitar el tráfico de salida de los Security Groups.

---

## 📁 Estructura del repositorio

```
.
├── README.md
├── LICENSE
└── docs/
    ├── comandos.md               # Paso a paso con AWS CLI (valores genéricos)
    └── politica-minimo-privilegio.json   # Ejemplo de política acotada para el rol
```

---

## 💡 Aprendizajes

- ✅ En la nube, **la identidad es el nuevo perímetro**: un rol mal diseñado vale más que un puerto abierto.
- ✅ **El IMDS es un objetivo clave** después de comprometer una instancia. IMDSv2 reduce mucho ese riesgo.
- ✅ **Enumerar antes de explotar:** roles, *instance profiles* y políticas cuentan la historia completa.
- ✅ **Limpiar siempre el laboratorio** (`cloudgoat destroy`) para no dejar recursos vulnerables ni costos.

---

## 👩‍💻 Autora

**Catalina Rebolledo Rojas** · [@Cataliniwis](https://github.com/Cataliniwis)

*Diplomado en Red Team* · 2025

---

## 📄 Licencia

Este proyecto se distribuye bajo la licencia MIT. Ver [LICENSE](./LICENSE).

---

> ⚠️ **Disclaimer:** laboratorio académico en una cuenta AWS propia, con un escenario intencionalmente vulnerable. Los IDs de cuenta, las llaves de acceso, los tokens, las direcciones IP y los identificadores de recursos fueron eliminados. **No uses estas técnicas sobre infraestructura sin autorización explícita.**

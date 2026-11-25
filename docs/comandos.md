# Paso a paso · `iam_privesc_by_attachment`

> Valores genéricos: `<ID_INSTANCIA>`, `<IP_PUBLICA>`, `<SG_ID>`, `<ROL>`, `<CUENTA>`.
> Las credenciales nunca se guardan en el repositorio. Ejecutar solo en la cuenta propia de laboratorio.

## 1. Despliegue del escenario
```bash
cd cloudgoat
./cloudgoat.py config profile          # Perfil AWS que usará CloudGoat
./cloudgoat.py config whitelist --auto # Restringe el acceso a tu IP pública (/32)
./cloudgoat.py create iam_privesc_by_attachment
```

## 2. Perfil del usuario vulnerable
```bash
aws configure --profile usuario-vuln   # Access Key / Secret que entrega CloudGoat · región us-east-1 · json
aws sts get-caller-identity --profile usuario-vuln
```

## 3. Enumeración IAM
```bash
aws iam list-roles --profile usuario-vuln
aws iam list-instance-profiles --profile usuario-vuln
aws iam list-attached-user-policies --user-name <USUARIO> --profile usuario-vuln
```

## 4. Enumeración EC2
```bash
aws ec2 describe-instances --profile usuario-vuln \
  --query "Reservations[*].Instances[*].[InstanceId,State.Name,PublicIpAddress]"

aws ec2 describe-instances --instance-ids <ID_INSTANCIA> --profile usuario-vuln \
  --query "Reservations[0].Instances[0].SecurityGroups[*].GroupId"

aws ec2 describe-security-groups --group-ids <SG_ID> --profile usuario-vuln
# Ingress: 22/80/443 solo desde la IP del atacante (/32) · Egress: 0.0.0.0/0 (todo)
```

## 5. Acceso a la instancia
```bash
chmod 400 <LLAVE>.pem
ssh -i <LLAVE>.pem ubuntu@<IP_PUBLICA>
```

## 6. Obtención de credenciales del rol (resumen conceptual)
El objetivo de esta fase es demostrar el **núcleo del escenario**: una instancia EC2 lleva asociado
un rol IAM, y el **Instance Metadata Service (IMDS)** entrega credenciales temporales de ese rol a
cualquier proceso que corra dentro de la instancia. Por eso, una vez con acceso a la máquina, se
pueden recuperar unas credenciales STS (`AccessKeyId`, `SecretAccessKey`, `Token`) asociadas al rol.

> Este repositorio describe el impacto, no entrega la secuencia de exfiltración lista para copiar.
> La mitigación es exigir **IMDSv2** (ver el README) para que ese acceso deje de ser trivial.

## 7. Confirmación de la escalada
```bash
aws configure --profile pwned          # Con las credenciales temporales (incluye session token)
aws sts get-caller-identity --profile pwned
# El ARN muestra "assumed-role/<ROL>": ya no se opera como el usuario inicial
```

## 8. Impacto: revisión de la política del rol
```bash
aws iam list-attached-role-policies --role-name <ROL> --profile pwned
aws iam get-policy-version --policy-arn <ARN_POLITICA> --version-id v1 --profile pwned
# La política contiene  "Action": "*"  y  "Resource": "*"  -> control total de la cuenta
```

## 9. Limpieza
```bash
./cloudgoat.py destroy iam_privesc_by_attachment
```

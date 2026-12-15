# File Organizer · prueba local

Complemento del [README técnico](README.md). Desde Proyecto_DevOps en PowerShell con Python 3.11 o Docker. No se necesita AWS. Estos comandos son una guía para reproducir la prueba.

```powershell
$d = Join-Path ([IO.Path]::GetTempPath()) ([guid]::NewGuid().ToString())
New-Item -ItemType Directory -Path $d
Set-Content (Join-Path $d "ejemplo.txt") "muestra"
python src/organizer.py --path "$d" --dry-run
docker build -f docker/Dockerfile -t file-organizer .
docker run --rm -v "${d}:/datos" file-organizer --path /datos --dry-run
Get-ChildItem $d -Recurse
```

Se espera que ejemplo.txt permanezca en origen. El código puede crear directorios durante dry-run. No usar documentos reales ni sobrescritura.

```mermaid
flowchart LR
 A[Directorio de prueba] --> B[Volumen /datos]
 B --> C[CLI Python en Docker]
 C --> D[Plan de movimientos]
 E[Terraform] --> F[VPC e IAM]
 E --> G[EC2 y ECR]
 G -. integración pendiente .-> C
```

El contexto de build incluye src/. El proceso termina tras organizar un directorio. La inicialización actual de EC2 carece del volumen y argumento necesarios. El bootstrap para S3 y DynamoDB no demuestra backend activo. No ejecutar apply para esta demo.

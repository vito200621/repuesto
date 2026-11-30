# Instalación y entorno

La estructura y el caso de frutas ya están confirmados. `requirements.txt` contiene las dependencias base del plan, pero sus versiones aún deben fijarse después de comprobar el sistema operativo, el hardware y el primer flujo. No instales paquetes del sistema global para este repositorio.

## Preparación local

1. Instala una versión de Python compatible con las dependencias que acuerde el equipo.
2. Crea y activa un entorno virtual:

   ```powershell
   python -m venv .venv
   .\.venv\Scripts\Activate.ps1
   python -m pip install --upgrade pip
   ```

3. Instala las dependencias base con:

   ```powershell
   python -m pip install -r requirements.txt
   ```

4. Cuando el equipo valide el flujo mínimo, fija las versiones exactas en `requirements.txt` y registra aquí Python, instrucciones de cámara y comandos de ejecución.

## Credenciales y configuración

No guardes URI, contraseñas, claves ni tokens en Git. Para servicios que realmente sean necesarios, léelos desde variables de entorno, documenta solo sus nombres en un `.env.example` sin valores reales y mantén `.env` ignorado. Las credenciales heredadas en documentos bajo `sources/` no deben reutilizarse.

## Datos

Los datos no se descargan automáticamente. Registra URL/fuente, licencia, fecha/versión y checksum en un manifiesto antes de entrenar. Consulta `data/README.md` para las reglas de almacenamiento.

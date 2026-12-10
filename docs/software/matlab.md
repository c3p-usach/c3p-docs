# MATLAB

## Qué es

MATLAB es un entorno de cálculo numérico y programación de MathWorks, muy usado para análisis de datos, simulación y procesamiento de señales. En Chuchunco puedes correr tus scripts de MATLAB en trabajos en cola, sin iniciar sesión en MathWorks.

## Versión y cómo se ofrece

**Imagen compartida (licencia de red de la USACH) · Soporte: Mantenido (en prueba)** (ver [Software disponible](catalogo.md)).

- **Versión:** MATLAB R2026b (Update 1).
- **Imagen:** `/data/containers/matlab/matlab-r2026b-c3p1.sqsh`.
- **Licencia:** la licencia Campus-Wide de la USACH, como licencia de red del clúster. Es para uso académico y de investigación, para usuarios con cuenta en Chuchunco.
- **Toolboxes:** por ahora la imagen trae **solo MATLAB, sin toolboxes**. Se agregan a pedido: escribe a hpc.fisica@usach.cl indicando cuáles necesitas. Cuando esté la Parallel Computing Toolbox, podrás usar `parpool` con los núcleos que pidas al trabajo.

!!! note "MATLAB en tu computador personal"
    Para instalar MATLAB en tu propio computador, usa la licencia de la USACH desde [usach.cl/matlab-para-la-universidad-santiago-chile](https://www.usach.cl/matlab-para-la-universidad-santiago-chile). Esa es otra licencia (individual), distinta de la del clúster.

## Cómo usarlo

Guarda este script como `prueba-matlab.sbatch` en la misma carpeta que tu `mi_script.m`:

```bash
#!/bin/bash
#SBATCH -J matlab-prueba
#SBATCH -p CPU
#SBATCH -A mi-proyecto
#SBATCH -n 1
#SBATCH -c 8
#SBATCH --mem=32G
#SBATCH -t 01:00:00

export MLM_LICENSE_FILE=27000@chuchunco
srun -n 1 --container-image=/data/containers/matlab/matlab-r2026b-c3p1.sqsh \
     --container-workdir="$(pwd -P)" \
     matlab -batch "mi_script"
```

Qué hace cada línea:

- `-J matlab-prueba`: el nombre del trabajo, para reconocerlo en la cola.
- `-p CPU`: la partición donde corre (MATLAB, por ahora, solo en CPU).
- `-A mi-proyecto`: el proyecto al que se carga el trabajo; solo hace falta si estás en más de un proyecto (cambia `mi-proyecto` por el tuyo).
- `-n 1`: una sola tarea, porque MATLAB es un solo programa.
- `-c 8`: los núcleos de CPU que MATLAB puede usar.
- `--mem=32G`: la memoria del trabajo.
- `-t 01:00:00`: el tiempo máximo (aquí, 1 hora).
- `export MLM_LICENSE_FILE=27000@chuchunco`: le dice a MATLAB dónde está la licencia del clúster; sin esta línea, MATLAB no parte.
- `srun -n 1 --container-image=...`: corre MATLAB, como una sola tarea, dentro de la imagen compartida.
- `--container-workdir="$(pwd -P)"`: hace que MATLAB parta en la carpeta desde donde lanzas el trabajo; sin esto no encuentra tus archivos `.m`.
- `matlab -batch "mi_script"`: corre `mi_script.m` (sin la extensión `.m`) y cierra MATLAB al terminar.

Lánzalo desde esa carpeta:

```bash
sbatch prueba-matlab.sbatch
```

Siempre usa `srun -n 1` (una tarea) dentro del script y siempre `--container-workdir="$(pwd -P)"`.

!!! note "El trabajo tarda alrededor de un minuto en empezar"
    Al inicio de cada trabajo, el nodo prepara el contenedor de MATLAB. Es normal; el trabajo no está pegado.

### Sesión interactiva corta

Para probar algo a mano, abre MATLAB en la terminal de un nodo:

```bash
export MLM_LICENSE_FILE=27000@chuchunco
srun -p CPU -n 1 -c 4 --mem=16G -t 1:00:00 --pty \
     --container-image=/data/containers/matlab/matlab-r2026b-c3p1.sqsh \
     --container-workdir="$(pwd -P)" \
     matlab -nodesktop
```

No hay escritorio gráfico: es MATLAB en la terminal.

### GPU

Todavía no. MATLAB solo usa GPU NVIDIA (los nodos `gpun2` y `gpun3`); las MI210 (`gpun1`) no sirven para MATLAB. Se probará más adelante.

## Prueba rápida

```bash
export MLM_LICENSE_FILE=27000@chuchunco
srun -p CPU -n 1 -c 4 --mem=16G -t 1:00:00 \
     --container-image=/data/containers/matlab/matlab-r2026b-c3p1.sqsh \
     --container-workdir="$(pwd -P)" \
     matlab -batch "disp(version); disp(feature('numcores'))"
```

Debe mostrar la versión de MATLAB y los núcleos que pediste:

```text
26.2.0.3433840 (R2026b) Update 1
4
```

## Errores comunes

| Error | Causa y solución |
|---|---|
| `MathWorks Licensing Error 1` o `Unable to find a license for MATLAB` | Falta `export MLM_LICENSE_FILE=27000@chuchunco` antes de `srun` (en el script o en tu terminal). |
| `Unrecognized function or variable 'mi_script'` | MATLAB no partió en tu carpeta: falta `--container-workdir="$(pwd -P)"`, o el archivo no está en la carpeta desde donde lanzaste el trabajo. |
| `Warning: Unable to locate a personal folder for $documents/MATLAB` | Es un aviso inofensivo. Desaparece con `mkdir -p ~/Documents/MATLAB`. |

## Cómo citarlo

MathWorks recomienda citarlo así:

> MATLAB version 26.2.0 (R2026b). Natick, Massachusetts: The MathWorks Inc.; 2026.

Además, agradece a Chuchunco como se indica en [Agradecimientos y productos](../agradecimientos.md).

## Ayuda

- Documentación oficial: [mathworks.com/help/matlab](https://www.mathworks.com/help/matlab/).
- Dudas, o para pedir toolboxes: hpc.fisica@usach.cl.

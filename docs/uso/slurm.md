# Slurm: colas y límites

Slurm es el gestor de colas: tú describes qué recursos necesita tu trabajo y Slurm lo ejecuta en un nodo de cómputo cuando esos recursos están libres.

¿Nunca usaste Slurm? Empieza por [Tu primer trabajo en 15 minutos](primeros-pasos.md).

!!! danger "Prohibido calcular en el nodo de entrada"
    El nodo de entrada (`chuchunco`, `158.170.68.170`) es solo para entrar, editar archivos, mover datos, compilar cosas pequeñas y enviar trabajos. **Todo cálculo va por Slurm** (`sbatch`, `srun` o `salloc`), también:

    - `mpirun`, con cualquier número de procesos;
    - scripts de Python o MATLAB que corren más de unos segundos;
    - compilaciones en paralelo con `make -j`: hazlas en una [sesión interactiva](#sesion-interactiva).

    Los administradores detienen **sin aviso** los cálculos que encuentran en el nodo de entrada.

## Particiones

Una partición es un grupo de nodos. Elige la tuya con `-p` (o `--partition`).

| Partición | Nodos | Por nodo | Memoria por defecto |
|---|---|---|---|
| `CPU` *(por defecto)* | `cpun1`–`cpun5` | 2× AMD EPYC 9554 · 256 CPUs · 755 GB RAM | 2,9 GB por CPU |
| `MEM` | `high-ram-n1` | 2× AMD EPYC 9654 · 384 CPUs · 1,5 TB RAM | 3,9 GB por CPU |
| `GPU` | `gpun1` | AMD EPYC 9354P · 64 CPUs · 503 GB RAM · **4× AMD MI210** | 5 GB por CPU |
| `GPU` | `gpun2`, `gpun3` | AMD EPYC 7443 · 48 CPUs · 251 GB RAM · **4× NVIDIA RTX 6000 Ada** | 5 GB por CPU |

En todas las particiones:

- **Tiempo por defecto: 4 horas.** Si no pones `--time`, tu trabajo se detiene a las 4 horas.
- **Tiempo máximo: 7 días** (`--time=7-00:00:00`). Un administrador puede extender, caso a caso, un trabajo que ya está corriendo: escribe a hpc.fisica@usach.cl antes de que termine, con el ID del trabajo, cuánto tiempo más y por qué.
- **Un nodo por trabajo.** Ver [abajo](#un-nodo-por-trabajo).

!!! note "¿Qué es una «CPU» en Slurm?"
    Cada núcleo físico tiene 2 hilos de hardware, y Slurm cuenta cada hilo como una CPU. Por eso un nodo `CPU` de 128 núcleos aparece con 256 CPUs.

!!! warning "Si pides más de lo permitido, Slurm rechaza el trabajo"
    Un trabajo que pide más de lo permitido se rechaza **al enviarlo**: `sbatch` responde con un error y el trabajo no entra a la cola. Los mensajes más comunes:

    | Mensaje (después de `sbatch: error: Batch job submission failed:`) | Qué corregir |
    |---|---|
    | `Requested time limit is invalid (missing or exceeds some limit)` | pediste más de 7 días: usa `--time=7-00:00:00` o menos |
    | `Node count specification invalid` | pediste más de un nodo: usa `--nodes=1` (ver [Un nodo por trabajo](#un-nodo-por-trabajo)) |
    | `Invalid account or account/partition combination specified` | no estás en un proyecto, o `-A` nombra uno que no es tuyo (ver [Tus proyectos y `-A`](#tus-proyectos-y-a)) |

    Corrige la petición y envíalo de nuevo.

## Comandos básicos

| Comando | Qué hace |
|---|---|
| `sinfo` | estado de particiones y nodos |
| `sbatch script.sh` | envía un trabajo por lotes |
| `squeue -u $USER` | tus trabajos en cola o ejecutándose |
| `scancel <jobid>` | cancela un trabajo |
| `scontrol show job <jobid>` | detalle de un trabajo (por qué espera, dónde corre) |
| `sacct -j <jobid> -o JobID,Elapsed,MaxRSS,ReqMem,State` | qué usó un trabajo que ya terminó |
| `srun --pty bash` | sesión interactiva en un nodo de cómputo |
| `sacctmgr show assoc user=$USER format=account%30,qos%20` | tus proyectos |

## Un trabajo típico

```bash
#!/bin/bash
#SBATCH --job-name=prueba
#SBATCH --partition=CPU
#SBATCH --ntasks=1
#SBATCH --cpus-per-task=8
#SBATCH --mem=16G
#SBATCH --time=01:00:00
#SBATCH --output=%x_%j.out

echo "Corriendo en $(hostname) con $SLURM_CPUS_PER_TASK CPUs"
python3 mi_script.py
```

```bash
sbatch prueba.sh          # responde: Submitted batch job 1234
squeue -u $USER           # PD = pendiente, R = ejecutándose
cat prueba_1234.out       # salida, cuando termina
```

## Memoria

- `--mem=16G` pide 16 GB para el trabajo en su nodo.
- `--mem-per-cpu=4G` pide 4 GB por cada CPU.
- Si no pides memoria, recibes la de la tabla de arriba por cada CPU.

**Si tu programa usa más memoria de la que pediste, Slurm lo detiene** y el trabajo termina en estado `OUT_OF_MEMORY`. No hay *swap*: no se puede usar memoria «de más» en disco. Revisa cuánto usó con `sacct` (columna `MaxRSS`) y pide un poco más la próxima vez.

## Un nodo por trabajo

Cada trabajo corre en **un solo nodo**. Chuchunco está pensado para trabajos que caben en un nodo, y un nodo `CPU` ya tiene 256 CPUs y 755 GB de RAM.

Dentro de un nodo puedes usar todo lo que quieras de ese nodo:

- **Multihilo** (OpenMP, NumPy, `multiprocessing`): `--ntasks=1 --cpus-per-task=32`.
- **MPI**: `--nodes=1 --ntasks-per-node=64`.

Un trabajo que pide `--nodes=2` o más se rechaza al enviarlo.

### Si necesitas más de un nodo

Se aprueba **por proyecto**. El o la responsable del proyecto escribe a hpc.fisica@usach.cl explicando qué programa usa, cuántos nodos necesita y por qué no le basta uno. Si se aprueba, los trabajos de ese proyecto pueden usar varios nodos agregando `--qos=multinodo`:

```bash
#SBATCH --nodes=2
#SBATCH --qos=multinodo
```

Sin aprobación, `--qos=multinodo` no funciona.

## Tus proyectos y `-A`

Solo pueden enviar trabajos los integrantes de un **proyecto aprobado**. Cada trabajo se carga a un proyecto.

- Si estás en un solo proyecto, no tienes que hacer nada.
- Si estás en varios, elige con `-A`: `sbatch -A mi-proyecto script.sh` o `#SBATCH -A mi-proyecto`.

Si ves `Invalid account or account/partition combination specified`, tu cuenta no está en ese proyecto (o en ninguno). Revisa con `sacctmgr show assoc user=$USER format=account%30,qos%20`.

## ¿Quién va primero? Prioridad y límites

**Prioridad justa (*fair-share*).** Cuando hay cola, van primero los trabajos de los **proyectos que han usado menos el clúster recientemente**. El uso pasado pesa cada vez menos: lo de hace una semana cuenta la mitad que lo de hoy. Además, un trabajo gana prioridad mientras espera. Así nadie acapara el clúster y nadie espera para siempre.

**Límite por persona.** Cada persona puede tener, al mismo tiempo, como máximo:

- **512 CPUs** ejecutándose, y
- **4 GPUs** ejecutándose.

Puedes enviar más trabajos: los que pasen del límite esperan en la cola hasta que termine alguno de los tuyos.

**Pide solo lo que usas.** Un trabajo pequeño y con `--time` ajustado encuentra hueco antes: Slurm puede meterlo en espacios libres mientras esperan trabajos grandes.

## ¿Por qué mi trabajo está pendiente?

`squeue -u $USER` muestra la razón en la columna `NODELIST(REASON)`:

| Razón | Qué significa | Qué hacer |
|---|---|---|
| `Priority` | hay trabajos con más prioridad antes que el tuyo | esperar |
| `Resources` | eres el siguiente, pero aún no hay recursos libres | esperar |
| `QOSMaxCpuPerUserLimit` | ya tienes 512 CPUs en uso | esperar a que terminen tus otros trabajos |
| `QOSMaxGRESPerUser` | ya tienes 4 GPUs en uso | esperar a que terminen tus otros trabajos |
| `ReqNodeNotAvail` | el nodo que pediste no está disponible (por ejemplo, en mantención) | revisar `-p`, `--gres` y `--nodelist`, o esperar |
| `Dependency` | espera a que termine otro trabajo (`--dependency`) | esperar |

Para más detalle: `scontrol show job <jobid>`.

## Si un nodo falla, tu trabajo vuelve a empezar

Si falla el nodo donde corre tu trabajo (por ejemplo, por un corte de luz), Slurm vuelve a poner en la cola los trabajos por lotes que corrían en él. Cuando les toca de nuevo, **empiezan desde el principio**, con el mismo número de trabajo. Por eso:

- el archivo de salida con `%j` en el nombre se sobrescribe;
- los archivos que escribe tu programa también se sobrescriben, salvo que tu programa agregue al final de ellos.

Qué hacer:

- **Guarda el avance** (*checkpoint* o archivo de reinicio) y haz que tu programa pueda continuar desde ahí. En LAMMPS: `restart` en tu archivo de entrada, y `read_restart` para continuar.
- **Si prefieres que no se reinicie**, agrega `#SBATCH --no-requeue`: el trabajo termina y tú decides qué hacer. Para un trabajo que ya está corriendo: `scontrol update jobid=<jobid> requeue=0`.
- **Dentro del script**, la variable `SLURM_RESTART_COUNT` te dice que es un reinicio. Por ejemplo, para guardar los resultados anteriores antes de volver a empezar:

    ```bash
    if [ "${SLURM_RESTART_COUNT:-0}" -gt 0 ]; then
        cp -r resultados "resultados-antes-del-reinicio-$SLURM_RESTART_COUNT"
    fi
    ```

## Sesión interactiva

Para pruebas cortas, compilar o depurar en un nodo de cómputo:

```bash
srun -p CPU --cpus-per-task=4 --mem=8G --time=00:30:00 --pty bash
```

Sal con `exit` para liberar los recursos.

!!! info "No se puede entrar por SSH a los nodos de cómputo"
    Solo el nodo de entrada acepta SSH de usuarios. Para trabajar en un nodo, pide una sesión interactiva con `srun`.

### Entrar a un trabajo que ya está corriendo

Para mirar qué hace un trabajo tuyo mientras corre (por ejemplo, con `top`), abre una terminal dentro de él:

```bash
srun --jobid=<jobid> --overlap --pty bash
```

- `--overlap` hace que esta terminal comparta los recursos que ya tiene el trabajo. Sin esa opción, `srun` se queda esperando a que el trabajo los libere.
- Solo funciona con **tus propios** trabajos.
- Sal con `exit`: el trabajo sigue corriendo.

## Opciones `#SBATCH` más usadas

| Opción | Significado |
|---|---|
| `--partition=CPU` | partición |
| `--nodes=1` | número de nodos: **cada trabajo usa un solo nodo** (ver abajo) |
| `--ntasks=64` | número de procesos (MPI) |
| `--cpus-per-task=8` | CPUs por proceso (OpenMP, Python multiproceso) |
| `--mem=32G` | memoria del trabajo |
| `--gres=gpu:rtx6000ada:1` | GPUs (ver [GPUs](gpu.md)) |
| `--time=1-12:00:00` | tiempo máximo (días-hh:mm:ss), hasta 7 días |
| `--array=1-100` | arreglo de trabajos (ver [Ejemplos](ejemplos.md#arreglo-de-trabajos-barrido-de-parametros)) |
| `-A mi-proyecto` | proyecto al que se carga el trabajo |
| `--output=%x_%j.out` | archivo de salida (`%x` nombre, `%j` número del trabajo) |
| `--no-requeue` | si el nodo falla, el trabajo termina en vez de empezar de nuevo (ver [Si un nodo falla](#si-un-nodo-falla-tu-trabajo-vuelve-a-empezar)) |

!!! note "Sin avisos por correo"
    Por ahora el clúster **no envía correos**: `--mail-type` y `--mail-user` no hacen nada. Revisa tus trabajos con `squeue` y `sacct`.

!!! note "Un nodo por trabajo"
    En Chuchunco cada trabajo corre en **un solo nodo** (`MaxNodes=1` en las particiones `CPU`, `MEM` y `GPU`). Un nodo de cómputo ya tiene 256 hilos (`CPU`) o 4 GPUs (`GPU`), y la red entre nodos no está pensada para cálculos muy acoplados entre máquinas. MPI dentro de un nodo funciona normalmente.

    Si tu proyecto realmente necesita varios nodos, escríbenos explicando por qué. Si se aprueba, habilitamos la opción para la cuenta Slurm de tu proyecto y envías con `--qos=multinodo --nodes=N`.

Más ejemplos en [Ejemplos de trabajos](ejemplos.md).

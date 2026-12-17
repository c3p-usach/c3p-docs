# Preguntas frecuentes

## Conexión

??? question "Mi conexión SSH se queda esperando y nunca pide la frase de paso"
    Es el cortafuegos de la universidad: solo deja entrar desde las redes cableadas de los Departamentos de Física, Matemática e Informática (otras redes de la universidad, a pedido) y por VPN USACH, con tu propia cuenta VPN y el acceso a Chuchunco agregado a ella. Escribe a hpc.fisica@usach.cl con tu usuario y la red desde la que te conectas, y pedimos a la unidad de informática de la universidad que habilite tu red o tu VPN. Ver [Si la conexión «se queda pegada»](acceso/conectarse.md#si-la-conexion-se-queda-pegada).

??? question "¿Puedo entrar desde otro computador?"
    Sí. Crea una llave nueva en ese computador y agrégala a `~/.ssh/authorized_keys` desde un computador que ya funcione. Si no puedes entrar desde ningún computador, usa la opción «Agregar una llave (otro computador)» del formulario {{ formulario-enlace: unirse }}: agrega la llave sin quitar las otras (como máximo 4 por cuenta). No copies ni envíes tu llave privada. Paso a paso en [Conectarte desde otro computador](acceso/conectarse.md#conectarte-desde-otro-computador).

??? question "Me dice `Permission denied (publickey)`"
    El servidor no reconoce tu llave. Revisa que pegaste en el formulario el contenido del archivo `.pub` correcto y que usas el usuario correcto. Prueba `ssh -i ~/.ssh/id_ed25519 nombre.apellido@158.170.68.170`.

    Si te pasa al hacer `ssh` a un nodo de cómputo (`ssh cpun1`), es normal: los nodos de cómputo no aceptan SSH de usuarios. Usa `srun --pty bash` ([Sesión interactiva](uso/slurm.md#sesion-interactiva)).

## Trabajos

??? question "Mi trabajo está PENDING (`PD`) hace mucho rato"
    Mira la razón en la columna `NODELIST(REASON)` de `squeue -u $USER`:

    - `Priority`: hay trabajos con más prioridad antes que el tuyo. Van primero los proyectos que han usado menos el clúster recientemente.
    - `Resources`: eres el siguiente, pero aún no hay recursos libres.
    - `QOSMaxCpuPerUserLimit`: ya tienes 512 CPUs en uso. Espera a que terminen tus otros trabajos.
    - `QOSMaxGRESPerUser`: ya tienes 4 GPUs en uso. Lo mismo.
    - `ReqNodeNotAvail`: pediste un nodo que no está disponible ahora (por ejemplo, en mantención).

    Un trabajo pequeño y con `--time` ajustado suele empezar antes. Más detalle en [¿Por qué mi trabajo está pendiente?](uso/slurm.md#por-que-mi-trabajo-esta-pendiente).

??? question "Me dice `Invalid account or account/partition combination specified`"
    Tu cuenta no está asociada a un proyecto aprobado, o pediste un proyecto (`-A`) al que no perteneces. Revisa tus proyectos:

    ```bash
    sacctmgr show assoc user=$USER format=account%30,qos%20
    ```

    Si no aparece ninguno, escribe a hpc.fisica@usach.cl. Si aparece más de uno, elige con `-A <proyecto>`.

??? question "Mi trabajo terminó con `OUT_OF_MEMORY` («Out Of Memory»)"
    Tu programa usó más memoria de la que pediste, y Slurm lo detuvo. No hay *swap*: no se puede pasar del límite.

    En el archivo de salida del trabajo verás líneas como estas (el nodo y los números cambian):

    ```text
    slurmstepd-cpun1: error: Detected 1 oom_kill event in StepId=264.0. Some of the step tasks have been OOM Killed.
    srun: error: cpun1: task 0: Out Of Memory
    ```

    Qué hacer:

    1. Mira cuánto usó: `sacct -j <jobid> -o JobID,Elapsed,MaxRSS,ReqMem,State` (columna `MaxRSS`).
    2. Pide un poco más con `--mem` (por ejemplo `--mem=32G`).

    Si no pones `--mem`, recibes 2,9 GB por CPU en `CPU`, 3,9 GB en `MEM` y 5 GB en `GPU`.

??? question "Mi trabajo terminó con `TIMEOUT`"
    Pasó del tiempo pedido. Si no pusiste `--time`, el límite es 4 horas. Pide más con `--time` (máximo 7 días: `--time=7-00:00:00`). Para cálculos aún más largos, ver [Trabajos más largos que 7 días](uso/ejemplos.md#trabajos-mas-largos-que-7-dias).

??? question "Mi trabajo se reinició solo"
    Si falla el nodo donde corría (por ejemplo, por un corte de luz), Slurm vuelve a poner tu trabajo en la cola y este **empieza de nuevo desde el principio**, con el mismo número. El archivo de salida con `%j` y los archivos que escribe tu programa se sobrescriben, salvo que tu programa agregue al final de ellos.

    - Guarda el avance (*checkpoint*) para poder continuar. En LAMMPS: `restart`, y luego `read_restart`.
    - Si prefieres que el trabajo termine y decidir tú, agrega `#SBATCH --no-requeue`. Para uno que ya está corriendo: `scontrol update jobid=<jobid> requeue=0`.
    - En el script, `SLURM_RESTART_COUNT` te dice que es un reinicio (por ejemplo, para copiar los resultados anteriores a otra carpeta antes de seguir).

    Ver [Si un nodo falla, tu trabajo vuelve a empezar](uso/slurm.md#si-un-nodo-falla-tu-trabajo-vuelve-a-empezar).

??? question "¿Puedo pedir más tiempo para un trabajo que ya está corriendo?"
    Sí, caso a caso. Un administrador puede extender un trabajo **que ya está corriendo**. Escribe a hpc.fisica@usach.cl **antes de que termine**, con el ID del trabajo, cuánto tiempo más necesitas y por qué. Para cálculos largos, igual conviene guardar el avance (*checkpoint*): ver [Trabajos más largos que 7 días](uso/ejemplos.md#trabajos-mas-largos-que-7-dias).

??? question "¿Cómo entro al nodo donde corre mi trabajo?"
    No por SSH, sino con `srun`, desde el nodo de entrada:

    ```bash
    srun --jobid=<jobid> --overlap --pty bash
    ```

    Abre una terminal dentro de tu trabajo, en su nodo, y ahí puedes mirar con `top` cuánto usa. `--overlap` es necesario: sin esa opción, `srun` se queda esperando. Solo funciona con tus propios trabajos. Sal con `exit`; el trabajo sigue corriendo. Ver [Entrar a un trabajo que ya está corriendo](uso/slurm.md#entrar-a-un-trabajo-que-ya-esta-corriendo).

??? question "¿Puedo usar más de un nodo?"
    Por defecto, no: cada trabajo usa un solo nodo, y un nodo `CPU` ya tiene 256 CPUs. MPI y multihilo dentro de un nodo funcionan sin problema (`--nodes=1 --ntasks-per-node=…`).

    Si tu programa de verdad necesita varios nodos, el o la responsable de tu proyecto puede pedirlo a hpc.fisica@usach.cl. Se aprueba por proyecto, y entonces se usa `--qos=multinodo`. Ver [Un nodo por trabajo](uso/slurm.md#un-nodo-por-trabajo).

??? question "Me sale `There are not enough slots available` con `mpirun`"
    `mpirun` intenta lanzar más procesos de los que tiene disponibles. Pasa por una de dos razones:

    - **Lo corriste fuera de un trabajo de Slurm**, en el nodo de entrada. Ahí `mpirun` solo ve los 24 núcleos del nodo de entrada, y además está prohibido calcular en él.
    - **El trabajo pidió `--cpus-per-task` en vez de `--ntasks`.** `mpirun` lanza un proceso por cada tarea (`--ntasks`), no por cada CPU: con `--ntasks=1 --cpus-per-task=64` tiene lugar para un solo proceso.

    Un trabajo MPI mínimo:

    ```bash
    #!/bin/bash
    #SBATCH --partition=CPU
    #SBATCH --ntasks=64
    #SBATCH --time=02:00:00

    mpirun -np $SLURM_NTASKS ./a.out
    ```

    En vez de `mpirun` puedes usar `srun --mpi=pmix ./a.out`. Con `srun`, `--mpi=pmix` es obligatorio: sin esa opción, MPI falla al empezar. Ver [Ejecutar programas con MPI](software/compilar.md#ejecutar-programas-con-mpi).

??? question "¿Me llegan correos cuando mi trabajo termina?"
    No, por ahora no. `--mail-type` y `--mail-user` no hacen nada. Revisa tus trabajos con `squeue -u $USER` y, cuando terminen, con `sacct`.

??? question "¿Hay límites por usuario?"
    Sí. Cada trabajo: hasta 7 días y un nodo. Cada persona: hasta 512 CPUs y 4 GPUs en uso al mismo tiempo; los trabajos que pasen de eso esperan en la cola. Ver [Slurm: colas y límites](uso/slurm.md).

## Software

??? question "¿Cómo instalo numpy (u otro paquete de Python)?"
    En tu propio entorno de Python:

    ```bash
    python3 -m venv ~/venvs/ciencia
    source ~/venvs/ciencia/bin/activate
    pip install numpy
    ```

    Y en tu script de trabajo, antes de llamar a Python: `source ~/venvs/ciencia/bin/activate`. Paso a paso en [Python](software/python.md).

??? question "¿Puedo instalar software?"
    Sí, sin permisos de administrador: paquetes de Python en tu propio entorno ([Python](software/python.md)), o cualquier otro software con [contenedores](software/contenedores.md). No hay `sudo` ni `module load`. Ver [Cómo conseguir software](software/index.md) y [Software disponible](software/catalogo.md).

??? question "Mi contenedor dice `pyxis: couldn't chdir to …` o `python: can't open file …`"
    Sin `--container-workdir`, el programa parte en la carpeta que trae la imagen (muchas veces `/`), no en la tuya, y una ruta relativa como `python3 mi_script.py` no se encuentra. Agrega `--container-workdir="$(pwd -P)"` a tu `srun`:

    ```bash
    srun --container-image=<imagen> \
         --container-workdir="$(pwd -P)" \
         python3 mi_script.py
    ```

    Funciona desde tu *home* y desde una carpeta de proyecto: todo `/data` se ve dentro del contenedor. Usa `$(pwd -P)`, no `$PWD`: la ruta `/home/proyectos/...` no existe dentro del contenedor. Ver [Contenedores](software/contenedores.md#ver-tus-archivos-dentro-del-contenedor).

??? question "¿Puedo usar Jupyter?"
    No disponible por ahora. Trabaja con scripts y `sbatch`.

## Cuenta y archivos

??? question "Aprobaron mi proyecto pero no puedo entrar"
    Aprobar el proyecto no crea tu cuenta, ni siquiera la del o la responsable. Si vas a usar el clúster, pide tu cuenta con el formulario [Unirse a un proyecto](acceso/unirse.md), con el enlace de invitación que te llegó al aprobarse el proyecto (o el código del proyecto) y tu llave SSH. Cuando la cuenta esté creada te avisamos por correo.

??? question "¿Dónde guardo mis datos?"
    En la carpeta de tu proyecto, `/data/proyectos/<proyecto>`, donde `<proyecto>` es el nombre de tu proyecto en Slurm (`sacctmgr show assoc user=$USER format=account%30`). Solo los miembros del proyecto pueden entrar, y tiene 5 TB para todo el equipo.

    Tu carpeta personal (`/home/<usuario>`, 1 TB) es para código, scripts, entornos de Python y resultados pequeños, no para datos. Ninguna de las dos tiene respaldo. Ver [Almacenamiento y datos](uso/almacenamiento.md).

??? question "Mi trabajo termina al instante y no deja archivo de salida"
    Si el trabajo escribe en una carpeta del proyecto que creó otra persona (por ejemplo, una carpeta `logs/` común), puede que tu grupo no tenga permiso de escritura en ella: en la carpeta del proyecto, tu equipo puede leer lo que creas, pero no modificarlo, salvo que lo permitas.

    Quien creó la carpeta le da permiso al grupo con `chmod g+w <carpeta>`. Para que todo lo que crees quede así, agrega `umask 002` a tu `~/.bashrc`. Ver [Carpetas donde escribe todo tu equipo](uso/almacenamiento.md#carpetas-donde-escribe-todo-tu-equipo).

??? question "No encuentro el archivo de salida de mi trabajo"
    `/tmp`, `/run` y `/home2` son locales de cada nodo. Si la salida se escribe ahí (por ejemplo, `sbatch -o /tmp/x.out`), queda en el nodo de cómputo donde corrió el trabajo y no la ves desde el nodo de entrada.

    Escribe siempre las salidas (`-o`, `-e` y los archivos de tu programa) en tu *home* o en `/data/proyectos/<proyecto>`: esas carpetas se ven desde todos los nodos.

    Si la carpeta es de las que se ven en todos los nodos y aun así no hay archivo, puede ser un problema de permisos: ver «Mi trabajo termina al instante y no deja archivo de salida» en esta página y [Carpetas donde escribe todo tu equipo](uso/almacenamiento.md#carpetas-donde-escribe-todo-tu-equipo).

??? question "Me sale `Disk quota exceeded`"
    La carpeta donde escribes llegó a su límite: 5 TB la del proyecto (para todo el equipo) o 1 TB tu *home*. Mira cuánto se usa:

    ```bash
    numfmt --to=iec $(getfattr --only-values -n ceph.dir.rbytes /data/proyectos/<proyecto>)
    numfmt --to=iec $(getfattr --only-values -n ceph.dir.rbytes ~)
    ```

    Borra lo que ya no necesites. Si el proyecto de verdad necesita más espacio, pídelo a hpc.fisica@usach.cl, explicando para qué. Ver [Si llegas al límite](uso/almacenamiento.md#si-llegas-al-limite).

??? question "¿Qué pasa con mis archivos si me voy o mi proyecto termina?"
    Tu cuenta se bloquea, pero tus archivos se quedan. A los 6 meses tu *home* se archiva y se borra del clúster (te avisamos por correo antes), y el archivo se guarda 18 meses más. Antes de esa fecha puedes pedir acceso para copiar tus datos. Detalles en [Cuando dejas el clúster](acceso/reglas.md#cuando-dejas-el-cluster).

??? question "¿Qué pasa con las máquinas antiguas?"
    Las máquinas antiguas `fiscpu1`, `usachgpu1` y `usachgpu2` dejaron de atender usuarios el **30-11-2026**. Si las usabas, pide tu cuenta en Chuchunco ([Solicitar una cuenta](acceso/solicitar-cuenta.md)). Esas máquinas no tienen respaldo. Si te quedaron datos en ellas, escríbenos a hpc.fisica@usach.cl.

# LAMMPS

## Qué es

LAMMPS es un programa de dinámica molecular, muy usado en ciencia de materiales, física de la materia blanda y química. Se distribuye como código fuente y se compila con los paquetes que necesitas.

## Versión y cómo se ofrece

**Receta para compilar · Soporte: Probado** (ver [Software disponible](catalogo.md)). C3P probó estas recetas en Chuchunco; tú compilas y ejecutas LAMMPS en tu propia carpeta.

| Dónde corre | Cómo | Versión |
|---|---|---|
| CPU (particiones `CPU` y `MEM`) | lo compilas tú (abajo) | rama `stable` de LAMMPS |
| GPU AMD MI210 (`gpun1`) | lo compilas tú, con KOKKOS (ver [GPU (KOKKOS)](#gpu-kokkos)) | 30 Sep 2026 (Update 1), o la que elijas |
| GPU NVIDIA RTX 6000 Ada (`gpun2`, `gpun3`) | lo compilas tú, con KOKKOS (ver [GPU (KOKKOS)](#gpu-kokkos)) | 30 Sep 2026 (Update 1), o la que elijas |
| GPU NVIDIA RTX 6000 Ada (`gpun2`, `gpun3`) | imagen lista de NVIDIA, sin compilar | `stable_22Jul2025` (más antigua) |

## Cómo usarlo

### 1. Compilar

Este script descarga la versión estable de LAMMPS, la compila en un nodo de la partición `CPU` e instala el programa en `$PREFIX/bin/lmp`. Guárdalo como `compilar-lammps.sbatch` y envíalo con `sbatch compilar-lammps.sbatch`.

```bash
#!/bin/bash
# Build LAMMPS (stable branch) in your own folder, on a CPU node (AMD EPYC Zen 4).
# Use: sbatch compilar-lammps.sbatch      Result: $PREFIX/bin/lmp
#SBATCH --job-name=compilar-lammps
#SBATCH --partition=CPU
#SBATCH --nodes=1
#SBATCH --cpus-per-task=32
#SBATCH --mem=32G
#SBATCH --time=01:00:00
#SBATCH --output=compilar-lammps-%j.out
set -euo pipefail

PREFIX=$HOME/software/lammps-stable     # for a group install: /data/proyectos/<proyecto>/software/lammps-stable
SRC=$HOME/src

mkdir -p "$SRC" && cd "$SRC"
[ -d lammps ] || git clone --depth 1 --branch stable https://github.com/lammps/lammps.git
cd lammps
git log -1 --format='LAMMPS commit %h %cd'
rm -rf build && mkdir build && cd build

# Packages: add -D PKG_<NAME>=yes for each one you need (list: lmp -h after building, or docs.lammps.org/Packages_list.html)
cmake ../cmake \
  -D CMAKE_INSTALL_PREFIX="$PREFIX" \
  -D CMAKE_BUILD_TYPE=Release \
  -D CMAKE_CXX_FLAGS="-O3 -march=native" \
  -D BUILD_MPI=yes -D BUILD_OMP=yes -D FFT=FFTW3 \
  -D PKG_MOLECULE=yes -D PKG_KSPACE=yes -D PKG_MANYBODY=yes -D PKG_RIGID=yes \
  -D PKG_EXTRA-PAIR=yes -D PKG_OPENMP=yes

cmake --build . -j "$SLURM_CPUS_PER_TASK"
cmake --install .
"$PREFIX/bin/lmp" -h | grep -A8 '^Installed packages'
echo "OK: $PREFIX/bin/lmp"
# -march=native makes a binary for the node it was built on (Zen 4: CPU and MEM partitions, gpun1).
# For gpun2/gpun3 (Zen 3), build there or remove -march=native.
```

Qué puedes cambiar:

- **`PREFIX`**: dónde queda instalado LAMMPS. Por defecto, en tu *home*. Para que lo use todo tu grupo, cámbialo a `/data/proyectos/<proyecto>/software/lammps-stable`.
- **Paquetes**: agrega `-D PKG_<NOMBRE>=yes` en la línea de `cmake` por cada paquete que necesites. La lista está en [docs.lammps.org/Packages_list.html](https://docs.lammps.org/Packages_list.html).
- **Otra versión**: en vez de `--branch stable`, usa una de las etiquetas de [github.com/lammps/lammps/tags](https://github.com/lammps/lammps/tags), por ejemplo `--branch <etiqueta>`.
- **Para `gpun2` o `gpun3`** (Zen 3): compila en esos nodos, o quita `-march=native`.

Al terminar, el archivo `compilar-lammps-<jobid>.out` muestra los paquetes instalados y termina con `OK: .../bin/lmp`.

### 2. Ejecutar tu simulación

```bash
#!/bin/bash
#SBATCH --job-name=lammps
#SBATCH --partition=CPU
#SBATCH --nodes=1
#SBATCH --ntasks=64
#SBATCH --time=1-00:00:00
#SBATCH --output=%x_%j.out

srun --mpi=pmix $HOME/software/lammps-stable/bin/lmp -in in.tu_archivo
```

Cambia `in.tu_archivo` por tu archivo de entrada y envía el script desde la carpeta donde está ese archivo.

!!! tip "Encadenar compilación y simulación"
    Envía la simulación cuando la compilación haya terminado. O envíala de inmediato, para que espere a que la compilación termine bien:

    ```bash
    sbatch compilar-lammps.sbatch               # responde: Submitted batch job <jobid>
    sbatch --dependency=afterok:<jobid> lammps.sbatch
    ```

!!! tip "Si el nodo falla, el trabajo empieza de nuevo"
    Si el nodo donde corre tu simulación falla, Slurm la vuelve a poner en la cola y empieza **desde el principio**. Guarda el avance con `restart` en tu archivo de entrada y continúa con `read_restart`. Ver [Si un nodo falla](../uso/slurm.md#si-un-nodo-falla-tu-trabajo-vuelve-a-empezar).

## Prueba rápida

Este script corre el ejemplo «melt» que trae LAMMPS, con `mpirun` y con `srun --mpi=pmix`, para comprobar que la compilación funciona:

```bash
#!/bin/bash
# Run the LAMMPS "melt" example two ways (mpirun and srun --mpi=pmix) to check the build.
#SBATCH --job-name=prueba-lammps
#SBATCH --partition=CPU
#SBATCH --nodes=1
#SBATCH --ntasks=16
#SBATCH --time=00:10:00
#SBATCH --output=prueba-lammps-%j.out
set -uo pipefail
LMP=$HOME/software/lammps-stable/bin/lmp
cd "$HOME/src/lammps/examples/melt"
echo "== mpirun";        mpirun -np "$SLURM_NTASKS" "$LMP" -in in.melt -log none | grep -E 'Loop time|Total wall|ERROR'
echo "== srun pmix";     srun --mpi=pmix "$LMP" -in in.melt -log none | grep -E 'Loop time|Total wall|ERROR'
```

Si las dos partes muestran `Loop time` y `Total wall time`, sin `ERROR`, LAMMPS está listo.

## GPU (KOKKOS)

Hay tres rutas, todas con el paquete KOKKOS de LAMMPS. Las dos en que compilas tú se probaron entre el 30-11 y el 01-12-2026 con LAMMPS 30 Sep 2026 (Update 1) y Kokkos 5.2.1:

| GPU | Nodo | Ruta | Versión |
|---|---|---|---|
| AMD MI210 | `gpun1`, 4 GPUs | [lo compilas tú](#amd-mi210-gpun1), con ROCm (ya instalado en `gpun1`) | la que elijas |
| NVIDIA RTX 6000 Ada | `gpun2`, `gpun3`, 4 GPUs cada uno | [lo compilas tú](#nvidia-rtx-6000-ada-tu-propia-compilacion), dentro de una imagen de NVIDIA | la que elijas |
| NVIDIA RTX 6000 Ada | `gpun2`, `gpun3` | [imagen lista de NVIDIA](#nvidia-rtx-6000-ada-ruta-rapida-sin-compilar), sin compilar | `stable_22Jul2025` (más antigua) |

En todas:

- Lanza siempre con **`srun --mpi=pmix`**. Sin eso, MPI falla al empezar con `OPAL ERROR: Unreachable`.
- Usa **un proceso MPI por GPU**: `--ntasks` igual al número de GPUs que pides.
- Agrega `-k on g <GPUs> -sf kk` a `lmp`.

Si compilas tú:

- **Versión**: `VERSION` elige qué versión se compila: `stable` (por defecto), `release`, `develop` o una etiqueta de [github.com/lammps/lammps/tags](https://github.com/lammps/lammps/tags).
- **Paquetes**: agrega `-D PKG_<NOMBRE>=yes` en el `cmake` por cada paquete que necesites.

Sobre la precisión: KOKKOS usa doble precisión por defecto. La MI210 es buena en doble precisión; la RTX 6000 Ada es lenta. Las versiones recientes de LAMMPS pueden compilar KOKKOS en precisión mixta: busca «Build the KOKKOS package» en el manual de tu versión.

En simulaciones largas, escribe archivos de reinicio (`restart`) para poder continuar (ver [Si un nodo falla](../uso/slurm.md#si-un-nodo-falla-tu-trabajo-vuelve-a-empezar)).

### AMD MI210 (`gpun1`)

Compilado y ejecutado en `gpun1`. Con 4 GPUs se probó el 12-11-2026 y funciona.

**1. Compilar** (una vez por versión). Guárdalo como `compilar-lammps-kokkos-mi210.sbatch` y envíalo con `sbatch compilar-lammps-kokkos-mi210.sbatch`. Al final corre el ejemplo «melt» en 1 GPU, como prueba:

```bash
#!/bin/bash
# Build LAMMPS with KOKKOS for the AMD MI210 GPUs (gpun1), using the ROCm already installed there.
# Use: sbatch compilar-lammps-kokkos-mi210.sbatch      Result: $PREFIX/bin/lmp
#SBATCH --job-name=lammps-kk-mi210
#SBATCH --partition=GPU
#SBATCH --nodelist=gpun1
#SBATCH --gres=gpu:mi210:1
#SBATCH --nodes=1
#SBATCH --cpus-per-task=32
#SBATCH --mem=64G
#SBATCH --time=01:30:00
#SBATCH --output=lammps-kk-mi210-%j.out
set -euo pipefail

VERSION=stable            # git branch or tag: stable (= latest stable, 30Sep2026), release, develop, or a tag
PREFIX=$HOME/software/lammps-kokkos-mi210-$VERSION   # group install: /data/proyectos/<proyecto>/software/...
SRC=$HOME/src/lammps-$VERSION
export PATH=/opt/rocm/bin:$PATH
export CXX=/opt/rocm/bin/hipcc   # KOKKOS for AMD GPUs must be compiled with ROCm's hipcc, not /usr/bin/c++

[ -d "$SRC" ] || git clone --depth 1 --branch "$VERSION" https://github.com/lammps/lammps.git "$SRC"
cd "$SRC"; git log -1 --format='LAMMPS commit %h %cd'
rm -rf build-kk-mi210 && mkdir build-kk-mi210 && cd build-kk-mi210

# basic.cmake = KSPACE MANYBODY MOLECULE RIGID; add -D PKG_<NAME>=yes for more.
# kokkos-hip.cmake already targets the MI210 (Kokkos_ARCH_VEGA90A = gfx90a); don't add another GPU arch.
cmake ../cmake \
  -C ../cmake/presets/basic.cmake \
  -C ../cmake/presets/kokkos-hip.cmake \
  -D CMAKE_CXX_COMPILER=/opt/rocm/bin/hipcc \
  -D CMAKE_INSTALL_PREFIX="$PREFIX" \
  -D CMAKE_BUILD_TYPE=Release \
  -D CMAKE_INSTALL_RPATH='/opt/rocm/llvm/lib;/opt/rocm/lib' \
  -D BUILD_MPI=yes

cmake --build . -j "$SLURM_CPUS_PER_TASK"
cmake --install .
"$PREFIX/bin/lmp" -h | grep -A8 '^Installed packages'

echo "== test: melt example on 1 MI210"
cd "$SRC/examples/melt"
export LD_LIBRARY_PATH=/opt/rocm/llvm/lib:/opt/rocm/lib:${LD_LIBRARY_PATH:-}   # only needed for builds without the RPATH line
srun --mpi=pmix -n 1 "$PREFIX/bin/lmp" -k on g 1 -sf kk -in in.melt -log none | grep -E 'KOKKOS|Loop time|ERROR|WARNING' || true
```

**2. Ejecutar tu simulación** (`ejecutar-lammps-mi210.sbatch`, desde la carpeta de tu archivo de entrada). Pon en `VERSION` la misma que compilaste:

```bash
#!/bin/bash
# LAMMPS with KOKKOS on the AMD MI210 GPUs (node gpun1, 4 GPUs). Build first with compilar-lammps-kokkos-mi210.sbatch.
#SBATCH --job-name=lammps-mi210
#SBATCH --partition=GPU
#SBATCH --nodelist=gpun1
#SBATCH --gres=gpu:mi210:4          # 1 to 4 GPUs; keep ntasks = number of GPUs
#SBATCH --nodes=1
#SBATCH --ntasks=4
#SBATCH --cpus-per-task=8
#SBATCH --time=1-00:00:00
#SBATCH --output=lammps-mi210-%j.out
VERSION=stable            # the same VERSION you built with compilar-lammps-kokkos-mi210.sbatch
LMP=$HOME/software/lammps-kokkos-mi210-$VERSION/bin/lmp
export LD_LIBRARY_PATH=/opt/rocm/llvm/lib:/opt/rocm/lib:${LD_LIBRARY_PATH:-}
srun --mpi=pmix "$LMP" -k on g "$SLURM_NTASKS" -sf kk -in in.tu_archivo
```

### NVIDIA RTX 6000 Ada: tu propia compilación

Sirve para cualquier versión de LAMMPS. Compilado y ejecutado en Chuchunco con **1 GPU** (`gpun2`, `gpun3`); con varias GPUs: «por confirmar».

En los tres scripts, cambia `PROYECTO` por el nombre de tu proyecto.

**1. Guardar la imagen de compilación** (una vez; unos 13 GB). Descarga la imagen HPC SDK de NVIDIA a la carpeta de tu proyecto y le agrega `python3`. Guárdalo como `importar-nvhpc.sbatch` y envíalo con `sbatch importar-nvhpc.sbatch`:

```bash
#!/bin/bash
# Download NVIDIA's HPC SDK image (nvcc + compilers + Open MPI) once, add python3 (LAMMPS's CMake needs it;
# the image has none), and save it as one file in your project folder. It is the build environment for
# LAMMPS-KOKKOS on the RTX 6000 Ada (no CUDA toolkit on the nodes). ~13 GB, 20-40 min.
# Use: edit PROYECTO, then  sbatch importar-nvhpc.sbatch
# Newer tags: https://catalog.ngc.nvidia.com/orgs/nvidia/containers/nvhpc/tags (keep a -devel-cuda13.x-ubuntu24.04 one)
#SBATCH --job-name=importar-nvhpc
#SBATCH --partition=CPU
#SBATCH --nodes=1
#SBATCH --cpus-per-task=16
#SBATCH --mem=64G
#SBATCH --time=01:30:00
#SBATCH --output=importar-nvhpc-%j.out
set -euo pipefail
PROYECTO=mi-proyecto
TAG=26.5-devel-cuda13.2-ubuntu24.04
DEST=/data/proyectos/$PROYECTO/containers
BASE=$DEST/nvhpc-$TAG.sqsh            # NVIDIA's image as downloaded
OUT=$DEST/nvhpc-$TAG-py.sqsh          # the same + python3 (the one the scripts use)
mkdir -p "$DEST"
[ -f "$BASE" ] || enroot import -o "$BASE" "docker://nvcr.io#nvidia/nvhpc:$TAG"

# Add python3 in a throwaway copy on the node's local disk, then export it as a new image.
# NVIDIA/MELLANOX=void: no GPU or InfiniBand needed here (the mellanox hook fails on our nodes).
NAME=nvhpc-py-$SLURM_JOB_ID
enroot create -n "$NAME" "$BASE"
enroot start --root --rw -e NVIDIA_VISIBLE_DEVICES=void -e MELLANOX_VISIBLE_DEVICES=void "$NAME" sh -c '
  apt-get -o APT::Sandbox::User=root update -qq &&
  DEBIAN_FRONTEND=noninteractive apt-get -o APT::Sandbox::User=root install -y -qq --no-install-recommends python3 &&
  apt-get clean && python3 --version'
enroot export -f -o "$OUT" "$NAME"
enroot remove -f "$NAME"
ls -lh "$BASE" "$OUT"
echo "You can delete $BASE once the build works (rm $BASE)."
```

**2. Compilar** (una vez por versión; unos 15 minutos, en un nodo de la partición `CPU`). Guárdalo como `compilar-lammps-kokkos-rtx.sbatch` y envíalo con `sbatch compilar-lammps-kokkos-rtx.sbatch`:

```bash
#!/bin/bash
# Build LAMMPS (any version) with KOKKOS for the NVIDIA RTX 6000 Ada (gpun2, gpun3; sm_89),
# inside NVIDIA's HPC SDK image (nvcc, cuFFT, Open MPI). Runs on a CPU node: no GPU is needed to compile.
# First, once: sbatch importar-nvhpc.sbatch.   Use: sbatch compilar-lammps-kokkos-rtx.sbatch
# Result: $PREFIX/bin/lmp, to be run INSIDE the same image (ejecutar-lammps-rtx-propio.sbatch).
# Tested 30-11/01-12-2026 as victor.pinto: LAMMPS 30Sep2026 Update 1, Kokkos 5.2.1, melt on 1 RTX 6000 Ada OK.
#SBATCH --job-name=lammps-kk-rtx
#SBATCH --partition=CPU
#SBATCH --nodes=1
#SBATCH --cpus-per-task=32
#SBATCH --mem=64G
#SBATCH --time=02:00:00
#SBATCH --output=lammps-kk-rtx-%j.out
set -euo pipefail
PROYECTO=mi-proyecto
IMG=/data/proyectos/$PROYECTO/containers/nvhpc-26.5-devel-cuda13.2-ubuntu24.04-py.sqsh
VERSION=stable            # git branch or tag: stable (= latest stable, 30Sep2026), release, develop, or e.g. stable_30Sep2026_update1
PREFIX=/data/proyectos/$PROYECTO/software/lammps-kokkos-rtx-$VERSION
SRC=/data/proyectos/$PROYECTO/src/lammps-$VERSION
mkdir -p "$(dirname "$SRC")" "$PREFIX"
[ -d "$SRC" ] || git clone --depth 1 --branch "$VERSION" https://github.com/lammps/lammps.git "$SRC"
git -C "$SRC" log -1 --format='LAMMPS commit %h %cd'

# NVIDIA_VISIBLE_DEVICES=void, MELLANOX_VISIBLE_DEVICES=void: let this image start on a node without NVIDIA GPUs or InfiniBand
# (the HPC SDK image asks for both; Enroot's mellanox hook fails on our nodes, which have no InfiniBand).
# Packages: basic.cmake = KSPACE MANYBODY MOLECULE RIGID; add -D PKG_<NAME>=yes for more.
# Precision: the RTX 6000 Ada is slow in double precision. Recent LAMMPS versions can build KOKKOS in
# mixed/single precision; see "Build the KOKKOS package" in the manual of YOUR version for the option.
NVIDIA_VISIBLE_DEVICES=void MELLANOX_VISIBLE_DEVICES=void srun --container-image="$IMG" --container-workdir="$SRC" bash -c "
  set -e
  which nvcc mpicxx; nvcc --version | tail -1
  rm -rf build-kk-rtx && mkdir build-kk-rtx && cd build-kk-rtx
  cmake ../cmake -C ../cmake/presets/basic.cmake \
    -D PKG_KOKKOS=yes -D Kokkos_ENABLE_CUDA=yes -D Kokkos_ENABLE_OPENMP=yes \
    -D Kokkos_ARCH_ADA89=yes -D Kokkos_ARCH_ZEN3=yes \
    -D CMAKE_CXX_COMPILER=$SRC/lib/kokkos/bin/nvcc_wrapper \
    -D FFT_KOKKOS=CUFFT -D BUILD_MPI=yes -D BUILD_OMP=yes \
    -D CMAKE_BUILD_TYPE=Release -D CMAKE_INSTALL_PREFIX=$PREFIX
  cmake --build . -j $SLURM_CPUS_PER_TASK
  cmake --install .
  # lmp -h cannot run here: a CPU node has no NVIDIA driver (libcuda.so.1). The package list is printed by the GPU test.
"
echo "Built: $PREFIX/bin/lmp  (test it with ejecutar-lammps-rtx-propio.sbatch, examples/melt)"
```

**3. Ejecutar tu simulación** (`ejecutar-lammps-rtx-propio.sbatch`, desde la carpeta de tu archivo de entrada). Si cambiaste `VERSION` al compilar, cambia `stable` por esa versión en la línea `LMP=`:

```bash
#!/bin/bash
# Run your own LAMMPS-KOKKOS build (compilar-lammps-kokkos-rtx.sbatch) on the RTX 6000 Ada, inside the same image.
# Tested 01-12-2026 (melt, 1 GPU): OK. The 'Sorry! ... help-pmix-mca-base.txt' boxes are harmless noise from the image's MPI.
#SBATCH --job-name=lammps-rtx
#SBATCH --partition=GPU
#SBATCH --gres=gpu:rtx6000ada:4     # 1 to 4 GPUs; keep ntasks = number of GPUs
#SBATCH --nodes=1
#SBATCH --ntasks=4
#SBATCH --cpus-per-task=8
#SBATCH --time=1-00:00:00
#SBATCH --output=lammps-rtx-%j.out
PROYECTO=mi-proyecto
IMG=/data/proyectos/$PROYECTO/containers/nvhpc-26.5-devel-cuda13.2-ubuntu24.04-py.sqsh
LMP=/data/proyectos/$PROYECTO/software/lammps-kokkos-rtx-stable/bin/lmp
# MELLANOX_VISIBLE_DEVICES=void: no InfiniBand here (otherwise the image fails to start).
# $(pwd -P) = the real folder (/data/proyectos/...); a log/ folder must be group-writable (chmod g+w log).
export OMP_PROC_BIND=spread OMP_PLACES=threads
MELLANOX_VISIBLE_DEVICES=void srun --mpi=pmix --container-image="$IMG" --container-workdir="$(pwd -P)" \
  "$LMP" -k on g "$SLURM_NTASKS" -sf kk -in in.tu_archivo
```

Los recuadros `Sorry! ... help-pmix-mca-base.txt` que aparecen al principio son inofensivos.

### NVIDIA RTX 6000 Ada: ruta rápida, sin compilar

Usa la imagen lista de NVIDIA `nvcr.io/nvidia/lammps:stable_22Jul2025`. Es una **versión más antigua** de LAMMPS que la de las otras rutas.

**1. Guardar la imagen** en la carpeta de tu proyecto (una vez; unos 2 GB). Cambia `PROYECTO` por el nombre de tu proyecto, guárdalo como `importar-imagen-lammps.sbatch` y envíalo con `sbatch importar-imagen-lammps.sbatch`:

```bash
#!/bin/bash
# Download NVIDIA's LAMMPS image once and save it as one file in your project folder (~2 GB, 5-10 min).
# Use: edit PROYECTO, then  sbatch importar-imagen-lammps.sbatch
#SBATCH --job-name=importar-lammps
#SBATCH --partition=CPU
#SBATCH --nodes=1
#SBATCH --cpus-per-task=8
#SBATCH --mem=32G
#SBATCH --time=00:30:00
#SBATCH --output=importar-lammps-%j.out
set -euo pipefail
PROYECTO=mi-proyecto
DEST=/data/proyectos/$PROYECTO/containers
mkdir -p "$DEST"
enroot import -o "$DEST/lammps-stable_22Jul2025.sqsh" 'docker://nvcr.io#nvidia/lammps:stable_22Jul2025'
ls -lh "$DEST/lammps-stable_22Jul2025.sqsh"
```

**2. Ejecutar tu simulación** (`ejecutar-lammps-rtx.sbatch`, desde la carpeta de tu archivo de entrada; cambia `PROYECTO` aquí también):

```bash
#!/bin/bash
# LAMMPS with KOKKOS on the NVIDIA RTX 6000 Ada GPUs (gpun2, gpun3; 4 GPUs each), using NVIDIA's ready-made image.
# First, once: sbatch importar-imagen-lammps.sbatch  (saves the image in your project folder)
#SBATCH --job-name=lammps-rtx
#SBATCH --partition=GPU
#SBATCH --gres=gpu:rtx6000ada:4     # 1 to 4 GPUs; keep ntasks = number of GPUs
#SBATCH --nodes=1
#SBATCH --ntasks=4
#SBATCH --cpus-per-task=8
#SBATCH --time=1-00:00:00
#SBATCH --output=lammps-rtx-%j.out
PROYECTO=mi-proyecto
IMG=/data/proyectos/$PROYECTO/containers/lammps-stable_22Jul2025.sqsh
# $(pwd -P) = the real folder (/data/proyectos/...): inside the container all of /data is visible, but /home/proyectos/... does not exist.
# Output goes next to this script; a folder like log/ must be writable by your project group (chmod g+w log).
# The image has one LAMMPS per GPU generation; sm86 is the one that runs on the RTX 6000 Ada (sm89).
srun --mpi=pmix --container-image="$IMG" --container-workdir="$(pwd -P)" bash -c '
  d=/usr/local/lammps/sm86; export LD_LIBRARY_PATH=$d/lib:$LD_LIBRARY_PATH
  $d/bin/lmp -k on g $SLURM_NTASKS -sf kk -in in.tu_archivo'
```

El contenedor empieza en `--container-workdir="$(pwd -P)"` porque en Chuchunco `/home/proyectos` y `/data/proyectos` son la misma carpeta, pero dentro de un contenedor solo existe `/data/proyectos`: `pwd -P` da la ruta real.

- LAMMPS avisa que no está compilado para esta tarjeta exacta (usa la versión `sm86`). Funciona.
- La imagen corre en **doble precisión** y trae un conjunto fijo de paquetes: `lmp -h` los lista. Si necesitas otros paquetes o precisión mixta, usa [tu propia compilación](#nvidia-rtx-6000-ada-tu-propia-compilacion).

## Cómo citarlo

«por confirmar»

## Ayuda

- Documentación oficial: [docs.lammps.org](https://docs.lammps.org/).
- Si algo no compila o no corre, escríbenos a hpc.fisica@usach.cl con el script que usaste y el archivo `.out` del trabajo.

# TensorFlow y Keras

## Qué es

TensorFlow es una biblioteca de Python para aprendizaje automático en GPU. Keras es la interfaz para definir y entrenar redes neuronales; viene con TensorFlow.

## Versión y cómo se ofrece

Depende de la GPU (ver [Software disponible](catalogo.md)):

| GPU | Cómo se ofrece | Soporte | Versión |
|---|---|---|---|
| AMD MI210 (`gpun1`) | imagen compartida | Mantenido | TensorFlow 2.18.1, Keras 3.10.0 |
| NVIDIA RTX 6000 Ada (`gpun2`, `gpun3`) | tu entorno de Python (no hay imagen compartida) | Probado | TensorFlow 2.20.0, Keras 3 |

**Imagen para las MI210:** `/data/containers/tensorflow-rocm/tensorflow-rocm-6.4.2-2.18.1.sqsh`

- Contiene TensorFlow 2.18.1, Keras 3.10.0, ROCm 6.4.2, Python 3.12 y Ubuntu 24.04. No sirve para las GPUs NVIDIA.
- Origen: `rocm/tensorflow:rocm6.4.2-py3.12-tf2.18-dev` (AMD, Docker Hub), sin modificar.
- Probada el 30-11-2026 en `gpun1` con 1 GPU: GPU visible, multiplicación de matrices en fp16 a 89,9 TFLOPS y entrenamiento con Keras, bien.
- Cómo se mantiene: igual que las otras [imágenes compartidas](pytorch.md#como-se-mantienen-las-imagenes-compartidas).

**Entorno para las RTX 6000 Ada:** probado el 30-11-2026 con 1 GPU: GPU visible, 91,8 TFLOPS en fp16 y entrenamiento con Keras, bien.

## Cómo usarlo

=== "NVIDIA (gpun2, gpun3)"
    Crea tu entorno una vez. Las bibliotecas de CUDA vienen con `pip`; no necesitas nada más:

    ```bash
    python3 -m venv ~/venvs/tf
    ~/venvs/tf/bin/pip install "tensorflow[and-cuda]"
    ```

    Script del trabajo:

    ```bash
    #!/bin/bash
    #SBATCH --job-name=tensorflow
    #SBATCH --partition=GPU
    #SBATCH --gres=gpu:rtx6000ada:1
    #SBATCH --cpus-per-task=8
    #SBATCH --mem=32G
    #SBATCH --time=02:00:00
    #SBATCH --output=%x_%j.out

    ~/venvs/tf/bin/python mi_script.py
    ```

=== "AMD (gpun1)"
    ```bash
    srun -p GPU --gres=gpu:mi210:1 -c 8 --mem=32G -t 2:00:00 \
      --container-image=/data/containers/tensorflow-rocm/tensorflow-rocm-6.4.2-2.18.1.sqsh \
      --container-workdir="$(pwd -P)" \
      python3 mi_script.py
    ```

    Lo mismo como script de `sbatch`, para enviarlo desde la carpeta de tu código:

    ```bash
    #!/bin/bash
    #SBATCH --job-name=tensorflow
    #SBATCH --partition=GPU
    #SBATCH --gres=gpu:mi210:1
    #SBATCH --cpus-per-task=8
    #SBATCH --mem=32G
    #SBATCH --time=02:00:00
    #SBATCH --output=%x_%j.out

    srun --container-image=/data/containers/tensorflow-rocm/tensorflow-rocm-6.4.2-2.18.1.sqsh \
         --container-workdir="$(pwd -P)" \
         python3 mi_script.py
    ```

    Todo `/data` se ve dentro del contenedor (tu *home* y `/data/proyectos`), y `--container-workdir="$(pwd -P)"` hace que el programa parta en la carpeta desde donde lo envías. La imagen (23 GB) se descomprime en el nodo al partir cada trabajo: cuenta con 2 a 4 minutos.

!!! warning "No uses la imagen de Docker de Google"
    No uses `tensorflow/tensorflow:<versión>-gpu` en Chuchunco: TensorFlow no encuentra la GPU dentro de ella (su cuDNN es más antigua que la que TensorFlow necesita).

### Keras sin TensorFlow

Keras 3 también corre sobre las [imágenes compartidas de PyTorch](pytorch.md): dentro del contenedor, `pip install --user keras` y `export KERAS_BACKEND=torch` (probado: por confirmar).

## Prueba rápida

=== "NVIDIA (gpun2, gpun3)"
    ```bash
    srun -p GPU --gres=gpu:rtx6000ada:1 --cpus-per-task=8 --mem=32G --time=00:10:00 \
         ~/venvs/tf/bin/python -c "import tensorflow as tf; print(tf.config.list_physical_devices('GPU'))"
    ```

=== "AMD (gpun1)"
    ```bash
    srun -p GPU --gres=gpu:mi210:1 --cpus-per-task=8 --mem=32G --time=00:20:00 \
         --container-image=/data/containers/tensorflow-rocm/tensorflow-rocm-6.4.2-2.18.1.sqsh \
         python3 -c "import tensorflow as tf; print(tf.config.list_physical_devices('GPU'))"
    ```

Debe mostrar una GPU en la lista:

```text
[PhysicalDevice(name='/physical_device:GPU:0', device_type='GPU')]
```

## Cómo citarlo

«por confirmar»

## Ayuda

- Documentación oficial: [tensorflow.org](https://www.tensorflow.org/) y [keras.io](https://keras.io/).
- Dudas: hpc.fisica@usach.cl.

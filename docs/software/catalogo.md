# Software disponible

| Software | Versión | Cómo se ofrece | Soporte | Página |
|---|---|---|---|---|
| PyTorch | 2.14 (NVIDIA) · 2.6.0 (AMD) | imagen compartida | Mantenido | [PyTorch](pytorch.md) |
| TensorFlow, Keras | 2.18.1 (AMD) · 2.20.0 (NVIDIA) | imagen compartida (MI210) · tu entorno de Python (RTX 6000 Ada) | Mantenido (MI210) · Probado (RTX 6000 Ada) | [TensorFlow](tensorflow.md) |
| LAMMPS | 30 Sep 2026 (Update 1) | receta (CPU, MI210, RTX 6000 Ada) | Probado | [LAMMPS](lammps.md) |
| MATLAB | R2026b | imagen compartida (licencia de red de la USACH) | Mantenido (en prueba) | [MATLAB](matlab.md) |
| gnuplot | «por confirmar» | del sistema | — | [gnuplot](gnuplot.md) |
| GCC (C, C++, Fortran), CMake, OpenMPI, FFTW | GCC 13 · CMake «por confirmar» · OpenMPI 4.1.6 · FFTW 3.3.10 | del sistema | — | [Compilar](compilar.md) |
| NumPy, SciPy, Matplotlib, Astropy y otros paquetes de Python | la que instales | tu entorno de Python | — | [Python](python.md) |

- **Mantenido**: C3P lo mantiene funcionando y actualizado (por ejemplo, una imagen compartida).
- **Probado**: C3P probó la receta una vez en Chuchunco; tú lo compilas y lo ejecutas.
- **En prueba**: ya funciona, pero estamos recibiendo comentarios de los primeros usuarios y puede cambiar.

Lo «del sistema» viene instalado en todas las máquinas. Tu entorno de Python lo mantienes tú.

¿No está lo que buscas? Ver [Cómo conseguir software](index.md).

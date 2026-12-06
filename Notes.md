# Computer Architecture & OpenMP & Parallel Programming :smirk_cat:

## 1. Computer Architecture Background

### Classes of computers

- PMD (Personal Mobile Device): celulares, tablets → bajo costo y consumo, flash memory.
- Desktop: computadoras personales → price-performance.
- Servers: servicios a gran escala → availability, scalability, throughput.
- Clusters: computadoras conectadas por LAN que trabajan como una sola. *ej.* SaaS, streaming.
- Embedded: procesador dentro de otro producto, para una tarea específica. *ej.* lavadora.

## 2. Parallelism

- Concurrency: varias tareas avanzan durante el mismo periodo, se pueden turnar en un core.
- Parallelism: varias tareas u operaciones se ejecutan al mismo tiempo. *ej.* multicore, SIMD.
- Process: programa en ejecución, tiene su propio espacio de memoria y recursos.
- Thread: flujo de ejecución dentro de un process. Comparte memoria con los demás threads, pero tiene su propio stack, registros y program counter. Menos overhead que un process.

### OpenMP

- API (Application Programming Interface) para multithreading en shared memory (C/C++/Fortran).

3 componentes:
1. Compiler directives: `#pragma omp ...`
2. Runtime library: funciones `omp_*`.
3. Environment variables: *ej.* `OMP_NUM_THREADS`.

Solution stack: usuario → aplicación → compiler/directives y librería → runtime/OS → hardware con shared memory.

Fork-join: un thread inicial → fork (se crea un team) → región paralela → join → continúa un solo thread.

### Tipos de paralelismo

- DLP (Data-Level): misma operación sobre distintos datos. *ej.* píxeles.
- TLP (Task-Level): distintas tareas independientes. TLP can also be Thread-Level Parallelism → ejecución de múltiples threads, pueden compartir datos e interactuar.
- ILP (Instruction-Level): instrucciones que se traslapan (pipelining, speculative execution).
- Vector architectures/GPU: aprovechan DLP.
- Thread-Level en hardware: multicore, threads que pueden interactuar (tightly coupled).
- RLP (Request-Level): requests independientes, *ej.* servidor.

### Flynn's taxonomy

- SISD → Single Instruction, Single Data (uniprocessor, von Neumann).
- SIMD: → Single Instruction, Multiple Data (GPUs, vector).
- MISD: → Multiple Instruction, Single Data (poco común).
- MIMD → Multiple Instruction, Multiple Data (multicore, clusters).

## 3. Architecture and Technology Trends

- ISA (Instruction Set Architecture): lo que ve el programmer/compiler → instrucciones, operandos, addressing modes, encoding, control de flujo.
- Organization/microarchitecture: cómo se implementa la ISA → CPU, memory system e interconexiones.
- Core: procesador dentro de un chip. Multicore → varios cores en el mismo chip.
- Bandwidth: cantidad de trabajo/datos por unidad de tiempo (throughput).
- Latency: tiempo que tarda una operación (response time).

Bandwidth ha mejorado más que latency → conviene acceder a datos contiguos y en bloques.

## 4. First OpenMP Program

Ejemplo que vimos en clase con OpenMP.


```c
#pragma omp parallel
{
    int ID = omp_get_thread_num();
    printf("Procesadores(%d)", ID);
    printf("Multiples(%d)", ID);
    printf("en accion(%d)", ID);
}
```
Output no determinista → no hay un orden de ejecución garantizado entre threads.

- `#include "omp.h"`: permite usar las funciones de OpenMP.
- `#pragma omp parallel` → se crea un team de threads, todos ejecutan el mismo bloque.
- `omp_get_thread_num()`: ID de cada thread, empezando en 0.

Para compilar:

```powershell
gcc -fopenmp hello_omp.c -o hello_omp.exe
.\hello_omp.exe
```

`-fopenmp` → habilita OpenMP. Podemos definir el número de threads con `OMP_NUM_THREADS` en consola o directamente en el código con `omp_set_num_threads()`.

## 5. Computing Pi with OpenMP

Ejemplo del cálculo de Pi que trabajamos en clase. Se busca aproximar el área bajo la curva dividiéndola en pequeños rectángulos (más rectángulos → mejor aproximación → más operaciones).

```c
#define NUM_THREADS 4

paso = 1.0/num_pasos;
omp_set_num_threads(NUM_THREADS);

t1 = omp_get_wtime();

#pragma omp parallel
{
    int i, id, nthrds;
    double x;

    id = omp_get_thread_num();
    nthrds = omp_get_num_threads();

    if (id==0) nthreads=nthrds;
    for (i=id, sum[id]=0.0;i<num_pasos;i=i+nthrds){
        x=(i+0.5)*paso;
        sum[id]+=4.0/(1.0+x*x);
    }
}

for (i=0,pi=0.0;i<nthreads;i++){
    pi+=sum[i]*paso;
}

t2=omp_get_wtime();
tiempo=t2-t1;
```

- num_pasos: cantidad de rectángulos, paso: ancho de cada rectángulo.
- Cada thread empieza desde su ID y va saltando iteraciones (round robin).
- sum[] → cada hilo acumula su parte del cálculo en una posición distinta, avoids race conditions.
- Al salir de la región paralela se juntan los resultados parciales.
- omp_get_wtime() → medir el tiempo de ejecución y comparar con la versión serial.

Variables:
- Shared: sum, paso, num_pasos, nthreads.
- Private: i, id, nthrds, x (declaradas dentro de la región paralela).

## 6. Performance Metrics and Speedup

### Dependability

- MTTF (Mean Time To Failure): tiempo promedio hasta una falla → reliability.
- MTTR (Mean Time To Repair): tiempo promedio de reparación.
- Failure rate: frecuencia de fallas; FIT → fallas por cada mil millones de horas.
- Availability: proporción del tiempo que el sistema está disponible. Mayor MTTF y menor MTTR → mejor availability.

### Performance

- Menor execution time → mayor performance.
- Benchmark: programa de prueba para comparar sistemas.
- EEMBC: benchmarks de embedded systems, kernels pequeños.
- SPEC: programas reales; compara contra una máquina de referencia y usa media geométrica de los ratios. Mayor score → mejor performance. *ej.* SPEC OMPG2012.
- Speedup: cuántas veces más rápido corre un programa respecto al original → dividir el tiempo original entre el nuevo. Si tarda la mitad, speedup de 2x.
- Amdahl's Law: el speedup está limitado por la parte que no se puede mejorar/paralelizar. *ej.* si solo se paraleliza el 90%, el límite ideal es 10x.
- IC (Instruction Count): número de instrucciones ejecutadas.
- CPI (Cycles Per Instruction): ciclos promedio por instrucción; depende de la mezcla de instrucciones.
- CPU time: depende del IC, CPI y clock rate. Mejorar instrucciones que se usan mucho puede ser más útil que mejorar muchísimo una instrucción poco frecuente.

## 7. BMP Images and Memory

Sobre los códigos que nos compartió el profe y de lo que implementamos en clase.

### BMP format

BMP sin compresión (header típico de 54 bytes): file header → info header → palette si aplica → pixel data.

Offsets importantes (en bytes):
- 0: firma BM; 2: file size.
- 10: pixel data offset; 14: tamaño del info header.
- 18: width; 22: height (signed).
- 28: bits per pixel; 30: compression (0 = sin compresión).

Little endian → Width: bytes 18–21; height: 22–25. Para reconstruir estos valores usamos shifts de 0, 8, 16 y 24 bits (equivalente a multiplicar por potencias de 256).

- 24 bpp: 3 bytes por pixel, BGR en el archivo.
- 8 bpp grayscale: 1 byte por pixel, índice de una palette de 256 entradas (B,G,R,0).
- Bottom-up: primero se guarda la fila de abajo. Height negativo → top-down.
- Padding: completar cada fila hasta un múltiplo de 4 bytes. Stride → tamaño de la fila incluyendo padding. *ej.* 5 píxeles RGB ocupan 15 bytes + 1 de padding.
- El buffer: RGB interleaved, bottom-up, sin padding. Al guardar se vuelve a BGR y se agrega padding.

### Memory allocation

Jerarquía: registers → cache → RAM → disk.

Características de memoria: location, capacity, transfer unit, access method, performance, physical type, organization.

- Static/fixed-size array: tamaño fijo definido de antemano.
- Dynamic allocation: reservar en heap cuando se conoce el tamaño en runtime.
- `malloc`: bloque contiguo sin inicializar, regresa NULL si falla.
- `calloc`: reserva e inicializa en cero.
- `sizeof`: tamaño en bytes de un tipo.
- `free`: liberar memoria reservada. No acceder a la memoria después de liberarla.
- Memory leak: perder memoria reservada sin liberarla → crece el uso de RAM.

Conviene cargar la imagen a RAM y procesarla ahí en vez de acceder al disco pixel por pixel.

### Images in memory

La imagen es 2D pero la memoria es lineal.

- Row-major: almacenar fila por fila. Para localizar un pixel se consideran width, fila, columna y número de canales. División entera → fila, módulo → columna (usando el índice de pixel).
- Interleaved: RGB RGB RGB... (mi implementación).
- Planar: un arreglo separado por canal.
- Vecinos horizontales: avanzar o retroceder un pixel; verticales: una fila completa.
- Input/output buffers separados → no modificar píxeles que todavía se necesitan leer. `image_replace` libera el buffer viejo y asigna el nuevo.

### Image processing

- Grayscale: promedio ponderado de RGB.
- Horizontal flip: invertir columnas dentro de cada fila.
- Vertical flip: invertir el orden de las filas; se puede usar `memcpy` si el formato no cambia.
- Indexing errors: off-by-one, olvidar canales/padding, acceso fuera de límites. `while(!feof(f))` puede hacer una lectura extra → revisar `fread`.

Experimentos:
- Transponer la imagen y aplicar un flip → rotación de 90°, (width y height se intercambian).
- Invertir todo el arreglo por pixeles (not bytes) → combinación de ambos flips → rotación de 180°.
  

### Masks and blur

- Mask: aplicar pesos a los píxeles vecinos dentro de una ventana (*ej.* 3×3, 5×5) y sumar los resultados. Zero padding → lo que queda fuera cuenta como cero!!
- Box blur: promedio de los vecinos → suaviza la imagen. En la implementación es separable: pasada horizontal → buffer temporal → pasada vertical. En bordes solo se cuentan vecinos válidos.
- Revisar fila y columna antes de acceder al buffer para no saltar a otra fila o leer fuera de memoria.

### Derivatives / edge detection

Diferencia absoluta entre píxeles adyacentes:
- X → resalta edges verticales.
- Y → resalta edges horizontales.
- Zona uniforme → negro; cambio brusco → claro.

Usar `int` para la resta antes de `abs` (puede ser negativa), después convertir a byte. En los bordes sin vecino se usa cero!! Not Sobel.

### Histogram and equalization

- Histogram: conteo de píxeles por intensidad (0–255), por canal. No contar el header ni padding.
- PDF: probabilidad de encontrar cierta intensidad.
- CDF: probabilidad acumulada hasta esa intensidad, va de 0 a 1.
- Equalization: redistribuir intensidades usando la CDF para aprovechar el rango y mejorar contraste.

Proceso: histogram → CDF → tabla de nuevos valores → reemplazar cada pixel.

### Parallelizing images

- DLP: repartir filas entre threads, input shared de solo lectura y cada thread escribe su parte del output.
- Blur: barrera entre pasada horizontal y vertical.
- Histogram: cada thread usa su propio histograma y al final se suman → evita races.
- CDF: hay dependencia entre elementos → serial para 256 niveles; prefix sum por bloques para arreglos grandes.
- Load balancing: static si las filas cuestan lo mismo; dynamic/guided si varían.

## 8. OpenMP Constructs and Clauses

### Parallel clauses

- `if(expr)`: región paralela si se cumple la condición; si no, un solo thread.
- `num_threads(n)`: threads solicitados para esa región, tiene prioridad sobre la configuración general.
- `shared`: misma variable para todos.
- `private`: copia por thread, sin inicializar.
- `firstprivate`: copia por thread con el valor inicial de la variable original.
- `default(shared/none)`: regla de variables no especificadas; con `none` se deben declarar explícitamente las que correspondan.
- `copyin`: copia el valor del thread inicial a las variables `threadprivate` de los demás.
- `reduction`: acumulador privado por thread y combinación final. *ej.* `reduction(+:sum)` → hace automáticamente la suma que hicimos a mano para pi.

### Work-sharing

No crean threads por sí solos, reparten trabajo dentro de un team:
- `omp for`: reparte iteraciones, índice del loop private.
- `omp sections`: bloques independientes, cada `section` se ejecuta una vez por un thread.
- `omp single`: un solo thread ejecuta el bloque.
- `omp parallel for`: creación del team + reparto del loop.

Varios loops dentro de una región `parallel` → se reutiliza el mismo team.

### Synchronization / scheduling

- Barrier: todos esperan hasta que termine el último. Implícita al final de `parallel`, `for`, `sections`, `single`.
- `nowait`: elimina la barrera de work-sharing si no hay dependencias. No elimina el join de `parallel`.
- Load balancing: repartir trabajo para evitar threads esperando mientras otro sigue ocupado.

`schedule(kind, chunk)` → reparto de iteraciones:
- `static`: reparto antes de ejecutar, poco overhead. *ej.* `static,1` → round robin como en pi.
- `dynamic`: el thread que termina pide otro chunk; útil si las tareas tienen costos distintos.
- `guided`: como dynamic pero los chunks empiezan grandes y se van reduciendo.
- `runtime`: se decide al ejecutar con `OMP_SCHEDULE`. En PowerShell: `$env:OMP_SCHEDULE = "dynamic,4"`.


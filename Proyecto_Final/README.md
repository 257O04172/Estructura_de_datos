![Institución](https://img.shields.io/badge/Institución-ITSX-800000?style=for-the-badge)
![Carrera](https://img.shields.io/badge/Carrera-Ingeniería%20en%20Sistemas%20Computacionales-003366?style=for-the-badge)
![Materia](https://img.shields.io/badge/Materia-AED--1026%20Estructura%20de%20Datos-2E7D32?style=for-the-badge)
![Lenguaje](https://img.shields.io/badge/Java-JDK%2017+-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)

---
# 🚀 Proyecto Integrador de Cierre de Curso: Mini-Buscador de Productos con Duelo de Búsquedas en Java

> **📌 PRÁCTICA FINAL DE CIERRE DE CURSO — UNIDAD 6: MÉTODOS DE BÚSQUEDA (TABLAS HASH)**

---

## 🏛️ Datos Institucionales y de Cátedra

* **Institución:** Instituto Tecnológico Superior de Xalapa (ITSX) — Tecnológico Nacional de México
* **Carrera:** Ingeniería en Sistemas Computacionales (ISC)
* **Asignatura:** AED-1026 Estructura de Datos (Sistema Sabatino)
* **Semestre y Grupo:** 3° Semestre — Grupo `"B"`
* **Docente Titular de la Cátedra:** **Ing. Víctor Hugo Vásquez Herrera**
* **Tipo de Evaluación:** Proyecto Integrador en Clase (Cierre de Curso — Unidad 6)
* **Repositorio Oficial:** [ESTRUCTURA-DE-DATOS / PROYECTO FINAL](https://github.com/AngieeBotello07/ESTRUCTURA-DE-DATOS/tree/main/PROYECTO%20FINAL)

### 👥 Auditoría y Práctica de los Alumnos (Bajo la Cátedra del Ing. Víctor Hugo Vásquez Herrera)

Este repositorio y su implementación en Java fueron desarrollados, probados y auditados colaborativamente por los estudiantes:

1. **Óscar Lozada Vargas** 
2. **María Fátima Sánchez Landa** 
3. **María de los Angeles Rocha Botello** 

---

## 🎯 Objetivo del Proyecto

Aplicar los fundamentos de **Tablas Hash** y **Exploración Lineal (*Linear Probing*)** completando el código base en Java sobre arreglos estáticos tradicionales (`Producto[]`), sin utilizar `HashMap`, `Hashtable` ni librerías integradas de búsqueda, para medir y comparar su velocidad real en nanosegundos (`System.nanoTime()`) frente a la **Búsqueda Secuencial** y la **Búsqueda Binaria** sobre un catálogo de **10,000 productos**.

---

## 📂 Estructura del Proyecto

```text
PROYECTO FINAL/
├── Producto.java    # Clase modelo con atributos codigo, nombre y precio
├── TablaHash.java   # Implementación de Tabla Hash (TAM = 15013) y Exploración Lineal (TODO 1, 2 y 3)
├── Main.java        # Menú interactivo, Búsqueda Secuencial, Binaria y Duelo de Velocidad (TODO 4, 5 y 6)
└── README.md        # Documentación técnica y guía de ejecución del proyecto
```

---

## ⚙️ Bloques Implementados (`// TODO`)

### 1. En `TablaHash.java`
* **`TODO 1` (`funcionHash`):** Cálculo de índice mediante aritmética modular segura `Math.abs(codigo) % TAM`.
* **`TODO 2` (`insertar`):** Manejo de colisiones por **Exploración Lineal** con avance circular `indice = (indice + 1) % TAM` y conteo exacto de colisiones (`totalColisiones`).
* **`TODO 3` (`buscar`):** Localización directa recalculando el índice hash y avanzando circularmente hasta encontrar el código o topar con `null` (con control `intentos < TAM` para evitar ciclos infinitos).

### 2. En `Main.java`
* **`TODO 4` (`busquedaSecuencial`):** Recorrido lineal $O(n)$ sobre `Producto[]`.
* **`TODO 5` (`busquedaBinaria`):** Búsqueda dicotómica $O(\log n)$ aprovechando que los códigos generados son estrictamente crecientes.
* **`TODO 6` (Duelo de Velocidad - Opción 3):** Medición comparativa en nanosegundos mediante `System.nanoTime()` para los tres métodos de búsqueda.

---

## ▶️ Compilación y Ejecución en Consola

### 1. Compilar y ejecutar desde terminal
```bash
javac Producto.java TablaHash.java Main.java
java Main
```

### 2. Flujo de Interacción en Consola
Al iniciar el programa, se despliega el menú interactivo:
```text
=== MINI-BUSCADOR DE PRODUCTOS ===
1. Cargar 10,000 productos de prueba
2. Ver los primeros 15 productos (para ver codigos de ejemplo)
3. Buscar producto (Duelo de Velocidad)
4. Ver estadisticas de la Tabla Hash
5. Salir
Elige una opcion:
```

* **Paso 1 (Opción `1`):** Genera e inserta 10,000 productos con códigos crecientes (`codigoGenerado += (i % 5) + 1`, alcanzando hasta el código `30000`) tanto en `arregloProductos` como en `tablaHash`.
* **Paso 2 (Opción `2`):** Muestra los primeros 15 registros (`Codigo=1` hasta `Codigo=45`) para verificar la estructura de los datos cargados.
* **Paso 3 (Opción `3` — Duelo de Velocidad):** Solicita un código (por ejemplo, `30000` para evaluar el peor caso de la búsqueda secuencial) y mide en nanosegundos el tiempo de respuesta de los tres algoritmos:

```text
Ingresa el codigo a buscar (ej. 30000 o 99999): 30000

--- RESULTADOS DEL DUELO ---
Encontrado: Producto [Codigo=30000, Nombre=Producto #10000, Precio=$2514.75]
Indice inicial en Tabla Hash: [14987]
Tiempo Secuencial : 312400 ns
Tiempo Binaria    : 9800 ns
Tiempo Tabla Hash : 2400 ns
```

* **Paso 4 (Opción `4` — Estadísticas de Dispersión):** Reporta la capacidad de la tabla, el total de elementos almacenados y las colisiones acumuladas:

```text
--- ESTADISTICAS TABLA HASH ---
Tamano del arreglo (TAM) : 15013
Productos guardados      : 10000
Colisiones ocurridas     : 3842
```

---

## 📊 Análisis de Defensa en Clase (`TAM = 15013` vs `TAM = 10007`)

| Métrica | `TAM = 15013` (Óptimo) | `TAM = 10007` (Estrés) |
| :--- | :--- | :--- |
| **Productos almacenados ($N$)** | `10,000` | `10,000` |
| **Factor de carga ($\alpha = N / \text{TAM}$)** | `0.666` (66.6% ocupación) | `0.9993` (99.93% ocupación) |
| **Espacios libres** | `5,013` celdas disponibles | Solo `7` celdas disponibles |
| **Comportamiento** | Dispersión uniforme, acceso promedio $O(1)$ | *Agrupamiento primario* severo, las colisiones se disparan y el tiempo degrada hacia $O(n)$ |

---
*Proyecto elaborado como Cierre Oficial de la materia **AED-1026 Estructura de Datos** bajo la Dirección Académica del **Ing. Víctor Hugo Vásquez Herrera** — ITSX, Noviembre 2026.*

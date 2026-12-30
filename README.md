# Open AI Cubes

> **Arquitectura modular y concurrente de Inteligencia Artificial** con servidor TCP multicliente en Java, modelos entrenados desde cero (**MLP / MNIST** y **Word2Vec**) y clientes gráficos interoperables en **Java**, **Python** y **C++17 (Qt6)**.  
> **Primer Puesto** — *Feria de Experimentos y Concurso de Proyectos 2026-I* (Categoría Noveno al Décimo ciclo), Escuela Profesional de Ciencia de la Computación, **Universidad Nacional de Ingeniería (UNI)** (julio 2026).

![Java](https://img.shields.io/badge/Java-Server%20%26%20ML-ED8B00?logo=openjdk&logoColor=white)
![Python](https://img.shields.io/badge/Python-Tkinter%20Client-3776AB?logo=python&logoColor=white)
![C++17](https://img.shields.io/badge/C%2B%2B-17%20%7C%20Qt6-00599C?logo=cplusplus&logoColor=white)
![TCP](https://img.shields.io/badge/Protocolo-Sockets%20TCP-1F3A5F)
![Award](https://img.shields.io/badge/UNI%202026--I-Primer%20Puesto-gold)

---

## Descripción

**Open AI Cubes** desacopla el entrenamiento, el almacenamiento binario de pesos, la inferencia concurrente y las interfaces de usuario en módulos independientes. Un servidor TCP en Java recibe conexiones simultáneas (un hilo por cliente) y ejecuta inferencia remota para dos modelos implementados desde cero:

1. **MLP (Perceptrón Multicapa):** reconocimiento de dígitos manuscritos en formato `28×28` sobre el dataset **MNIST** (`modelo_mnist.bin`).
2. **Word2Vec:** modelo de embeddings de texto para **analogías semánticas** (`word2vec_model.bin`).

---

## Mi contribución

En el desarrollo en equipo fui **responsable principal de los clientes gráficos interoperables** sobre el protocolo TCP en los distintos lenguajes:

- **Cliente Java:** menús y formularios para consultas a MNIST y Word2Vec (`CLIENTE_MICRO_CHUNK-JAVA`).
- **Cliente Python:** interfaz en `tkinter` con conexión TCP en hilo secundario (`CLIENTE_MICRO_CHUNK-PYTHON`).
- **Cliente C++17 / Qt6:** aplicación de escritorio compilada con CMake y MinGW (`CLIENTE_MICRO_CHUNK-C++`).

---

## Arquitectura (REV4)

```mermaid
flowchart LR
    subgraph Clientes["Clientes gráficos TCP interoperables"]
        CJ["Cliente Java (Swing)"]
        CP["Cliente Python (Tkinter)"]
        CC["Cliente C++17 (Qt6 / CMake)"]
    end

    subgraph Servidor["Servidor concurrente Java (TCPServer50)"]
        S["Servidor50 (un hilo por cliente)"]
        M1[("modelo_mnist.bin (MLP)")]
        M2[("word2vec_model.bin (Word2Vec)")]
        S --> M1
        S --> M2
    end

    CJ <-->|Sockets TCP| S
    CP <-->|Sockets TCP| S
    CC <-->|Sockets TCP| S
```

---

## Estructura del repositorio

El proyecto evolucionó de manera iterativa desde `REV0` hasta `REV4`:

- **`REV0` – `REV3`:** primeras iteraciones, pruebas secuenciales vs. paralelas con hilos (`MLP_SECUENCIAL.java`, `MLP_HILOS.java`) y empaquetado inicial de modelos.
- **`REV4/` (versión modular principal):**
  - `ENTRENAMIENTO_IA/GENERAR_MODELO_MNIST/` — entrenamiento y exportación de `modelo_mnist.bin`.
  - `ENTRENAMIENTO_IA/GENERAR_MODELO_WORD2VEC/` — entrenamiento y exportación de `word2vec_model.bin`.
  - `SERVIDOR_MICRO_CHUNK-JAVA/` — servidor TCP concurrente (`Servidor50`, `TCPServer50`, `TCPServerThread50`) y carga de modelos `.bin`.
  - `CLIENTE_MICRO_CHUNK-JAVA/` — cliente gráfico en Java.
  - `CLIENTE_MICRO_CHUNK-PYTHON/` — cliente gráfico en Python (`tkinter`).
  - `CLIENTE_MICRO_CHUNK-C++/ClienteGUI50/` — cliente gráfico en C++17 con Qt6 (`Widgets`, `Network`) y CMake.
  - `IMAGENES_PRUEBA/` — muestras PNG para probar inferencia MNIST.
  - `README_EJECUCION.txt` — notas detalladas de compilación y ejecución.

---

## Stack tecnológico

- **Servidor e IA desde cero:** Java (`ServerSocket`, `Socket`, `Thread`, `synchronized`, serialización binaria `.bin`).
- **Clientes:**
  - Java (`CLIENTE_MICRO_CHUNK-JAVA`)
  - Python (`tkinter`, `socket`, `threading`)
  - C++17, Qt 6 (`Widgets`, `Network`), CMake, MinGW
- **Modelos implementados:** Perceptrón Multicapa (MLP) para MNIST `28×28` y Word2Vec para analogías.

---

## Ejecución rápida (REV4)

> Los archivos preentrenados `modelo_mnist.bin` y `word2vec_model.bin` ya se encuentran dentro de `REV4/SERVIDOR_MICRO_CHUNK-JAVA/`.

### 1. Servidor TCP (Java)

```bash
cd REV4/SERVIDOR_MICRO_CHUNK-JAVA
javac -encoding UTF-8 -d out redesOk/*.java
java -cp out redesOk.Servidor50 5000
```

*(Si no se indica puerto, usa `4444` por defecto.)*

### 2. Cliente Java

```bash
cd REV4/CLIENTE_MICRO_CHUNK-JAVA
javac -encoding UTF-8 -d out redesOk/*.java
java -cp out redesOk.Cliente50
```

Ingresa la IP (`127.0.0.1` en local o la IP del servidor en red LAN), el puerto y el nombre del cliente.

### 3. Cliente Python

```bash
cd REV4/CLIENTE_MICRO_CHUNK-PYTHON
python __main__.py
```

### 4. Cliente C++17 (Qt6 + CMake)

Requiere **Qt 6** y **CMake** (ejemplo para Windows con MinGW):

```powershell
cd REV4/CLIENTE_MICRO_CHUNK-C++/ClienteGUI50
mkdir build
cd build

& "C:\Qt\Tools\CMake_64\bin\cmake.exe" .. -G "MinGW Makefiles" `
    -DCMAKE_PREFIX_PATH="C:/Qt/6.11.0/mingw_64" `
    -DCMAKE_BUILD_TYPE=Release `
    -DCMAKE_MAKE_PROGRAM="C:/Qt/Tools/mingw1310_64/bin/mingw32-make.exe"

& "C:\Qt\Tools\CMake_64\bin\cmake.exe" --build . --parallel
& "C:\Qt\6.11.0\mingw_64\bin\windeployqt.exe" --release --no-translations .\Cliente50.exe
.\Cliente50.exe
```

### 5. Reentrenamiento de modelos (opcional)

Ver instrucciones en [`REV4/ENTRENAMIENTO_IA/README_GENERAL.txt`](REV4/ENTRENAMIENTO_IA/README_GENERAL.txt). Las clases principales son:
- `generar.mnist.MainEntrenarGuardar` → genera `modelo_mnist.bin`
- `generar.word2vec.MainEntrenarWord2Vec` → genera `word2vec_model.bin`

Después de entrenar, copia ambos archivos `.bin` dentro de `REV4/SERVIDOR_MICRO_CHUNK-JAVA/`.

---

## Reconocimiento

- **Primer Puesto** — *Feria de Experimentos y Concurso de Proyectos 2026-I*, categoría Noveno al Décimo ciclo.  
  Facultad de Ciencias — Escuela Profesional de Ciencia de la Computación, **Universidad Nacional de Ingeniería (UNI)** (17 de julio de 2026).

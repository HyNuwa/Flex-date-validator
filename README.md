# Validador de Fechas con Flex

Analizador léxico y semántico para la validación de fechas en formato **DD/MM/YYYY** implementado con Flex y C.

## 📋 Descripción

Este proyecto implementa un validador robusto de fechas que combina análisis léxico (mediante Flex) y validación semántica (mediante funciones en C) para verificar la validez de fechas según las reglas del calendario gregoriano.

### Características principales

- ✅ Validación de formato estricto `DD/MM/YYYY`
- ✅ Verificación de años bisiestos
- ✅ Validación de días según el mes correspondiente
- ✅ Mensajes de error descriptivos y específicos
- ✅ Dos modos de operación: archivo y consola interactiva

## 🛠️ Requisitos

- **Flex** (Fast Lexical Analyzer)
- **GCC** (GNU Compiler Collection)
- Sistema operativo Linux/Unix o Windows con entorno compatible

## 📦 Compilación

El proceso de compilación consta de dos pasos:

### 1. Generar el código C desde Flex

```bash
flex analex.l
```

Este comando genera el archivo `lex.yy.c` con el analizador léxico.

### 2. Compilar el programa

```bash
gcc lex.yy.c -o validador_fecha
```

Esto crea el ejecutable `validador_fecha`.

## 🚀 Uso

### Modo 1: Validación por archivo

Procesa múltiples fechas desde un archivo de texto:

```bash
./validador_fecha fechas.txt
```

**Formato del archivo de entrada:**
```
29/02/2024
31/04/2024
15/13/2024
01/01/2023
```

### Modo 2: Modo interactivo

Valida fechas ingresadas por consola en tiempo real:

```bash
./validador_fecha
```

Luego ingresa fechas línea por línea. Presiona `Ctrl+C` para terminar.

## 📝 Ejemplos

### Entradas válidas

| Entrada | Resultado |
|---------|-----------|
| `29/02/2024` | ✅ VÁLIDA (año bisiesto - febrero tiene 29 días) |
| `01/01/2023` | ✅ VÁLIDA |
| `31/12/2024` | ✅ VÁLIDA |
| `15/02/2023` | ✅ VÁLIDA |

### Entradas inválidas

| Entrada | Error | Motivo |
|---------|-------|--------|
| `31/04/2024` | ❌ INVÁLIDA | abril solo tiene 30 días |
| `15/13/2024` | ❌ INVÁLIDA | mes inválido (debe estar entre 01 y 12) |
| `29/02/2023` | ❌ INVÁLIDA | el año 2023 no es bisiesto (febrero solo tiene 28 días) |
| `00/05/2024` | ❌ INVÁLIDA | día inválido (debe ser mayor a 0) |
| `30/02/2024` | ❌ INVÁLIDA | febrero solo tiene 29 días en el año 2024 |
| `1/5/2024` | ❌ INVÁLIDA | formato incorrecto (use DD/MM/YYYY) |

## 🔍 Validaciones implementadas

### Análisis Léxico (Flex)
- Reconocimiento del patrón `DD/MM/YYYY`
- Detección de formatos incorrectos
- Filtrado de caracteres no reconocidos

### Validación Semántica (C)
- Verificación de rangos de mes (01-12)
- Validación de días según el mes
- Cálculo de años bisiestos
- Verificación de días específicos para febrero en años bisiestos

### Regla de año bisiesto

Un año es bisiesto si:
- Es divisible por 400, **o**
- Es divisible por 4 **y no** es divisible por 100

## 📁 Estructura del proyecto

```
.
├── analex.l              # Archivo Flex con reglas léxicas
├── validador_fecha       # Ejecutable (generado)
├── lex.yy.c             # Código C generado por Flex
└── fechas.txt           # Archivo de ejemplo con fechas de prueba
```

## 🎓 Proyecto académico

Este proyecto fue desarrollado como trabajo final para la materia **Teoría de Autómatas, Lenguajes y Computación** - Grupo 9.

**Fecha de entrega:** 26/11/2025

## 📄 Licencia

Este proyecto es de código abierto y está disponible bajo la licencia MIT.

## 🤝 Contribuciones

Las contribuciones son bienvenidas. Para cambios importantes, por favor abre un issue primero para discutir lo que te gustaría cambiar.

---

⭐ Si este proyecto te fue útil, considera darle una estrella en GitHub
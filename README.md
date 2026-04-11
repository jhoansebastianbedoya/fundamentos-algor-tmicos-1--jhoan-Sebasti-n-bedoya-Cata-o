# Fundamentos Algorítmicos - Ejercicios y Retos

Repositorio educativo que contiene ejercicios y retos de **Fundamentos Algorítmicos** enfocados en lógica digital, operadores booleanos y resolución de problemas algorítmicos.

## 📚 Contenido del Repositorio

### Actividades

#### 🏦 Actividad 1: El Banco
- **Archivo**: `Actividad 1, BANCO.docx`
- **Descripción**: Ejercicio práctico sobre sistemas de control digital y lógica booleana
- **Archivos asociados**:
  - `Diagrama banco` - Diagrama visual del sistema
  - `README-tarea1.md` - Documentación detallada

### Retos Principales

#### 🔐 Reto A: El Algoritmo de la Bóveda
**Objetivo**: Abrir la puerta sin que la alarma quede sonando.

**Solución**:
1. Encender el interruptor **A** → activa la energía principal (alarma no suena porque B está apagado)
2. Encender el interruptor **B** → A y B están encendidos (alarma se activa)
3. Encender el interruptor **C** → apaga la alarma (porque A está encendido)

**Resultado Final**: A y B encendidos, alarma apagada, puerta abierta ✓

#### 🧮 Reto B: Desactivando el Sistema (Evaluación)

**Expresión a resolver**:
```
NOT( (15 MOD 4) + 2 == 5 ) OR ( 10 * 2 > 15 AND NOT(8 / 4 <= 1) )
```

**Resolución paso a paso**:

1. **Operaciones aritméticas internas**:
   - 15 MOD 4 = 3
   - 3 + 2 = 5
   - Evaluamos: 5 == 5 → Verdadero

2. **Aplicar NOT al primer bloque**:
   - NOT(Verdadero) = Falso

3. **Segundo bloque**:
   - 10 × 2 = 20
   - 20 > 15 → Verdadero
   - 8 ÷ 4 = 2
   - 2 ≤ 1 → Falso
   - NOT(Falso) = Verdadero
   - Verdadero AND Verdadero = Verdadero

4. **Resultado final**:
   - Falso OR Verdadero = **Verdadero** ✓

## 🎯 Objetivos de Aprendizaje

- Comprender la lógica digital y circuitos booleanos
- Aplicar operadores lógicos (AND, OR, NOT)
- Resolver expresiones booleanas complejas
- Diseñar algoritmos para solucionar problemas de control

## 📁 Estructura del Repositorio

```
├── README.md                      # Este archivo
├── README-tarea1.md              # Documentación de la tarea 1
├── Actividad 1, BANCO.docx       # Documento de la actividad
├── Diagrama banco                # Diagrama del sistema
└── index.html                    # Página web del proyecto
```

## 👨‍💻 Autor

**Jhoan Sebastián Bedoya Cataño**

## 🔗 Enlaces Útiles

- [Fundamentos de Lógica Digital](https://en.wikipedia.org/wiki/Digital_logic)
- [Álgebra de Boole](https://es.wikipedia.org/wiki/%C3%81lgebra_de_Boole)
- [Operadores Lógicos](https://www.freecodemap.org/operadores-logicos/)

## 📄 Licencia

Este proyecto es de código abierto y está disponible bajo licencia educativa.

---

*Último actualizado: 2026-04-11*
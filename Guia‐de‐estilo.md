# Guía de Estilo de Programación 

Esta guía define las normas que todo integrante del equipo debe seguir al desarrollar en el proyecto **Django – Venta de Carros Usados**.  
El objetivo es mantener un código **legible, consistente y mantenible**.

---

## 1. Estándar base
Se adopta como base la guía oficial **PEP8**, pero con modificaciones internas adaptadas al equipo:  
- Las variables y funciones usarán **CamelCase**.  
- Las clases seguirán usando `CamelCase` .  

---

## 2. Convenciones generales
- **Indentación**: 4 espacios  
- **Longitud máxima de línea**: 79 caracteres.  
- **Codificación**: UTF-8 por defecto.  
- **Comentarios**: claros, en español, explicando la lógica de bloques importantes.  

---

## 3. Nombres de variables y funciones
- Variables: `CamelCase` → `PrecioCarro`, `NumeroCarros`.  
- Funciones: `CamelCase` → `GetPrecioTotal()`.  
- Constantes: `MAYUSCULAS_CON_GUION_BAJO` → `MAX_RESULTADOS = 50`.  

Ejemplo:
```python
PrecioCarro = 20000
NumeroCarros = 5

def CalcularPromedio(PrecioCarro, NumeroCarros):
    return PrecioCarro / NumeroCarros

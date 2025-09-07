## 1. Organización de imports
El orden debe ser:
1. Librerías estándar de Python.  
2. Librerías de terceros.  
3. Módulos locales del proyecto.  

Ejemplo:
```python
import os
import datetime

from django.db import models
from django.contrib.auth.models import User

from main.models import Carro
```
## 2. Reglas para Modelos (models.py)

- Todo modelo debe heredar de `models.Model`.  
- Los atributos deben usar **CamelCase**.    
- Usar tipos de datos adecuados: `CharField`, `IntegerField`, `DecimalField`, `DateField`, etc.  

## Ejemplo:
```python
class Carro(models.Model):
    Marca = models.CharField(max_length=100)
    Modelo = models.CharField(max_length=100)
    PrecioCarro = models.DecimalField(max_digits=10, decimal_places=2)

    def __str__(self):
        return f"{self.Marca} {self.Modelo} - {self.PrecioCarro}"

```

## 3. Reglas para Controladores, Vistas, Templates y Rutas

---

## 3.1 Controladores (views.py)
- Todas las vistas deben manejar errores con `try/except`.  
- Usar **Class-Based Views (CBV)** cuando la lógica sea compleja.  
- Métodos y funciones deben estar en **CamelCase** (ejemplo: `GetCarrosDisponibles()`).  
- No se permite lógica de negocio compleja en la vista (debe delegarse a modelos o servicios).  

## Ejemplo:
```python
from django.views.generic import ListView
from .models import Carro

class ListaCarrosView(ListView):
    model = Carro
    template_name = "CarrosList.html"

```
## 3.2 Vistas (templates)

-Todos los templates deben ser HTML y ubicarse en templates/.
-Deben extender siempre de base.html.
-Usar nombres descriptivos en CamelCase: CarrosList.html, PublicacionDetail.html.

## Ejemplo:
```html
{% extends "base.html" %}

{% block content %}
  <h1>Lista de Carros</h1>
  <ul>
    {% for Carro in object_list %}
      <li>{{ Carro.Marca }} - {{ Carro.PrecioCarro }}</li>
    {% endfor %}
  </ul>
{% endblock %}

```
## 3.3 Rutas (urls.py)

-Toda ruta debe estar asociada a una vista válida.
{Cada ruta debe tener obligatoriamente el parámetro name="".
-Los nombres de rutas deben estar en CamelCase: ListaCarros, DetallePublicacion.

## Ejemplo:
```python
from django.urls import path
from .views import ListaCarrosView

urlpatterns = [
    path("carros/", ListaCarrosView.as_view(), name="ListaCarros"),
]
```
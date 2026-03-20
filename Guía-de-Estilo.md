# Guía de Estilo

## Objetivo

Para mantener un formato uniforme y consistente en todo el proyecto, StreetCrown utilizará **Laravel Pint** como herramienta oficial de formateo de código.

Laravel Pint es el formateador de código de Laravel basado en PHP-CS-Fixer, y permite estandarizar automáticamente aspectos de estilo como:

- Indentación
- Espacios en blanco
- Organización del código
- Saltos de línea
- Formato general de archivos PHP

El objetivo de usar Laravel Pint es reducir diferencias innecesarias entre archivos escritos por distintos integrantes del equipo y asegurar una base de código más limpia, legible y homogénea.


## Uso obligatorio en el proyecto

Todos los integrantes del equipo deben ejecutar Laravel Pint antes de realizar un commit o push al repositorio.

Ningún cambio debe subirse al repositorio sin haber sido previamente formateado con Pint.


## Ejecución

Para ejecutar Laravel Pint en todo el proyecto:

`./vendor/bin/pint`

En Windows, si el comando anterior no funciona, se puede usar:

`vendor\bin\pint`


## Momento en que debe ejecutarse

Laravel Pint debe ejecutarse en los siguientes casos:
- Antes de hacer un commit
- Antes de abrir un pull request
- Después de refactorizar código
- Después de resolver conflictos de merge
- Antes de entregar una funcionalidad terminada

## Nota importante

Laravel Pint no reemplaza las reglas de arquitectura ni las reglas de programación del proyecto.
Pint se encarga del formato del código, mientras que las decisiones sobre estructura MVC, nombres, uso de rutas, organización de controladores, modelos, vistas y dependencias están definidas en la página [Reglas de Programación](Reglas-de-Programación)
# Árbol Genealógico

## Índice de Documentación

1. [Introducción](#introducción)
2. [Diagrama de Arquitectura](Diagrama-de-Arquitectura)
3. [Diagrama de Clases](Diagrama-de-Clases)
4. [Aprendizajes a la Vida Académica con este Proyecto](Aprendizajes)
5. [Manual de Usuario](Manual-de-Usuario)

## Introducción

Este proyecto fue realizado durante noviembre del 2025 para el curso de Algoritmos y Estructuras de Datos I, impartido por la Escuela de Ingeniería en Computadores, perteneciente al Tecnológico de Costa Rica. Su desarrollo consistió en crear una aplicación capaz de representar un árbol genealógico de forma interactiva dentro de Godot 4.5.1 empleando el lenguaje de programación C#, esto con el fin de implementar grafos mediante un sistema que integrara tanto la organización lógica de los datos como su visualización sobre un mapa. Para lograrlo fue necesario implementar desde cero las estructuras que modelan el linaje familiar y un grafo que registra las ubicaciones reales de cada integrante mediante coordenadas, lo que permitió profundizar en la relación entre los fundamentos de estructuras de datos y su aplicación práctica (Escuela de Ingeniería en Computadores, 2025).

A lo largo del proceso, el trabajo se orientó a tres objetivos centrales: mantener un linaje familiar como árbol y grafo coherentes, gestionar la información esencial de cada persona y mostrar las conexiones entre familiares junto con las distancias, la proximidad y las direcciones geográficas que los relacionan. Esto implicó tomar decisiones de diseño, tratar datos personales de forma organizada y asegurar que la interfaz presentara la red familiar de manera clara y comprensible. De esta forma, el proyecto integró el modelado del árbol, la construcción del grafo y la visualización interactiva del mapa dentro de un mismo sistema funcional (Escuela de Ingeniería en Computadores, 2025).

## Descripción General del Sistema

El sistema permite crear y gestionar un árbol genealógico completo donde cada miembro contiene información personal, fotografía, ubicación geográfica y relaciones familiares. La aplicación cuenta con dos vistas principales: una interfaz para ingresar y visualizar el árbol genealógico jerárquicamente, y un mapa mundial interactivo que muestra dónde vive cada familiar con análisis de distancias.

## Características Principales

- Agregar miembros de la familia con información completa: nombre, cédula, fecha de nacimiento, fotografía y coordenadas de residencia
- Gestionar relaciones familiares entre padres, madres, hijos y cónyuges con validación automática de coherencia
- Calcular generaciones automáticamente basándose en el linaje familiar
- Visualizar el árbol genealógico de forma jerárquica por generaciones
- Mostrar un mapa mundial interactivo con la ubicación de cada familiar
- Hacer click en cada persona del mapa para ver distancias con todos los demás
- Proporcionar estadísticas: par de familiares más cercanos, más lejanos y distancia promedio
- Validar que las coordenadas ingresadas correspondan a tierra y no a océanos
- Pruebas unitarias que garantizan la calidad del código

## Tecnologías Utilizadas

- **Lenguaje:** C# con .NET 8.0
- **Motor gráfico:** Godot 4.5.1
- **Framework de pruebas:** xUnit
- **Control de versiones:** Git y GitHub
- **Estructuras de datos:** Implementadas desde cero sin librerías externas

## Estructura del Proyecto

El proyecto se organiza en tres componentes principales:

### Arbol_Core.Models

Contiene la clase `Persona` que representa a cada miembro familiar.

### Arbol_Core.DataStructures

Contiene las clases:

- **Arbol:** Implementa el árbol n-ario para gestionar el linaje
- **Grafo:** Implementa el grafo completo para conexiones geográficas
- **NodoGrafo y AristaGrafo:** Estructuras auxiliares del grafo

### ArbolGenealogico.scripts.UI

Contiene las clases:

- **MainMenu:** Navegación principal
- **AgregarPersona:** Formulario de ingreso
- **MapaUI:** Visualización del mapa interactivo
- **VisualizadorArbol:** Debugging y visualización en consola

## Navegación de la Documentación

Para explorar la documentación completa del proyecto, utilice el menú lateral de la wiki o los enlaces del índice al inicio de esta página. Cada sección proporciona información detallada sobre diferentes aspectos del sistema, desde su arquitectura técnica hasta instrucciones prácticas de uso.

## Autores

Este proyecto fue desarrollado por Miguel Valdelomar Martinez, Alanna Mendoza Fonseca y Dilana Gamboa Gonzalez como parte del curso CE1103 Algoritmos y Estructuras de Datos I del Tecnológico de Costa Rica durante el segundo semestre de 2025.

## Referencias

Escuela de Ingeniería en Computadores. (2025). *Proyecto 2: Árbol genealógico*. CE1103 Algoritmos y estructuras de datos 1, Tecnológico de Costa Rica.
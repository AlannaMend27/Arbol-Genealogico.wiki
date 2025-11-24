# Árbol Genealógico

## Autores

Este proyecto fue desarrollado por:

- Máyerlin Dilana Gamboa Gonzalez
- Alanna Mendoza Fonseca
- Miguel Valdelomar Martínez

## Índice 

1. [Introducción](#introducción)
2. [Diagrama de Arquitectura](#diagrama-de-arquitectura)
3. [Diagrama de Clases](#diagrama-de-clases)
4. [Aprendizajes a la Vida Académica con este Proyecto](#aprendizajes-a-la-vida-académica-con-este-proyecto)
5. [Manual de Usuario](#manual-de-usuario)
   - [Requisitos del Sistema](#requisitos-del-sistema)
   - [Instalación](#instalación)
   - [Interfaz Principal](#interfaz-principal)
   - [Gestión de Familiares](#gestión-de-familiares)
   - [Visualización del Árbol Genealógico](#visualización-del-árbol-genealógico)
   - [Mapa Interactivo](#mapa-interactivo)
   - [Estadísticas y análisis](#estadísticas-y-análisis)
6. [Pruebas Unitarias](#pruebas-unitarias)
7. [Referencias](#referencias)

## Introducción

Este proyecto fue realizado durante el II semestre del 2025 para el curso de Algoritmos y Estructuras de Datos I, impartido por la Escuela de Ingeniería en Computadores, perteneciente al Tecnológico de Costa Rica. Su desarrollo consistió en crear una aplicación capaz de representar un árbol genealógico de forma interactiva dentro de Godot 4.5.1 empleando el lenguaje de programación C#, esto con el fin de implementar grafos mediante un sistema que integrara tanto la organización lógica de los datos como su visualización sobre un mapa. Para lograrlo fue necesario implementar desde cero las estructuras que modelan el linaje familiar y un grafo que registra las ubicaciones reales de cada integrante mediante coordenadas, lo que permitió profundizar en la relación entre los fundamentos de estructuras de datos y su aplicación práctica (Escuela de Ingeniería en Computadores, 2025).

A lo largo del proceso, el trabajo se orientó a tres objetivos centrales: mantener un linaje familiar como árbol y grafo coherentes, gestionar la información esencial de cada persona y mostrar las conexiones entre familiares junto con las distancias, la proximidad y las direcciones geográficas que los relacionan. Esto implicó tomar decisiones de diseño, tratar datos personales de forma organizada y asegurar que la interfaz presentara la red familiar de manera clara y comprensible. De esta forma, el proyecto integró el modelado del árbol, la construcción del grafo y la visualización interactiva del mapa dentro de un mismo sistema funcional (Escuela de Ingeniería en Computadores, 2025).

## Diagrama de arquitectura
El sistema se divide en tres capas: la capa de presentación (UI) maneja toda la interacción con el usuario, la capa de lógica de negocio (Core) contiene los modelos y estructuras de datos, y los recursos de Godot almacenan las escenas e imágenes. Esta separación hace que la interfaz gráfica dependa de la lógica pero no al revés, lo que facilita hacer pruebas independientes de cada capa y permite cambiar la UI sin afectar el funcionamiento interno del árbol genealógico y el grafo geográfico.

La capa Core contiene los modelos de datos (Persona) y las estructuras que administran el árbol genealógico y el grafo geográfico. Entre Core y UI existe una capa de lógica que coordina las solicitudes y actualizaciones. La capa UI en Godot incluye cuatro componentes principales: MainMenu coordina la navegación entre escenas, AgregarPersona gestiona el formulario de ingreso validando datos y actualizando simultáneamente el árbol y el grafo, VisualizadorArbol muestra el estado del árbol para debugging, y MapaUI visualiza la distribución geográfica de los familiares consultando las distancias del grafo.

La división del sistema de este modo se hizo para mejorar la claridad, escalabilidad y facilidad de pruebas. Usar Godot junto con un proyecto de pruebas unitarias generaba conflictos de duplicación de archivos entre ambos compiladores, por lo que fue necesario organizar el código del Core en un espacio independiente. Asimismo, la UI solo se encarga de mostrar información y capturar entradas del usuario, mientras que toda la lógica de cálculos y validaciones queda en el Core, lo que permite ejecutar las pruebas sin necesitar el motor gráfico.
A continuación se encuentra el diagrama de arquitectura, el cual muestra cómo se comunican los módulos principales y cómo se distribuyen las responsabilidades dentro del sistema. 

<img src="https://github.com/user-attachments/assets/53fdbf06-64dd-4a5d-b368-2c5ccbeb7205" 
     style="width: 80%; max-width: 900px; height: auto;" 
     alt="Diagrama de arquitectura" />

## Diagrama de Clases

El diagrama organiza la estructura interna del sistema en tres paquetes principales: Models, DataStructures y UI, de manera que esta separación mantiene un código modular, fácil de mantener y sin dependencias innecesarias entre capas, siguiendo el principio de separación de responsabilidades.

El paquete Models contiene las entidades base del dominio como Persona, que representa datos puros con información personal, relaciones familiares y coordenadas geográficas, mientras que el paquete DataStructures concentra las estructuras lógicas que gestionan relaciones y cálculos complejos. En DataStructures Arbol implementa un árbol n-ario para el linaje familiar, mientras que Grafo representa un grafo completo para distancias geográficas usando el patrón Singleton, junto con sus clases auxiliares NodoGrafo y AristaGrafo. De esta manera, el paquete UI agrupa todas las interfaces gráficas desarrolladas en Godot, manteniéndolas separadas de la lógica central para que solo se encarguen de mostrar información y recibir datos del usuario.

Entre las clases existen tres tipos de relaciones: Arbol tiene composición con Persona dado que el árbol posee las personas, NodoGrafo tiene agregación con Persona dado que solo la referencia sin poseerla, y las clases UI dependen de las estructuras Core para realizar operaciones de lectura y escritura. Esta organización permite probar los modelos y estructuras sin inicializar el motor de Godot, ya que la UI depende del Core pero el Core no depende de la UI.

A continuación se muestra el diagrama de clases, el cual expone de manera organizada la relación entre las clases que conforman la aplicación, junto con los métodos y atributos que definen su comportamiento.

<img src="https://github.com/user-attachments/assets/6d5c0a31-22d5-4025-b0b1-08c8d0225012" 
     style="max-width: 100%; height: auto; max-height: 600px;" 
     alt="DiagramaDeClases" />

## Aprendizajes a la Vida Académica con este Proyecto
Este proyecto demostró la importancia de plantear un enfoque sistemático al modelar problemas reales, pues la necesidad de representar simultáneamente un árbol genealógico y un grafo de relaciones geográficas exigió elegir estructuras de datos específicas para cada componente. Asimismo, el proceso de revisar y ajustar el sistema constantemente, considerando cómo podría adaptarse para manejar estructuras familiares más complejas, permitió desarrollar una mentalidad enfocada en la mejora continua del código.

Durante la implementación, se evidenció que no basta con escribir código que compile, pues el comportamiento real del programa es el verdadero indicador de si la solución planteada es la adecuada, de modo que la validación de datos y la depuración de cálculos, así como la resolución de incoherencias entre la lógica y la visualización, contribuyeron a desarrollar un enfoque más riguroso del desarrollo de software.

El trabajo con Godot también reforzó la relevancia de comunicar información de manera clara e intuitiva, esto debido a que una interfaz bien diseñada facilita la interpretación de relaciones familiares, distancias geográficas y conexiones en el mapa sin depender de explicaciones externas. Asimismo, el proyecto introdujo el uso formal de documentación externa mediante el wiki de GitHub, lo que permitió mejorar la organización del trabajo y el desarrollo del hábito de documentar procesos de manera profesional.

Además, la colaboración en equipo resultó clave para el proyecto, pues no solo optimizó la organización, sino que también permitió mantener una base de código coherente y comprensible para todos los integrantes que intervinieron en su desarrollo. Finalmente, cabe destacar que el mayor logro consiste en la confianza ganada para enfrentar proyectos futuros, ya que la experiencia adquirida facilitará la descomposición de problemas complejos en partes manejables, la resolución de cada una de dichas partes y su integración en una aplicación funcional, coherente y con un proceso profesionalmente documentado.

## Manual de Usuario

Esta aplicación permite crear y gestionar árboles genealógicos de manera visual e interactiva, de modo que resulta ser una herramienta útil para el análisis y visualización de linajes familiares.

### Requisitos del Sistema

Para ejecutar este proyecto es necesario tener instalado Godot Engine 4.5.1 con soporte para .NET, junto con .NET SDK 8.0 o superior. Asimismo, se requiere Git para clonar el repositorio desde GitHub. 

### Instalación

Se ha de clonar el repositorio mediante el comando git clone git clone https://github.com/AlannaMend27/Arbol-Genealogico.git. Posteriormente, se debe abrir Godot Engine y hacer clic en "Importar", navegando hasta la carpeta arbol/Arbol-Genealogico/ para seleccionar el archivo project.godot y finalizar con "Importar y Editar". Godot compilará automáticamente el proyecto C# durante la primera apertura, generando el ensamblado necesario para su ejecución.

### Interfaz Principal

La interfaz principal de la aplicación muestra dos botones, uno que muestra "Ingresar miembros" para la gestión de familiares y otro que indica "Ver mapa" para la visualización geográfica, de modo que la navegación se realiza exclusivamente mediante clics del mouse. Una vez se haya navegado a la siguiente ventana, es posible regresar al menú principal haciendo click sobre el botón “Volver”.

<img src="https://github.com/user-attachments/assets/40a77c7a-5393-4250-8ae6-c1f26fd97233" 
     style="width: 80%; max-width: 900px; height: auto;" 
     alt="Interfaz Principal" />

### Gestión de Familiares

Para el registro de familiares, se debe iniciar con los ancestros más antiguos y avanzar progresivamente hacia las generaciones recientes, comenzando por los miembros fundadores del árbol genealógico, y progresando gradualmente hasta las generaciones más recientes. El sistema presenta un formulario que requiere seleccionar inicialmente el tipo de persona a agregar, ya sea familiar o cónyuge, de modo que para familiares deben especificarse ambos padres, mientras para cónyuges debe identificarse su pareja correspondiente.

El formulario solicita información obligatoria como nombre, apellido, género, cédula única, fecha de nacimiento, edad y coordenadas geográficas (latitud y longitud), complementándose con el campo opcional de fotografía en formato PNG o JPG. Asimismo, debe indicarse el estado vital mediante una casilla verificadora, la cual al marcar "fallecido" habilita los campos para fecha de defunción y edad al momento de la muerte. Cabe destacar que el sistema incluye validaciones automáticas que verifican formatos de fecha correctos y rangos válidos de coordenadas geográficas, entre otros. 

<img src="https://github.com/user-attachments/assets/2c19b31c-2dbb-4bbf-8897-d0eab22e6df1" 
     style="width: 80%; max-width: 900px; height: auto;" 
     alt="Formulario de registro" />

### Visualización del Árbol Genealógico

Se organiza automáticamente a los familiares en una estructura jerárquica que refleja las relaciones generacionales, de manera que cada miembro se representa mediante un nodo individual interconectado con líneas que definen claramente los parentescos. La interfaz permite navegar por el árbol mediante el arrastre de las barras de desplazamiento ubicadas en la parte inferior y lateral derecha del recuadro blanco. Además, al hacer clic en el ícono "i" dentro del cuadro azul situado en la esquina superior derecha de cada nodo, se despliega una ventana con la información básica del familiar correspondiente.

<img src="https://github.com/user-attachments/assets/04cbd916-7542-4c59-bc9e-57cd1e035c92" 
     style="width: 80%; max-width: 900px; height: auto;" 
     alt="Arbol Ejemplo" />

### Mapa Interactivo

Este transforma las coordenadas geográficas en una representación visual donde cada familiar se posiciona mediante un marcador con su fotografía. Las líneas amarillas interconectan los marcadores, formando una red que permite visualizar las distancias entre los miembros de la familia. Al hacer click sobre cualquier marcador, la interfaz muestra automáticamente las distancias que separan a esa persona del resto de los familiares, además de presentar los datos del familiar seleccionado en un espacio informativo ubicado en la parte inferior derecha. Asimismo, la función de zoom con la rueda del mouse permite un análisis más preciso de la distribución geográfica familiar.

<img src="https://github.com/user-attachments/assets/e53c82da-c0b1-4dce-8687-669db5fe3101" 
     style="width: 80%; max-width: 900px; height: auto;" 
     alt="Mapa interactivo" />

### Estadísticas y análisis

En la misma ventana del mapa, específicamente en la parte derecha sobre el espacio destinado a la información del familiar, el sistema genera automáticamente análisis cuantitativos sobre la distribución geográfica de la familia. Las estadísticas presentadas incluyen la identificación del par de familiares más cercano y más lejano, calculados mediante algoritmos que procesan las coordenadas geográficas de cada miembro. Asimismo, se muestra la distancia promedio entre todos los familiares registrados en el árbol genealógico.

<img src="https://github.com/user-attachments/assets/eb26a322-566f-414b-b980-4d2edbdecff9" 
     style="width: 80%; max-width: 900px; height: auto;" 
     alt="Estadísticas y análisis" />

## Pruebas Unitarias

El proyecto incluye 22 pruebas unitarias implementadas con xUnit que verifican el correcto funcionamiento de las estructuras de datos y la lógica del sistema. Se pueden ejecutar las pruebas utilizando el PowerShell de Windows, para lo cual es necesario abrir el Explorador de Archivos y navegar hasta la carpeta arbol/Arbol.Tests, luego presionar Shift mientras se hace clic derecho en un espacio vacío de la carpeta y seleccionar "Abrir en Terminal" o "Abrir ventana de PowerShell aquí", lo que abrirá una ventana donde debe ejecutarse el comando `dotnet test`. No obstante, también se pueden ejecutar desde Visual Studio abriendo el Test Explorer. Si todo funciona correctamente, se mostrará que las 22 pruebas se ejecutaron sin errores, con un mensaje indicando "total: 22; con errores: 0; correcto: 22". 

<img src="https://github.com/user-attachments/assets/7d0a8f0f-5cb0-4947-ac4c-c87585aecf64" 
     style="width: 80%; max-width: 900px; height: auto;" 
     alt="Pruebas Unitarias" />

## Referencias

Escuela de Ingeniería en Computadores. (2025). *Proyecto 2: Árbol genealógico*. CE1103 Algoritmos y estructuras de datos 1, Tecnológico de Costa Rica.
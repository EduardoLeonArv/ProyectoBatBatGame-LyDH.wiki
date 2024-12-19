
![image](https://github.com/user-attachments/assets/00147c2a-649a-4304-a552-cc77819f217c)

# Indice

1. [Introducción]

2. [Estructura del Proyecto]

3. [Soporte de Herramientas]

4. [Compilación con Maven]

5. [Documentación con Doxygen]

6. [Análisis con SonarCloud]

7. [Implementación de Funcionalidades]

8. [Guía de Instalación y Ejecución]






##  __**Introducción**__

El proyecto BatBatGame se desarrolla como parte de la asignatura Laboratorio de Desarrollo y Herramientas (LyDH). Este análisis se basa en un videojuego ya existente, con un enfoque en:

Configurar el entorno de desarrollo con herramientas modernas.
Analizar y mejorar el código mediante la integración de herramientas como Maven, SonarCloud y Doxygen.
Implementar y documentar nuevas funcionalidades.
El repositorio oficial del proyecto se encuentra en GitHub:
👉 [ProyectoBatBatGame - LyDH](https://github.com/tonikolaba/BatBat-Game)




## Estructura del Proyecto

El repositorio sigue una estructura organizada que facilita el desarrollo y análisis:

ProyectoBatBatGame-LyDH/* 

├── src/                    # Código fuente del videojuego.

├── assets/                 # Recursos gráficos y de audio.

├── docs/                   # Documentación generada con Doxygen.

├── tests/                  # Casos de prueba.

├── pom.xml                 # Archivo de configuración Maven.

├── .gitignore              # Archivos y carpetas ignorados por Git.

├── README.md               # Descripción general del proyecto.

└── LICENSE                 # Licencia del proyecto.



## Soporte de Herramientas

### Compilación con Maven

El proyecto está configurado para utilizar Maven como herramienta de compilación y gestión de dependencias. Los principales plugins incluidos en el archivo pom.xml son:

Surefire Plugin: Para la ejecución de pruebas unitarias.

Jacoco Plugin: Para generar reportes de cobertura de código.

Checkstyle Plugin: Para garantizar estándares de codificación.

### Documentación con Doxygen

El proyecto incluye soporte para la generación automática de documentación utilizando Doxygen. El archivo de configuración Doxyfile se encuentra en el directorio principal.

### Análisis con SonarCloud

SonarCloud se utiliza para analizar el código del proyecto en términos de calidad, seguridad y cumplimiento de estándares. Los resultados del análisis se encuentran en el siguiente enlace:
👉 [SonarCloud del proyecto](https://sonarcloud.io/component_measures?id=EduardoLeonArv_ProyectoBatBatGame-LyDH&branch=main&metric=new_duplicated_lines_density&view=list)



## Implementación de Funcionalidades

El proyecto incluye la implementación de las dos primeras funcionalidades principales:

### Funcionalidad 1: Registro de Puntuaciones

Se implementó una funcionalidad que permite registrar las puntuaciones de los jugadores en un archivo de texto llamado scores.txt. Este archivo actúa como un historial persistente, donde se guarda el nombre del jugador junto con su puntaje acumulado.

### Funcionalidad 2: Modificación de la Clase GamePanel

Se añadió un método saveScore() que guarda el nombre del jugador y su puntaje en el archivo scores.txt al finalizar el juego.

El archivo se actualiza en modo de append, lo que garantiza que las puntuaciones de cada jugador se agreguen sin sobrescribir registros anteriores.



## Guía de Instalación y Ejecución

Clonar el repositorio:

git clone https://github.com/EduardoLeonArv/ProyectoBatBatGame-LyDH.git

cd ProyectoBatBatGame-LyDH

Instalar dependencias con Maven:

mvn install

Ejecutar el proyecto:

mvn exec:java

Apartir de .jar:

mvn package (para crear el ejecutable)

java -jar .\target\batbatgame.jar

Generar documentación:

doxygen Doxyfile


Esta wiki proporciona toda la información necesaria para el análisis, desarrollo y mantenimiento del proyecto BatBatGame - LyDH.


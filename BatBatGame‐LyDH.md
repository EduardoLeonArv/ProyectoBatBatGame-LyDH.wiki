``
![image](https://github.com/user-attachments/assets/2df9bb6f-5b91-41fd-b61e-eb6a2a414264)

**Índice**

**[Introducción]**

**[Objetivos]**

**[Requisitos del Proyecto]**

**[Integrantes del Equipo]**

**[Estructura del Repositorio]**

**[Guía de Instalación y Uso]**

**[Contribución]**

**[Licencia]**
``




__**Introducción**__

El proyecto BatBatGame se desarrolla como parte de la asignatura Laboratorio de Desarrollo y Herramientas (LyDH). Este análisis se basa en un videojuego ya existente, con un enfoque en:

Configurar el entorno de desarrollo con herramientas modernas.
Analizar y mejorar el código mediante la integración de herramientas como Maven, SonarCloud y Doxygen.
Implementar y documentar nuevas funcionalidades.
El repositorio oficial del proyecto se encuentra en GitHub:
👉 [ProyectoBatBatGame - LyDH](enlace aqui)

Estructura del Proyecto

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



Soporte de Herramientas

Compilación con Maven

El proyecto está configurado para utilizar Maven como herramienta de compilación y gestión de dependencias. Los principales plugins incluidos en el archivo pom.xml son:

Surefire Plugin: Para la ejecución de pruebas unitarias.

Jacoco Plugin: Para generar reportes de cobertura de código.

Checkstyle Plugin: Para garantizar estándares de codificación.

Documentación con Doxygen
El proyecto incluye soporte para la generación automática de documentación utilizando Doxygen. El archivo de configuración Doxyfile se encuentra en el directorio principal.

Análisis con SonarCloud
SonarCloud se utiliza para analizar el código del proyecto en términos de calidad, seguridad y cumplimiento de estándares. Los resultados del análisis se encuentran en el siguiente enlace:
👉 [SonarCloud del proyecto](enlace aqui)





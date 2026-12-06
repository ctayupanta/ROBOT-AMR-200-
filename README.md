<div align="center">

# TAYULABS AMR 200

**Autonomous Mobile Robot | Robótica móvil industrial**

![ROS 2](https://img.shields.io/badge/ROS-2-22314E?logo=ros&logoColor=white)
![Carga objetivo](https://img.shields.io/badge/Carga%20%C3%BAtil%20objetivo-200%20kg-19765A)
![Arquitectura](https://img.shields.io/badge/Arquitectura-ARM64-424C5A)
![Estado](https://img.shields.io/badge/Estado-En%20desarrollo-orange)

<img src="images/amr-200-pro-front.png" alt="Diseño del AMR 200 con torre y pantalla" width="720">

**Diseñado por TAYULABS · Ecuador**

[English](README.en.md) · [Arquitectura](docs/arquitectura.md) · [Galería](#galería) · [Sitio web](https://www.tayulabs.com/)

</div>

## Descripción

TAYULABS AMR 200 es una plataforma de robótica móvil autónoma orientada al transporte interno de materiales en entornos industriales. Su arquitectura está basada en ROS 2 e integra navegación mediante LiDAR, visión por computadora, control electrónico de tracción y comunicación inalámbrica.

El diseño incorpora un chasis de acero inoxidable AISI 304, una superficie de carga con patrón antideslizante y una tira LED RGB perimetral para señalización visual. La plataforma se ha concebido para una carga útil objetivo de **200 kg** y permite operar en dos configuraciones mecánicas: con torre e interfaz táctil o sin torre.

> **Estado del proyecto:** diseño y desarrollo. Las prestaciones de carga, navegación autónoma, autonomía y seguridad operativa requieren validación experimental. Las imágenes corresponden a representaciones CAD, no a fotografías de un equipo comercial certificado.

## Configuraciones

| AMR 200 Base | AMR 200 Pro |
| :---: | :---: |
| <img src="images/amr-200-base-front.png" alt="AMR 200 Base" width="420"> | <img src="images/amr-200-pro-front.png" alt="AMR 200 Pro" width="420"> |
| Plataforma de carga sin torre. | Plataforma con torre y pantalla táctil de 10 pulgadas. |
| Transporte de materiales e integración de módulos adicionales. | Configuración local, selección de misiones y visualización de estado previstas. |

Ambas configuraciones comparten el concepto de chasis, tracción, procesamiento y navegación.

## Características técnicas

| Parámetro | Especificación de diseño |
| --- | --- |
| Tipo de robot | AMR — Autonomous Mobile Robot |
| Carga útil objetivo | 200 kg |
| Estructura | Acero inoxidable AISI 304 |
| Superficie de carga | Patrón antideslizante |
| Procesamiento principal | CPU de cuatro núcleos, arquitectura ARM de 64 bits, 2,4 GHz |
| Software robótico | ROS 2 |
| Sistema de tracción | Diferencial, dos ruedas motrices y cuatro ruedas de apoyo |
| Motores | 2 motores de 24 V DC, 150 W nominales cada uno |
| Potencia nominal de motores | 300 W en conjunto |
| Electrónica de control | Controlador independiente y drivers de potencia |
| Navegación | LiDAR y procesamiento local |
| Visión por computadora | Cámara para percepción del entorno |
| Sensores de distancia | 3: uno por cada costado y uno posterior |
| Conectividad | Wi-Fi, Bluetooth y LoRa |
| Interfaz de usuario | Pantalla táctil de 10 pulgadas (versión Pro) |
| Señalización visual | Tira LED RGB perimetral |
| Alimentación | Batería recargable, sistema de tracción de 24 V |
| Diseño | Plataforma modular con y sin torre |

Los modelos comerciales de los componentes, esquemas electrónicos y detalles internos de fabricación no forman parte de esta documentación pública.

## ROS 2 y navegación autónoma

La arquitectura de software se plantea sobre ROS 2 para integrar percepción, localización, planificación y control de movimiento mediante módulos independientes.

Capacidades previstas en el desarrollo:

- Mapeo y localización mediante SLAM.
- Planificación de rutas y navegación hacia destinos mediante Nav2.
- Detección de obstáculos mediante LiDAR y sensores de proximidad.
- Procesamiento de imágenes mediante visión por computadora.
- Control diferencial de velocidad y generación de odometría a partir de realimentación de tracción.
- Configuración de destinos, supervisión y diagnóstico desde la interfaz táctil.
- Telemetría inalámbrica y señalización visual del estado operativo.

```mermaid
flowchart TD
    L[LiDAR] --> P[Procesamiento local / ROS 2]
    C[Cámara] --> P
    S[Sensores de distancia] --> E[Controlador electrónico]
    H[Pantalla HMI opcional] <--> P
    P <--> N[SLAM / Nav2]
    P <--> E
    E --> D[Drivers de potencia]
    D --> M[Tracción diferencial]
    E --> R[LED RGB perimetral]
    P <--> W[Wi-Fi / Bluetooth]
    E <--> O[LoRa]
    B[Batería recargable] --> A[Distribución de energía]
    A --> P
    A --> E
    A --> D
```

*Diagrama funcional de alto nivel; no representa un esquema de cableado ni una integración ya verificada.*

## Señalización LED RGB

La iluminación perimetral permite incorporar indicaciones visuales del estado del robot. Se propone la siguiente lógica de colores, configurable durante el desarrollo:

| Color | Estado propuesto |
| --- | --- |
| Azul | Navegación o misión activa |
| Verde | Disponible o misión completada |
| Amarillo | Espera, advertencia u obstáculo |
| Rojo | Falla o parada |
| Blanco | Inicialización o modo de configuración |

La señalización RGB no sustituye los dispositivos de seguridad ni las funciones de parada segura.

## Aplicaciones

- Logística interna de bodegas y centros de distribución.
- Transporte de cajas, herramientas y materiales entre estaciones de trabajo.
- Abastecimiento de líneas de producción y ensamblaje.
- Movimiento de insumos en empacadoras y plantas de procesamiento.
- Integración de módulos de transporte específicos para cada operación.
- Investigación y desarrollo en robótica móvil autónoma.

La aptitud para cada entorno depende de la evaluación de riesgos, condiciones del suelo, protección ambiental y pruebas con carga.

## Galería

| Vista posterior | Vista inferior |
| :---: | :---: |
| <img src="images/amr-200-pro-rear.png" alt="Vista posterior del AMR 200 Pro" width="410"> | <img src="images/amr-200-pro-bottom.png" alt="Vista inferior del AMR 200 Pro" width="410"> |

### Renders conceptuales iniciales

| Con torre | Sin torre |
| :---: | :---: |
| <img src="images/amr-200-pro-concept.png" alt="Render conceptual inicial con torre" width="420"> | <img src="images/amr-200-base-concept.png" alt="Render conceptual inicial sin torre" width="420"> |

*Los renders iniciales son anteriores a la incorporación de la tira LED perimetral.*

## Estado y próximos pasos

- Diseño CAD de la plataforma y configuraciones con y sin torre.
- Integración y puesta a punto de electrónica, sensores y tracción.
- Configuración y validación de ROS 2, SLAM y Nav2.
- Ensayos de capacidad de carga, estabilidad, frenado y autonomía.
- Evaluación de riesgos y validación de los sistemas de seguridad para uso industrial.

## Alcance del repositorio

Este repositorio presenta el proyecto, sus características y documentación visual. No incluye código fuente del robot, firmware, archivos CAD editables, lista de componentes ni instrucciones de fabricación. Tampoco constituye un paquete ROS 2 ejecutable.

## TAYULABS

Desarrollado por **TAYULABS — Ecuador**, empresa de tecnología enfocada en electrónica, automatización, IoT, visión por computadora y soluciones industriales.

Sitio web: [www.tayulabs.com](https://www.tayulabs.com/)

No se concede una licencia de código abierto mediante esta publicación documental. Las consultas sobre integración y uso del diseño pueden dirigirse a TAYULABS.

# Arquitectura funcional — TAYULABS AMR 200

[Volver al README](../README.md)

Este documento describe la arquitectura prevista a nivel de subsistemas. No contiene modelos comerciales de componentes ni esquemas de conexión.

## Capas funcionales

| Capa | Responsabilidad prevista |
| --- | --- |
| Percepción | Adquisición de datos LiDAR, cámara y sensores de distancia. |
| Navegación ROS 2 | Localización, mapeo SLAM, planificación y ejecución de rutas con Nav2. |
| Control de movimiento | Control diferencial, seguimiento de velocidad y realimentación de tracción. |
| Interfaz | Configuración y supervisión mediante pantalla táctil opcional. |
| Comunicaciones | Wi-Fi, Bluetooth y LoRa para conectividad y telemetría según la integración final. |
| Energía | Batería recargable y distribución hacia control y tracción. |
| Señalización | LED RGB perimetral para indicar estados de operación. |

## Flujo conceptual de navegación

1. Adquirir información del entorno mediante los sensores.
2. Estimar la posición del robot respecto al mapa.
3. Planificar un recorrido hacia el destino seleccionado.
4. Generar comandos de movimiento y enviarlos al controlador de tracción.
5. Actualizar la estimación de posición y detectar obstáculos durante el recorrido.
6. Informar el estado de la misión mediante la interfaz y señalización visual.

## Validación pendiente

La navegación y el control deben verificarse mediante ensayos de movimiento, precisión de localización, respuesta frente a obstáculos, frenado, pérdida de comunicaciones, carga y estabilidad. Se requiere una evaluación de riesgos y funciones de seguridad apropiadas e independientes del software de navegación antes de operar cerca de personas.

## Referencias de software

- [ROS 2 Documentation](https://docs.ros.org/)
- [Nav2 Documentation](https://docs.nav2.org/)

Las referencias describen tecnologías de software y no implican certificación ni una implementación final validada del robot.

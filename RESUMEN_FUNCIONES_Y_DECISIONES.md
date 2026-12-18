# BloodBoss — Resumen de funciones y decisiones

Este documento acompaña el maquetado inicial de BloodBoss y explica las decisiones contempladas para su uso por varias personas, la transparencia sobre el uso de inteligencia artificial y la prevención de respuestas inventadas.

## 1. Resumen de funciones de la interfaz

BloodBoss está planteado como un asistente para apoyar el desarrollo de videojuegos. Desde la interfaz, una persona puede iniciar una conversación y pedir ayuda en áreas como:

- **Programación:** explicación de código, orientación sobre lenguajes y apoyo para implementar funcionalidades.
- **Diseño de mecánicas:** ideas y orientación para construir sistemas de juego.
- **Motores de videojuegos:** apoyo relacionado con Unity, Unreal Engine, Godot y GameMaker.
- **Optimización y errores:** análisis de problemas, sugerencias de depuración y recomendaciones de rendimiento.

La interfaz también presenta sugerencias de inicio para que el usuario identifique rápidamente qué tipo de consulta puede realizar.

> **Alcance del maquetado:** el HTML y CSS entregados representan la interfaz visual. El envío real de mensajes, la conexión con un modelo de IA, el inicio de sesión y el almacenamiento de conversaciones requieren una implementación posterior.

## 2. Uso por varios usuarios

Se contempló que BloodBoss pueda ser utilizado por diferentes personas y que cada una tenga su propio espacio de trabajo. Para llevar esa idea a una versión funcional, se deberían implementar estas medidas:

- **Cuentas individuales:** cada persona debe iniciar sesión con una cuenta propia.
- **Separación de conversaciones:** cada conversación debe estar asociada al identificador de su propietario. Una persona no debe poder consultar el historial de otra.
- **Control de acceso:** el servidor debe comprobar los permisos en cada solicitud; no basta con ocultar información en la interfaz.
- **Protección de datos:** las credenciales deben almacenarse de forma segura y las comunicaciones deben utilizar HTTPS. También se deben limitar los datos personales que se guardan.
- **Sesiones independientes:** cerrar sesión debe finalizar el acceso de esa cuenta en el dispositivo.

**Decisión:** se propone una arquitectura con autenticación y almacenamiento de conversaciones por usuario. Esto permite que varias personas utilicen el asistente sin mezclar sus proyectos ni sus historiales. Estas capacidades son decisiones de diseño para la siguiente etapa; no están implementadas en el HTML/CSS actual.

## 3. Aviso sobre el uso de inteligencia artificial

La interfaz incluye este aviso debajo del campo de escritura:

> “BloodBoss puede cometer errores. Verifica el código antes de integrarlo en tu proyecto.”

Además, el asistente se identifica claramente como **BloodBoss AI**. De esta manera, la persona sabe que está interactuando con un sistema de inteligencia artificial y no con un desarrollador humano.

**Decisión:** comunicar el uso de IA de forma visible y sencilla ayuda a establecer expectativas realistas. El aviso también recuerda que las respuestas, especialmente el código, deben revisarse antes de utilizarlas.

## 4. Medidas para evitar presentar información inventada como hechos

Un asistente de IA puede generar respuestas incorrectas o completar información que no conoce. Para reducir ese riesgo, se contemplan las siguientes reglas de comportamiento:

1. **No inventar datos:** si BloodBoss no conoce una versión, función, documentación o resultado, debe decirlo en lugar de presentarlo como verdadero.
2. **Expresar incertidumbre:** diferenciar claramente entre información confirmada, una sugerencia, una hipótesis y algo que necesita comprobarse.
3. **Pedir contexto cuando falte:** solicitar el motor, la versión, el lenguaje, el mensaje de error o el fragmento de código necesario antes de dar una solución específica.
4. **Priorizar documentación confiable:** cuando una respuesta dependa de información técnica concreta, consultar documentación oficial o fuentes verificables y señalar de dónde procede la información.
5. **No fingir pruebas:** no afirmar que un código fue ejecutado, compilado o probado si el sistema no realizó realmente esa comprobación.
6. **Advertir sobre los límites:** recomendar probar los cambios en un entorno controlado, hacer copias de seguridad y revisar el código antes de integrarlo al proyecto.
7. **Corregir con transparencia:** si se detecta un error en una respuesta anterior, reconocerlo y proporcionar la corrección.

**Decisión:** BloodBoss debe priorizar la precisión y la transparencia por encima de responder rápidamente. Cuando no tenga suficiente información, debe reconocerlo y pedir lo necesario. Estas medidas reducen el riesgo de que una sugerencia se confunda con un hecho comprobado.

## 5. Decisiones generales de diseño

| Decisión | Motivo |
|---|---|
| Identidad visual oscura con acentos rojos | Mantiene la identidad de BloodBoss y crea contraste entre el fondo, las tarjetas y las acciones principales. |
| Panel lateral por áreas de trabajo | Organiza las capacidades del asistente y facilita encontrar el tipo de ayuda que se necesita. |
| Sugerencias de inicio | Ayudan a quienes no saben cómo comenzar una conversación. |
| Aviso visible sobre posibles errores | Promueve un uso responsable de las respuestas generadas por IA. |
| Diseño adaptable | Permite consultar la interfaz desde pantallas de escritorio y dispositivos móviles. |

## 6. Estado actual y trabajo pendiente

**Incluido en esta entrega:**
- Estructura HTML de la interfaz.
- Estilos CSS y adaptación responsive.
- Identificación visual de BloodBoss AI.
- Mensaje de bienvenida, áreas de trabajo y sugerencias.
- Aviso de que las respuestas pueden contener errores.

**Pendiente para convertirlo en un chatbot funcional:**
- Registro, inicio y cierre de sesión.
- Backend y conexión segura con el modelo de IA.
- Almacenamiento y aislamiento de conversaciones por usuario.
- Reglas de respuesta, recuperación de documentación y referencias verificables.
- Pruebas de seguridad, privacidad y calidad de respuestas.

---
**Nota:** este resumen documenta las funciones y decisiones contempladas para el proyecto. No afirma que las funciones de autenticación, almacenamiento o verificación automática ya estén implementadas.

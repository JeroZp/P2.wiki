# 📌 Sección 1. Generalidades del proyecto
## _1.1_ Descripción del problema y su solución software

En el contexto actual, la gestión eficiente de los recursos energéticos representa un desafío clave para empresas y comunidades, especialmente aquellas que buscan optimizar su consumo, maximizar el aprovechamiento de sus excedentes y participar en mercados energéticos dinámicos. Actualmente, nuestro equipo trabaja en un proyecto previamente iniciado que tiene como objetivo mejorar la administración de estos recursos mediante una plataforma digital. Hasta el momento, se ha desarrollado una página web que, alimentada por una base de datos, permite la visualización y monitoreo de la energía disponible.

No obstante, en respuesta a las necesidades expresadas por el cliente, se identificaron dos áreas prioritarias de mejora: la accesibilidad a la plataforma y la integración de un mecanismo eficiente de comercialización energética. Para abordar estos requerimientos, proponemos el desarrollo de una aplicación móvil compatible con el sistema operativo Android, en línea con las preferencias del cliente, y la implementación de un Marketplace de energía. Este Marketplace permitirá a los usuarios ofertar sus excedentes energéticos y adquirir recursos según sus necesidades, facilitando así la optimización de su consumo y promoviendo un ecosistema de intercambio energético eficiente y accesible.

Con esta solución, buscamos no solo mejorar la experiencia del usuario y la accesibilidad del sistema, sino también fomentar una gestión más dinámica y sostenible de los recursos energéticos, alineada con las tendencias de digitalización y transición energética.

## _1.2_ Personas y roles del proyecto

Una tabla que lista los integrantes del equipo, una forma de contacto
y el rol que desempeña (desarrollador, arquitecto, analista, tester o
SCRUM Máster)

<div align="center">

| Nombre | Rol  | Contacto |
|--|--|--|
| Samuel Acosta Aristizábal | UI/UX Designer, Desarrollador | sacostaa1@eafit.edu.co |
| Jerónimo Perez Baquero | Arquitecto, Tester | jperezb5@eafit.edu.co |
| Juan Jose Gabriel Cañon Diaz | Desarrollador | jjcanond@eafit.edu.co |
| Katherin Nathalia Allin Murillo | Analista | knallinm@eafit.edu.co |

</div>

## _1.3_ Público objetivo y contexto

Nuestra plataforma es sistema energético dirigido a empresas y comunidades, permitiéndoles monitorear en tiempo real su consumo de energía. A través de esta funcionalidad, los usuarios pueden optimizar el uso de sus recursos, reduciendo costos y mejorando la eficiencia energética.

Además, el sistema está diseñado para evolucionar hacia un Marketplace de energía, donde las empresas y comunidades podrán comercializar sus excedentes energéticos o adquirir energía de otros usuarios a precios previamente acordados. Esta plataforma fomenta un modelo de intercambio eficiente y accesible, promoviendo la sostenibilidad y la optimización de los recursos energéticos.

## _1.4_ Descripción del proceso de interacción

![flujo (1)](https://github.com/user-attachments/assets/fbed2384-e2ab-4caa-a294-76a14e216d64)

## _1.5_ Glosario de términos 

Visita nuestra pagina de [Glosario de Términos](Glosario-de-Términos)

 
<hr>

# 🔍 Sección 2: Determinación de Necesidades

Técnicas elegidas para la elaboración y licitación de requisitos:

**Entrevistas:** Las entrevistas son reuniones que pueden ser virtuales o presenciales, donde se realizan una serie de preguntas para obtener las respuestas correspondientes en el contexto de un dominio de problema específico para tender los requisitos funcionales y no funcionales del sistema a través de historias de usuarios.

**Reuniones:** Se utilizará un esquema de reuniones periódicas para informar el avance del desarrollo, corregir problemas o discrepancias entre el requerimiento del usuario y el sistema desarrollado de ser necesario, con el objetivo de orientar toda la solución hacia el correcto cumplimiento y satisfacción del requerimiento.

Para revisar la sesiones puede visitar la pagina de [Pruebas de reuniones](Pruebas-de-reuniones)

## _2.2_ Exploración de antecedentes y aplicaciones similares
**ENEL X**
Lo que diferencia a Enel X de nuestro sistema es que se especializa solo en la parte de monitoreo de energía en tiempo real y está ubicado en Argentina.

**Link:** https://www.enelx.com/ar/es/empresas/plataformas-de-gestion/Monitoreo-en-tiempo-real

### Capturas de Pantalla

<p align="center">
  <img src="https://github.com/user-attachments/assets/ac35d1d2-a93c-4366-b443-b28a7034dbd0" width="300">
  <img src="https://github.com/user-attachments/assets/eb0556ff-6a90-4c0d-a337-73de8e530e96" width="300">
  <img src="https://github.com/user-attachments/assets/232ae6e0-b8d4-4149-81cb-bef6b8791c51" width="300">
</p>

<hr>

**TuOnda**
El factor diferencial de tuOnda con respecto anuestro proyecto es que este se especializa en la venta de energía pero a grandes empresas como lo son EPM, Cens, Energía de Pereira y ElectroHuila, entre otras.

**Link:** https://tuonda.com.co/

#### Capturas de Pantalla

<p align="center">
  <img src="https://github.com/user-attachments/assets/59bb3bea-5dbf-4b79-9a57-125925268a57" width="300">
  <img src="https://github.com/user-attachments/assets/4c952347-7a7d-4f1a-bcb3-b4d87f296832" width="300">
</p>

<hr>

**EPM**
EPM tiene un apartado dentro de su empresa de venta de energía a las personas del común, sin embargo este se diferencia de nuestro sistema porque el de EPM funciona con energía solar y es como un canje de cierta parte de energía eléctrica con energía solar y a cambio de ciertos beneficios.

**Link:** https://www.epm.com.co/clientesyusuarios/energia/tipos-de-energia/energia-solar/venta-de-energia-solar.html#

#### Capturas de Pantalla

<p align="center">
  <img src="https://github.com/user-attachments/assets/b16859fc-c92a-4710-ab5e-4c241f3845c2" width="300">
  <img src="https://github.com/user-attachments/assets/01e55c60-10c7-4d9b-8210-f903b7daa2fd" width="300">
</p>

<hr>

Adicional a estos queremos mencionar 2 alternativas que encontramos con IA bajo la estructura vista en la clase #3

| Criterios | EnergyMarket  | Power2Peer |
|--|--|--|
| Funcionalidad | Actua como un Marketplace de energia |Comercialización de energía asegurada por blockchain  |
| UX | Sencilla enfocada en facilidad de uso | Sencilla y poco intuitiva |
| Tecnologías | No información | JavaScript, Solidity, React Native, Truffle y Blockchain de SDN |
| Modelos de negocio | Marketplace de energía basado en oferta y demanda |Transacciones directas entre productores y consumidores|
| Seguridad | No información|Seguridad en blockchaikn, con registros inmutables y encriptación avanzada|
| Rendimiento | Limitada por la infraestructura | Alta eficiencia en transacciones peer to peer  |

<hr>

# 🗺 Sección 3: User Story Mapping y Backlog del producto

## _3.1_ Story mapping


<p align="center">
  <img src="https://github.com/user-attachments/assets/8b5c8548-5235-48fd-b3f8-d41518121cd6" width="1000">
</p>

**Link:** https://miro.com/welcomeonboard/NFpWemgxSmsvMUI4ak9XUjJoNWE0WlVFditncGkvWC9jV0VKSzl2dnNiVmp3THpwS1ROZFFBUHFDNjRIaWxZMTcwV3hSREpJdE9QT040T3ZvWFJ3Um00TTNLakUwd0VFRkE2T0NBWk5CUXpEamVJc1Z2RlFzK1hmTlJ2SDRCMXFnbHpza3F6REdEcmNpNEFOMmJXWXBBPT0hdjE=?share_link_id=355807133262

***

## _3.2_ Backlog del producto


### 📌 Historias de Usuario - Requisitos Funcionales

| **ID** | **Historia de Usuario** |
|--------|-------------------------|
| **1a** | Como usuario final, deseo poder iniciar sesión en mi aplicación móvil para gestionar mis consumos y producción energética de manera personalizada. |
| **1b** | Como usuario final, deseo poder registrarme en el sistema desde mi aplicación móvil para comenzar a monitorear mis datos energéticos. |
| **2a** | Como usuario final, quiero observar mis consumos energéticos desglosados por días y horas para identificar patrones y ahorrar energía. |
| **2b** | Como usuario final, quiero tener gráficos interactivos que muestren mi consumo energético mensual, para entender mejor mis gastos y optimizarlos. |
| **3a** | Como usuario final, deseo poder monitorear la producción energética diaria y semanal para asegurarme de que estoy generando suficiente energía. |
| **3b** | Como usuario final, quiero visualizar tendencias en mi producción energética para anticipar posibles fluctuaciones y planificar mi consumo. |
| **4a** | Como usuario final, quiero acceder a la analítica de mis consumos energéticos, incluyendo predicciones para los próximos días, para tomar decisiones informadas. |
| **4b** | Como usuario final, quiero analizar la eficiencia de mi producción energética con recomendaciones basadas en mis datos históricos para mejorar mi rendimiento. |
| **4c** | Como usuario final, quiero obtener análisis que comparen mi consumo real con las predicciones de consumo y generación, para identificar tendencias y tomar decisiones informadas. |
| **5a** | Como usuario final, quiero establecer y modificar límites de consumo máximo de energía, para evitar penalizaciones y optimizar mi uso energético. |
| **6a** | Como usuario final, quiero crear y gestionar ofertas para vender mi energía excedente, con el fin de aprovechar al máximo la energía que genero y no consumo. |
| **7a** | Como usuario final, quiero explorar y evaluar ofertas de energía disponibles en el mercado, para comprar energía adicional cuando la necesite al mejor precio. |
| **8a** | Como usuario final, quiero comprar y vender energía a través de contratos inteligentes, para garantizar que las transacciones sean seguras, rápidas y confiables. |
| **9a** | Como usuario final, quiero recibir alertas en tiempo real cuando mi generación de energía sea baja, mi consumo sea alto y haya transacciones relacionadas con mi energía, para tomar acciones oportunas y evitar problemas energéticos. |
| **10a** | Como usuario registrado, quiero iniciar sesión y gestionar mi perfil, para personalizar mis datos y ajustar configuraciones según mis necesidades. |


### 📌 Historias de Usuario - Requisitos No Funcionales

| **ID** | **Historia de Usuario** |
|--------|-------------------------|
| **11a** | Como usuario final, quiero que todos mis datos sean almacenados y transmitidos de manera encriptada, para proteger mi información personal y financiera contra accesos no autorizados. |
| **12a** | Como administrador del sistema, quiero que la aplicación sea completamente escalable y siempre disponible, para garantizar un servicio confiable, incluso con un gran número de usuarios. |
| **13a** | Como usuario del sistema, quiero que las consultas de datos y análisis sean rápidas y eficientes, para acceder a la información en tiempo real sin demoras. |
| **14a** | Como usuario del sistema, quiero que los errores sean manejados correctamente con mensajes claros y específicos, para saber cómo resolverlos o reportarlos. |
| **15a** | Como usuario del sistema, quiero que la plataforma funcione adecuadamente incluso si un microservicio falla, para evitar interrupciones en el servicio. |
| **16a** | Como desarrollador o nuevo miembro del equipo, quiero acceder a documentación clara y completa del sistema y la API, para comprender rápidamente su funcionamiento y comenzar a trabajar sin dificultades. |

Todo en el Prioritized Backlog
**Link:** https://github.com/users/JeroZp/projects/3

<hr>

# ✅ Sección 4: Sprint Backlog

Detallar las historias de usuario asignadas para el próximo Sprint (Sprint 1), especificando los criterios de aceptación, el miembro del equipo responsable de la historia, las tareas a completar para lograr las historias de usuario y la estimación del esfuerzo.

**Link:** https://github.com/users/JeroZp/projects/3

<hr>

# 🎨 Sección 5: Prototipos/ Mockups 

Para ver los mockups visítanos en la pagina de la wiki: [Documentación Front‐End](Documentación-Front‐End)

<hr>

# 📊 Sección 6: Test de Usabilidad y Aceptación

![1](https://github.com/user-attachments/assets/2f0e2a73-8d70-4233-8f74-21815effaf6b)
![2](https://github.com/user-attachments/assets/9ed2b1b0-25b3-4554-81a5-4ba8345e1c92)
![3](https://github.com/user-attachments/assets/a3533379-2703-4a9f-9dcd-d3e96fa34b1e)


# Base Arquitectura
## Alcance
El proyecto consiste en el desarrollo e integración de una aplicación móvil que replicará y ampliará las funcionalidades de la web app existente. La aplicación tendrá como objetivo principal ofrecer a los usuarios una experiencia intuitiva y accesible para gestionar y monitorear sus datos energéticos.

El alcance funcional de la aplicación incluirá:
1.	Visualización de consumos y producción: Los usuarios podrán acceder a datos en tiempo real y históricos sobre un consumo energético y producción (por ejemplo, si cuentan con paneles solares u otras fuentes de energía renovable). Se incluirán gráficos interactivos, tendencias y comparativas para facilitar el análisis.
2.	Modelos Predictivos: la aplicación integrará algoritmos de machine learning para ofrecer predicciones personalizadas sobre el consumo futuro, la producción energética y la optimización de recursos. Estos modelos se basarían en datos históricos y factores externos como condiciones climáticas o patrones de uso.
3.	Mercado Energético: El Módulo de Mercado Energético permite a los usuarios participar activamente en la compra y venta de energía, ofreciendo herramientas para crear y gestionar ofertas con precios y cantidades personalizadas. Los usuarios accederán a información en tiempo real sobre precios y tarifas dinámicas, junto con recomendaciones inteligentes para ajustar sus ofertas o consumo según las condiciones del mercado. Esto permitirá maximizar ingresos, reducir costes y tomar decisiones informadas para optimizar su participación en el mercado energético.
4.	Energía Almacenada: La aplicación incluirá un módulo para monitorear y gestionar la energía almacenada (por ejemplo, en baterías). Los usuarios podrán visualizar el porcentaje de la carga, la capacidad de almacenamiento y la energía disponible

## Descripción de componentes
### Aspectos estructurales y arquitectónicos de la solución

| **Tipo Aplicación:** | Mobile App |
|----------------------|------------|
| **Estilo Arquitectónico:** | **Arquitectura Basada en Microservicios**<br>**Justificación:** Permite escalar cada servicio de manera independiente, facilitando la integración con terceros.<br>**Implicaciones:** Mayor complejidad en la gestión de despliegues y comunicación entre servicios, pero mayor flexibilidad. |
| **Lenguaje de programación** | JavaScript / TypeScript |
| **Aspectos técnicos** | Node.js, MySQL, TailwindCSS, FastAPI |
| **Frameworks** | React Native, Expo |

* ## Vista lógica - Diagrama de clases de diseño
![image](https://github.com/user-attachments/assets/3ccfb4df-4a83-4e61-8cd1-b63130667aec)
* ## Vista lógica - Diagrama entidad - relación
![image](https://github.com/user-attachments/assets/edc1a483-69b3-40e8-83d7-f99048775bcf)
* ## Vista física - Modelo de arquitectura
![image](https://github.com/user-attachments/assets/27a28793-d7fe-4734-af20-950ca9376674)


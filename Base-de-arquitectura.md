# 🎯 Alcance
El proyecto consiste en el desarrollo e integración de una aplicación móvil que replicará y ampliará las funcionalidades de la web app existente. La aplicación tendrá como objetivo principal ofrecer a los usuarios una experiencia intuitiva y accesible para gestionar y monitorear sus datos energéticos.

**El alcance funcional de la aplicación incluirá:**

_**1.	Visualización de consumos y producción:**_ Los usuarios podrán acceder a datos en tiempo real y históricos sobre un consumo energético y producción (por ejemplo, si cuentan con paneles solares u otras fuentes de energía renovable). Se incluirán gráficos interactivos, tendencias y comparativas para facilitar el análisis.

_**2.	Modelos Predictivos:**_ la aplicación integrará algoritmos de machine learning para ofrecer predicciones personalizadas sobre el consumo futuro, la producción energética y la optimización de recursos. Estos modelos se basarían en datos históricos y factores externos como condiciones climáticas o patrones de uso.

_**3.	Mercado Energético:**_ El Módulo de Mercado Energético permite a los usuarios participar activamente en la compra y venta de energía, ofreciendo herramientas para crear y gestionar ofertas con precios y cantidades personalizadas. Los usuarios accederán a información en tiempo real sobre precios y tarifas dinámicas, junto con recomendaciones inteligentes para ajustar sus ofertas o consumo según las condiciones del mercado. Esto permitirá maximizar ingresos, reducir costes y tomar decisiones informadas para optimizar su participación en el mercado energético.

_**4.	Energía Almacenada:**_ La aplicación incluirá un módulo para monitorear y gestionar la energía almacenada (por ejemplo, en baterías). Los usuarios podrán visualizar el porcentaje de la carga, la capacidad de almacenamiento y la energía disponible

# 📦 Descripción de componentes
## Aspectos estructurales y arquitectónicos de la solución

<div align="center">

| **Tipo Aplicación:** | Mobile App |
|----------------------|------------|
| **Estilo Arquitectónico:** | **Arquitectura Basada en Microservicios**<br>**Justificación:** Permite escalar cada servicio de manera independiente, facilitando la integración con terceros.<br>**Implicaciones:** Mayor complejidad en la gestión de despliegues y comunicación entre servicios, pero mayor flexibilidad. |
| **Lenguaje de programación** | JavaScript / TypeScript |
| **Aspectos técnicos** | Node.js, Express js, PostgreSQL |
| **Frameworks** | React Native, Expo |


</div>

## Vista lógica - Diagrama de clases de diseño

<div align="center">

![image](https://github.com/user-attachments/assets/3ccfb4df-4a83-4e61-8cd1-b63130667aec)

</div>

https://lucid.app/lucidchart/52138e93-535e-461a-af1c-7a30414be137/edit?viewport_loc=-73%2C12%2C1943%2C899%2CHWEp-vi-RSFO&invitationId=inv_b9bfc424-372b-409d-bd7f-12387f188f49

## Vista lógica - Diagrama entidad - relación

<div align="center">

![Imagen de WhatsApp 2025-03-08 a las 17 59 36_77bfa29d](https://github.com/user-attachments/assets/0bfbb77f-74d7-4f08-be4b-54bfc644f1be)

</div>

## Vista física - Modelo de arquitectura

<div align="center">

![image](https://github.com/user-attachments/assets/27a28793-d7fe-4734-af20-950ca9376674)

</div>

https://lucid.app/lucidchart/a28d7e65-e6a4-4913-b59c-8dd962c45fc2/edit?invitationId=inv_b380e64f-9526-4b29-8417-bfdcce3d8b14

# 📝 Guía de Estilo de Programación para React Native con Expo
## General
* Usar TypeScript en lugar de JavaScript para mayor seguridad y mantenibilidad.
* Seguir la estructura recomendada por Expo y React Native.
* Mantener el código modular y reutilizable.
## Nomenclatura
* **Clases y Componentes:** `PascalCase` (e.g., `UserProfileScreen`).
* **Funciones y Métodos:** `camelCase` (e.g., `handlePress`).
* **Variables:** `camelCase` (e.g., `userName`).
* **Constantes: `UPPER_CASE_SNAKE_CASE` (e.g., `API_BASE_URL`).
* **Archivos: `kebab-case.tsx` (e.g., `user-profile.tsx`).
* **Hooks personalizados:** `useCamelCase` (e.g., `useFetchData`).
## Estructura del proyecto
```bash
/root
  ├── src/
  │   ├── components/ (componentes reutilizables)
  │   ├── screens/ (pantallas principales)
  │   ├── navigation/ (configuración de navegación)
  │   ├── hooks/ (custom hooks)
  │   ├── context/ (context API state management)
  │   ├── services/ (llamadas API, autenticación)
  │   ├── utils/ (funciones auxiliares)
  │   ├── assets/ (imágenes, fuentes, íconos)
  ├── App.tsx
  ├── package.json
  ├── tsconfig.json
```
## Reglas de programación
### Reglas para componentes
* Todos los componentes deben ser funciones y usar tipado en TypeScript.
* No se debe escribir lógica dentro del renderizado, separar en funciones auxiliares o hooks.
* Cada componente debe estar en su propio archivo dentro de `src/components` o `src/screens`.
* Los componentes deben ser reutilizables.
### Ejemplo de Componente en React Native

```tsx
const MyComponent: React.FC<{ title: string }> = ({ title }) => 
  return (
    <View>
      <Text>{title}</Text>
    </View>
  );
};
```
### Reglas para Hooks
* Todos los hooks personalizados deben comenzar con use (e.g., `useFetchData`).
* No se deben llamar hooks dentro de condicionales o bucles.
* Los hooks deben estar en la carpeta `src/hooks` y documentados con comentarios.

```tsx
const useFetchData = (url: string) => {
  const [data, setData] = useState(null);
  useEffect(() => {
    fetch(url).then(response => response.json()).then(setData);
  }, [url]);
  return data;
};
```
### Reglas para Manejo de estado
*  Usar `useState` solo para estados locales, evitar su uso para datos complejos
### Reglas para Rutas y Navegación
* Toda pantalla debe estar registrada en `src/navigation`.
* Los parámetros deben ser tipados y validados.
###  Reglas para Servicios y API
* Toda lógica de API debe estar en `src/services`, no en los componentes.
* Se debe manejar errores con `try/catch` y evitar llamadas directas dentro de los componentes.
* Usar `react-query` `fetch` con `async/await`.
```tsx
const fetchData = async (): Promise<DataType[]> => {
  try {
    const response = await fetch('https://api.example.com/data');
    if (!response.ok) {
      throw new Error('Error fetching data');
    }
    return await response.json(); 
  } catch (error) {
    console.error(error);
    return [];
  }
};
```
### Reglas para Estilos
* No usar estilos inline a menos que sean condicionales.
* Preferir `StyleSheet.create` para optimizar rendimiento.
* No mezclar estilos en el mismo archivo del componente.

```tsx
import { StyleSheet } from 'react-native';

const styles = StyleSheet.create({
  container: {
    flex: 1,
    alignItems: 'center',
    justifyContent: 'center',
  },
  title: {
    fontSize: 20,
    fontWeight: 'bold',
  },
});

export default styles;
```

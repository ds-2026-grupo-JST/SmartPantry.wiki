**Arquitectura adoptada**

El sistema adopta una arquitectura monolítica en capas basada en ABP Application (Layered). Esto significa que el backend se desarrolla y despliega como una única aplicación, utilizando un solo repositorio y un único pipeline, pero manteniendo una separación lógica entre las distintas responsabilidades del sistema.

**La solución se organiza en las siguientes capas:**

**Presentación:** Angular implementa la interfaz web con la que interactúa el usuario, mientras que HttpApi/Host expone los servicios del backend mediante una API.
**Aplicación:** Application coordina los casos de uso del sistema y actúa como intermediario entre la interfaz y las reglas del dominio.
**Dominio:** Domain contiene el modelo del negocio, sus reglas e invariantes.
**Infraestructura:** EntityFrameworkCore se encarga del acceso y la persistencia de los datos en la base de datos.

En esta arquitectura no se utilizan microservicios ni módulos desplegables de forma independiente. Todo el backend forma parte de una misma unidad de despliegue. La principal ventaja para el proyecto es que reduce la complejidad de desarrollo, prueba y despliegue durante la cursada. Como riesgo, si no se respetan correctamente las responsabilidades de cada capa, puede generarse acoplamiento interno entre ellas.





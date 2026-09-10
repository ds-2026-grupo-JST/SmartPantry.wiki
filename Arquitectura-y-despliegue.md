# Arquitectura y despliegue

## Arquitectura adoptada

El sistema adopta una **arquitectura monolítica en capas basada en ABP Application (Layered)**.  
Esto significa que el backend se desarrolla y despliega como una única aplicación, utilizando un solo repositorio y un único pipeline, pero manteniendo una separación lógica entre las distintas responsabilidades del sistema.

### Capas principales

1. **Presentación:** Angular implementa la interfaz web con la que interactúa el usuario, mientras que HttpApi/Host expone los servicios del backend mediante una API.
2. **Aplicación:** Application coordina los casos de uso del sistema y actúa como intermediario entre la interfaz y las reglas del dominio.
3. **Dominio:** Domain contiene el modelo del negocio, sus reglas e invariantes.
4. **Infraestructura:** EntityFrameworkCore se encarga del acceso y la persistencia de los datos en la base de datos.

### Características de la arquitectura

- Existe un **único backend desplegable**.
- Se utiliza **un solo repositorio y un único pipeline**.
- No se utilizan **microservicios** ni módulos desplegables de forma independiente.
- La solución está organizada mediante una **separación lógica por capas**.

### Ventaja principal

La principal ventaja de esta arquitectura es que **reduce la complejidad** al momento de desarrollar, probar y desplegar el sistema durante la cursada.

### Riesgo principal

El principal riesgo es que, si no se respetan correctamente las responsabilidades de cada capa, puede generarse **acoplamiento interno** entre ellas.

## Diagrama de componentes

A continuación se presenta el diagrama UML de componentes del sistema:

<img width="778" height="564" alt="Captura de pantalla 2026-09-09 a la(s) 11 42 39 p  m" src="https://github.com/user-attachments/assets/140e8026-0418-4aea-b70b-241f6fcd9ebb" />

[Descargar archivo editable del diagrama (.drawio)](https://drive.google.com/file/d/1scw8gOq041_4DQb4U9cuqNzrSlcJmmhL/view?usp=sharing)

## Diagrama de despliegue

En este diagrama se representa de forma conceptual dónde se ejecuta cada parte del sistema.

<img width="769" height="438" alt="Captura de pantalla 2026-09-10 a la(s) 12 19 03 a  m" src="https://github.com/user-attachments/assets/db29ff1d-4fc1-462d-816c-66176b3741f0" />

[Descargar archivo editable del diagrama (.drawio)](https://drive.google.com/file/d/1dnHSeMSXu7wd82CvUeTYMtXvzHBJr5N6/view?usp=sharing)


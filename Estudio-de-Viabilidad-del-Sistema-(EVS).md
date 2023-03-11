 ### Requisitos

| **Numero** | **Prioridad** | **Descripción**                                             | **MVP** | **Fuente**         |
|------------|---------------|-------------------------------------------------------------|---------|--------------------|
| 01         |       1       | CRUD de publicaciones (administrador)           |   ✅    |   Cliente          |
| 02         |       1       | Read de publicaciones (usuario)                                  |   ✅    |   Cliente          |
| 03         |       1       | Frontend web profesional y sencillo                           |   ✅       |   Cliente   |
| 04         |       2       | Implementación de pagos por suscripción          |    ✅     |  Cliente   |
| 05         |       3       | Implementación de donativos por "like"                   |      |   Cliente          |
| 06         |       2       | Login con email y contraseña                                |     ✅    |   Eq. Desarrollo         |
| 07         |       2       | Gestión de permisos con roles (usuario y administrador)     |   ✅   |   Eq. Desarrollo          |
| 08         |       1       | Accesible vía web sin instalación de aplicaciones de escritorio     |   ✅   |   Cliente          |
| 09         |       2       | Clasificación de publicaciones en "libres" y "de pago"     |   ✅   |   Cliente          |
| 10         |       3       | Contenidos personalizados en función de gustos del usuario     |   ✅   |   Cliente          |
### Alternativas

#### 1. Wordpress

#### 2. Aplicación de desarrollo propio (API REST HATEOAS)

#### 3. Aplicación de desarrollo propio (FRONT + BBDD)

### Cumplimiento de requisitos

| **Numero** | **Prioridad** | **Descripción**                                                 | **GOOGLE DRIVE** | **APP WEB**  |
|------------|---------------|-----------------------------------------------------------------|------------------|--------------|
| 01         |       1       | CUD de símbolos, datos e imágenes (administrador)               |        ✅        |      ✅      |
| 02         |       1       | Read de símbolos (usuario)                                      |        ✅        |      ✅     |
| 03         |       3       | Propuesta de símbolo (usuario)                                  |        ❓        |      ✅     |
| 04         |       3       | Aprobar/denegar un símbolo propuesto (administrador)            |        ❓        |      ✅     |
| 05         |       2       | Búsqueda de símbolos por filtro de datos                        |                  |      ✅     |
| 06         |       3       | Login con email y contraseña                                    |                  |      ✅     |
| 07         |       2       | Gestión de permisos con roles (usuario y administrador)         |        ❓        |      ✅     |
| 08         |       1       | Accesible vía web sin instalación de aplicaciones de escritorio |        ✅        |      ✅     |

    * ❓ Cumplimiento parcial del requisito.
    * ✅ Cumplimiento total del requisito.

### Matriz de decisión

| ALTERNATIVA  | USABILIDAD | PLANIFICACIÓN | RIESGOS | REQUISITOS | ESCALABILIDAD | MANTENIMIENTO | PUNTUACIÓN PONDERADA |
|--------------|------------|---------------|---------|------------|---------------|---------------|----------------------|
| Ponderación  | 0,5        | 0,5           | 1       | 1          | 0,5           | 0,5           |                      |
| GOOGLE DRIVE | 5          | 10            | 9       | 5          | 3             | 10            | 7                    |
| APP WEB      | 10         | 3             | 7       | 10         | 8             | 6             | 7,6                  |


### Reunión EVS

Aprobada la alternativa de desarrollo propio de una APP WEB.

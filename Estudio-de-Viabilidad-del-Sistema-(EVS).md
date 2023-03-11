 ### Requisitos

| **Numero** | **Prioridad** | **Descripción**                                                                  | **MVP** | **Fuente**         |
|------------|---------------|----------------------------------------------------------------------------------|---------|--------------------|
| 01         |       1       | CRUD de publicaciones (administrador)                                            |   ✅    |   Cliente          |
| 02         |       1       | Read de publicaciones (usuario sin suscripción)                                  |   ✅    |   Cliente          |
| 03         |       1       | Frontend web profesional, con buena usabilidad y enlace a RRSS.                  |   ✅    |   Cliente          |
| 04         |       2       | Implementación de pagos por suscripción contenido premium.                       |   ✅    |  Cliente           |
| 05         |       3       | Implementación de pagos por "like".                                              |          |   Cliente          |
| 06         |       2       | Login con email y contraseña.                                                    |   ✅    |   Eq. Desarrollo   |
| 07         |       2       | Gestión de permisos con roles (usuario , usuario de pago y administrador)        |   ✅    |   Eq. Desarrollo   |
| 08         |       1       | Accesible vía web sin instalación de aplicaciones de escritorio.                 |   ✅    |   Cliente          |
| 09         |       2       | Clasificación de publicaciones en "libres" y "de pago".                          |   ✅    |   Cliente          |
| 10         |       3       | Contenidos personalizados en función de gustos del usuario                       |          |   Cliente          |
### Alternativas

#### 1. Wordpress

#### 2. Aplicación de desarrollo propio (API REST HATEOAS)

#### 3. Aplicación de desarrollo propio (FRONT + BBDD)

### Cumplimiento de requisitos

| **Numero** | **Prioridad** | **Descripción**                                                                  | **WORDPRESS** | **APP PROPIA** |       
|------------|---------------|----------------------------------------------------------------------------------|---------|--------------------|
| 01         |       1       | CRUD de publicaciones (administrador)                                            |      ✅       |       ✅      |
| 02         |       1       | Read de publicaciones (usuario sin suscripción)                                  |      ✅       |       ✅      |
| 03         |       1       | Frontend web profesional, con buena usabilidad y enlace a RRSS.                  |      ❓       |       ✅      |
| 04         |       2       | Implementación de pagos por suscripción contenido premium.                       |      ✅       |       ✅      |
| 05         |       3       | Implementación de pagos por "like".                                              |       ❓      |       ✅      |
| 06         |       2       | Login con email y contraseña.                                                    |      ✅       |       ✅      |
| 07         |       2       | Gestión de permisos con roles (usuario , usuario de pago y administrador)        |      ❓       |       ✅      |
| 08         |       1       | Accesible vía web sin instalación de aplicaciones de escritorio.                 |      ✅       |       ✅      |
| 09         |       2       | Clasificación de publicaciones en "libres" y "de pago".                          |      ✅       |       ✅      |
| 10         |       3       | Contenidos personalizados en función de gustos del usuario                       |      ❓       |       ✅      |

    * ❓ Cumplimiento parcial del requisito.
    * ✅ Cumplimiento total del requisito.

### Matriz de decisión

| ALTERNATIVA  | USABILIDAD | PLANIFICACIÓN | RIESGOS | REQUISITOS | ESCALABILIDAD | MANTENIMIENTO | PUNTUACIÓN PONDERADA |
|--------------|------------|---------------|---------|------------|---------------|---------------|----------------------|
| Ponderación  | 2          | 1             | 2       | 2          | 1             | 2             |                      |
| WORDPRESS    | 6          | 10            | 9       | 6          | 3             | 10            | 7,5                  |
| APP PROPIA   | 10         | 6             | 7       | 10         | 8             | 6             | 8                    |


### Reunión EVS

Aprobada la alternativa de desarrollo propio de una APP WEB.

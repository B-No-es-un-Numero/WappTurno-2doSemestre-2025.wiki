Sprint #1

# Sprint 1
📅 **Fecha:** 02/09/2025 - Sprint planning
👥 **Participantes:** Equipo completo
🕒 **Duración:** 30 minutos

---

## Temas tratados  
- Temas tratados
  - Recepción de los requerimientos específicos del módulo Fullstack.
  - División de tareas, tanto de frontend como de backend.
  - Clarificación de cantidad de pantallas para frontend.
  - Recepción de correcciones a sprint 0.

- Herramientas utilizadas:
  - **GitHub** → repositorio y kanban del proyecto
  - **Google meet** → reunión virtual
  - **Whatsapp** -> emulación de daily meetings

---

## Acuerdos  
- Se distribuyeron los roles buscando eficiencia como equipo y aprovechando las fortalezas individuales, a la vez que se aprovechó la oportunidad de practicar aquellos aspectos nuevos y más desafiantes para cada integrante.
- Se conversó sobre el manejo y nomenclatura de las ramas feature, para lograr una mejor organización del proyecto.

---

## Historias de usuario:
Documento: https://docs.google.com/spreadsheets/d/1-LDxfTTfdwKR-7SeenErJgCyiU7HL8lH/edit?usp=sharing&ouid=117219416240947268361&rtpof=true&sd=true

---

## Registros de dailies de la sprint:
- 05/09/2025  _Diván, Guillermo_ . BACKEND: Creación del entorno virtual de backend, scripts y conexión a db. Creación del .env y .gitignore. Actualización del programa iniciado el semestre anterior, modularizando y determinando patrón de arquitectura DAO, tal como se plantea en el módulo 5 de Fullstack. Desarrollo inicial de métodos en User_service y solamente register en User_DAO. 

- 06/09/2025 _Diván, Guillermo_ . BACKEND: Modificaciones en la conexión a db.

- 08/09 _Romero, Joaquín_ . FRONTEND: Instalación y uso de Bootstrap para el uso de componentes.
Creación de la pagina Home y la página contacto.
Creación de componente navbar y sus respectivos links para redirección de páginas.

- 08/09 _Romero, Joaquín_ . Mejora visual home, sección para acceso a la página de registro y de login. 

- 09/09/2025 _Diván, Guillermo_ . DOCUMENTACIÓN: Modificaciones solicitadas en IEEE830 y Readme.
             _Bruvera, Melina_ . BACKEND: creación de métodos de get_user_by_email, get_all_users, get_all_doctor, update_user, disable_account. Modificación de archivo Menu.py y User_service para poder utilizar correctamente los métodos.

- 10/09/2025 _Galiño, Alvaro_ . FRONTEND: Creación de páginas "Services", "Appointment" y "New-Appointment". Implementación de tarjetas para cada servicio con descripcion e imagenes y los enlaces para redirigir a ellas. Se mejoró la estructura de las tarjetas en services.html para incluir un despliegue de información detallada por cada servicio. Se renombró la carpeta assests a assets y se corrigieron las rutas en los archivos HTML.

- 11/09/2025 _Diván, Guillermo_ . FRONTEND: Corrección de redirecciones, agregado de imágenes "work in progress", corrección de menúes. Trabajo conjunto con Romero y Galiño. DOCUMENTACIÓN: Agregado de modelo relacional y script actualizado. Kanban: modificación de milestones de acuerdo a lo solicitado. BACKEND: Modificaciones de User_service y menú referentes a métodos de solo admin. Trabajo conjunto con Bruvera.

- 12/09/2025 _Natale, Gabriel_ . BACKEND: Creación de metodos get_user_by_id y get_all_users_by_role en USER_DAO.py. 

- 13/09/2025 _Diván, Guillermo_ . FRONTEND: Corrección de carga de imágenes y redimensión de "work in progress". Trabajo conjunto con Galiño. BACKEND: Modificación a cierre en métodos get, corrección de bug en update user. Trabajo conjunto con Natale. DOCUMENTACIÓN: Puesta a punto de readme (backend), issues del kanban, wiki (aporte en dailies de acuerdo a lo solicitado).
             _Bruvera, Melina_ . PLANIFICACIÓN DE SPRINT: Modificación del documento de planificación de historias de usuario. Modificación de las tareas antes creadas con su historia de usuario y criterios de aceptación. Modificación de readme con información tecnica util de frontend.
                                  

---

## Sprint Review
 * Durante este sprint se completaron los objetivos planificados: desde backend, se logró prontamente la conexión a la base de datos y se avanzó en el desarrollo del módulo de gestión de usuarios (registro, login, modificación, búsquedas de uno o varios usuarios, eliminación lógica y física) acercándonos a un patrón de arquitectura DAO, facilitando la organización en futuros sprints. 
 * Desde el frontend, se desarrollaron con las tecnologías señaladas las pantallas previstas: contact, services, my_appointments, new_appointment, mientras que a las restantes se las estableció como “in progress”.
 * Se realizaron pruebas de flujo en frontend y de los distintos métodos (tanto happy path como corner cases más usuales) en backend. Se validó que las características entregadas cumplieran con los criterios de aceptación explicitados.
 * Se recibieron correcciones del sprint 0 y se realizaron los cambios solicitados. Quedaron pendientes respuestas en cuanto a diagramas y organización por parte de los stakeholders (docentes) para correcciones más específicas.
 * En general, el sprint mostró progreso consistente y alineado con la hoja de ruta del proyecto.

## Sprint Retrospective
 * El equipo identificó que la comunicación interna y la coordinación entre desarrolladores funcionaron de manera efectiva, lo que agilizó la resolución de imprevistos. Sin embargo, se detectó que la falta de criterios de aceptación sólidos puede comprometer el resultado final en algunos casos.
 * En cuanto al manejo de ramas, se detectaron algunas irregularidades menores (por acostumbramiento de los desarrolladores al trabajar en otros repositorios con develop marcada como rama default), y se propuso colectivamente atender más conscientemente durante los merge.

---

## Tareas asignadas y realizadas
- Creación de milestone e issues (Diván).
- Registro del sprint 1 en wiki (Diván).
- Creación de planilla de historia de usuario.
- Registro de dailies y gestión de github (Grupal, cada cual su aporte).
- Desarrollo de las pantallas de frontend (Romero, Galiño & Diván).
- Desarrollo de CRUD de usuario y conexión de backend con mysql (Diván, Bruvera & Natale).
- Registro de scripts necesarios (Diván).
- Correcciones a los documentos presentados en el sprint 0 (Romero, Diván & Bruvera).

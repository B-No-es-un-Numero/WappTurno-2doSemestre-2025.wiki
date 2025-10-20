Sprint #2

# Sprint 2
📅 **Fecha:** 01/10/2025 - Sprint planning
👥 **Participantes:** Equipo completo
🕒 **Duración:** 30 minutos

---

## Temas tratados  
- Temas tratados
  - Recepción de los requerimientos específicos del módulo Fullstack.
  - División de tareas, tanto de frontend como de backend.
  - Clarificación de cantidad de pantallas para frontend.
  - Recepción de correcciones a sprint 1 (03/10/2025).

- Herramientas utilizadas:
  - **GitHub** → repositorio y kanban del proyecto
  - **Google meet** → reunión virtual
  - **Whatsapp** -> emulación de daily meetings
  - **Google docs** -> Backlog

---

## Acuerdos  
- Algunos integrantes decidieron cambiar de rol (pasar de backend a frontend y viceversa), otros tomaron tareas de ambos o se abocaron más fuertemente a uno, según preferencia.
- Se optó por aplicar INVESY y SMART en las US, optimizándolas.
- Se acordó mantener commits con contenido y pie optativos, siendo obligatorio mantener en el encabezado la acción (feat, fix, refactor, docs...), luego número de issue/task, luego breve descripción.

---

## Historias de usuario (sprint backlog):
[Documento](https://docs.google.com/spreadsheets/d/1-LDxfTTfdwKR-7SeenErJgCyiU7HL8lH/edit?gid=38303023#gid=38303023)

## Despliegue de frontend:
[Sitio web](https://b-no-es-un-numero.github.io/WappTurno-2doSemestre-2025/frontend/index.html)

Credenciales hardcoded para iniciar sesión:
Email: turno@admin.com
Contraseña: T12345


---

## Registros de dailies de la sprint:
- 03/10/2025  _Bruvera, Melina_ . DOCUMENTACIÓN: Gestión de tareas, backlog y kanban.
_Diván, Guillermo_ . BACKEND: Actualización de DER, Modelo Relacional y Diagrama de Clases al estado actual (entrega MVP). Generación de Script de creación de base de datos e inserción de Medical_consultations (tomado como enum, representan qué tipo de práctica se da en el turno, ej: atención de urgencia, consulta ambulatoria, radiografía, laboratorio, etc). División en carpetas "Models", "Services", "DAO" y "Presentation". Creación del .env template. DOCUMENTACIÓN: Actualización de wiki, backlog y kanban.

- 05/10/2025 _Diván, Guillermo_ . DOCUMENTACIÓN: Modificación de IEE830 para incluir detalles de Sprint 1 y 2. Modificación de Readme para incluir consideraciones del backend. Actualización de backlog (excel). 

- 06/10/2025 _Diván, Guillermo_ . BACKEND: Modificación del menú y otras clases para recibir nuevos atributos para doctor.  Creación de clases Doctor y Availability (disponibilidad), necesarias para solicitar turno posteriormente. Creación de enums Days y Timeframe, para volver más estandarizado el proceso de selección de disponibilidad. Creación de método "add availability" en el service y dao correspondiente a Availability. Modificación de método "register"(service y dao de User). <br/>
_Bruvera, Melina_ . FRONTEND: Despliegue del sitio [aquí](https://b-no-es-un-numero.github.io/WappTurno-2doSemestre-2025/frontend/index.html)

- 07/10/2025 _Diván, Guillermo_ . BACKEND: Creación de métodos de lectura, edición y eliminación de Disponibilidad para el doctor. _Romero, Joaquín_ . BACKEND: Creación clase Appointment con sus respectivos atributos y métodos.

- 8/10/2025 _Romero, Joaquín_ . BACKEND: Creación de métodos CRUD para Appointment y división de las capas de service y DAO. Continuación de lo hecho hasta el momento agregando validaciones.

- 09/10/2025 _Diván, Guillermo_ . BACKEND: Ajustes menores a Turno (entidad, service y DAO). Creación de métodos "Get_appointment_by_id" (privado) y "get_all_appointments_by_user_id" (público). _Galiño_Alvaro_ . FRONTEND: Se completaron las tareas de Comunicación, creando y validando el formulario de contacto con JavaScript para asegurar campos obligatorios y formato de email. Se configuró exitosamente el envío de mensajes a la casilla del grupo usando el servicio FormSubmit.co, verificando la recepción de correos con mensajes de confirmación.

- 10/10/2025 _Diván, Guillermo_ . BACKEND: Finalización de validaciones de turnos con 'Availability' del doctor y corrección de query para evitar solapar con otros turnos. Refactor al Menú (división en Menu.py para register/login y luego redirección a Patient_menu.py, Doctor_menu.py, Admin_menu.py según corresponda, con Base_user_menu.py para incluir las opciones disponibles para todos los roles).<br>
_Natale, Gabriel_. FRONTEND: FR-006 Se diseñó e incorporó el favicon al proyecto con el objetivo de reforzar la identidad visual de la marca y mantener coherencia en la presentación del sitio en navegadores y pestañas. El sitio ahora presenta un favicon visible y funcional en todas sus páginas, mejorando la identidad visual y la coherencia de la interfaz del proyecto. FR-008 Se implementó el formulario de registro de usuario con campos obligatorios y validaciones tanto en HTML5 como en JavaScript, garantizando la correcta recolección de datos y una experiencia visual limpia mediante Bootstrap. Inclusión del atributo method="get" en la etiqueta "form" para visualizar los datos de registro en la URL. _Romero, Joaquín_ . BACKEND: Finalización de métodos para apointment, service y dao. Modificación del menú para dejarlo funcional. 

- 11/10/2025 _Diván, Guillermo_ . BACKEND: Refactor y bugfixing a métodos 'Appointment' desde los diversos menúes, corrigiendo consultas sql y volviendo más legible en consola. DOCUMENTACIÓN: Grabación y edición del video de Review (backend).
_Galiño_Alvaro_ . FRONTEND: Se completó la auditoría Lighthouse en todas las páginas del proyecto, logrando un estándar de 100% en SEO y ≥90% en Accesibilidad. Se corrigieron los problemas de contraste de color (estandarizando a text-body), se implementaron las meta-descripciones y se aseguraron los enlaces rastreables para la indexación. 

- 12/10/2025 Actualización de DER, Diagrama de clases, Diagrama de casos de uso y Modelo relacional. Actualización de DER y Diagrama de clases.<br/>
_Bruvera, Melina_ . DOCUMENTACIÓN: Grabación del video de Review (frontend).<br/>
_Natale, Gabriel_. FRONTEND: FR-009 Se realizó una revisión de calidad del código HTML mediante los validadores de W3C, corrigiendo errores de estructura y atributos no válidos para asegurar la compatibilidad y accesibilidad del sitio. Se garantiza el cumplimiento de buenas prácticas de accesibilidad y compatibilidad entre navegadores. 

- 13/10/2025 _Bruvera, Melina_ . Desarrollo de la pantalla QUIENES SOMOS. Modificaciones en varios archivos de la aplicación para mejorar la experiencia de usuario y la calidad del código. <br/>
_Diván, Guillermo_ . DOCUMENTACIÓN: Edición del video de Review (frontend). Actualización de Wiki, Readme, Backlog y IEEE830. Entrega final.
---

## Sprint Review
Durante este sprint se consolidó la estructura del proyecto y se completaron las funcionalidades principales de backend y frontend. En backend se implementaron las entidades y servicios vinculados a disponibilidad médica y turnos, junto con validaciones y refactors que mejoraron la organización del código (DAO, clara separación por roles, corrección de queries, así como la estructura de carpetas). En frontend se desplegó el sitio y se completaron las pantallas pendientes, aplicando los ajustes derivados de las correcciones del sprint anterior.

Se actualizaron diagramas, backlog, wiki y documentación general (IEEE830, README), además de registrarse los avances en video. Los objetivos definidos se cumplieron en su totalidad, mostrando un incremento funcional claro y alineado con el roadmap.

Módulo Fullstack:<br/>
 - [ABP](https://docs.google.com/document/d/14IV-gX9AMLx8Jbk3T82Mj5DTBeqaFAYV) 
 - [Poster](https://www.canva.com/design/DAG10ed_jRY/b_qxnKUpJ9tRwM-ZmCFp5Q/view?utm_content=DAG10ed_jRY&utm_campaign=designshare&utm_medium=link2&utm_source=uniquelinks&utlId=hb92ca825e8)<br/>
 - [Video review Frontend, técnica](https://drive.google.com/file/d/1-7Z6v019xwAxUi75q0kwfFWe0BMjY9te/view?usp=sharing)
 - [Video review Backend, técnica](https://drive.google.com/file/d/1bJ_KxxLDn-xFhy9kEuqof2VNY4IHjrGv/view?usp=sharing)

Proyecto I:<br/>
 - [ABP](https://docs.google.com/document/d/13a6d48HwrbjjGVC995F111JGh8u15Mqn) 
 - [Poster](https://www.canva.com/design/DAG106Ecp2Y/7t3h1UNvKga_nYifrMShKA/view?utm_content=DAG106Ecp2Y&utm_campaign=designshare&utm_medium=link2&utm_source=uniquelinks&utlId=h461709d147)
 - [Video review Frontend](https://drive.google.com/file/d/1HcNuShix0kMNh4s_k2GI36R3vpEQn_G6/view?usp=sharing)
 - [Video review Backend](https://drive.google.com/file/d/1hcPmNB0fTHZ1irTvmRkRc6RARHiQQKY6/view?usp=sharing)


## Sprint Retrospective
El cambio de roles permitió una distribución más equilibrada de tareas y una mejor comprensión del sistema en su conjunto. El equipo destacó la efectividad del patrón DAO y la aplicación de INVEST y SMART, que aportaron mayor claridad y trazabilidad a las historias de usuario.

Como puntos de mejora, se acordó reforzar la validación temprana de requerimientos y mantener un control más uniforme de los commits. El sprint evidenció un avance en la madurez técnica y organizativa del equipo, consolidando bases sólidas para las próximas iteraciones.



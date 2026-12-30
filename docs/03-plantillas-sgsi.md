# Plantillas del SGSI

Un modelo por documento, de contexto y alcance a requisitos legales.

[← Volver al README](../README.md) · [Cómo se trabaja](01-como-se-trabaja.md) · [Orden y documentos](02-orden-y-documentos.md) · [Plantillas del SGSI](03-plantillas-sgsi.md) · [Comprobar y mejorar](04-comprobar-y-mejorar.md) · [Contarlo y cerrarlo](05-contarlo-y-cerrarlo.md) · [Extras](06-extras.md)

---

## 9. Contexto y partes interesadas (cl. 4.1 y 4.2)

| **Asunto**                                                          | **Interno o externo** | **Por qué afecta a la seguridad**                 | **Qué se hace**                                          |
|---------------------------------------------------------------------|-----------------------|---------------------------------------------------|----------------------------------------------------------|
|                                                                     |                       |                                                   |                                                          |
| *Ejemplo ficticio: El programa de matrículas lo lleva un proveedor* | *Externo*             | *Si falla, no se puede cobrar ni pasar lista*     | *Revisar el contrato y guardar una copia propia semanal* |
| *Ejemplo ficticio: Los profesores cambian cada curso*               | *Interno*             | *Quedan cuentas abiertas de gente que ya no está* | *Lista de altas y bajas en septiembre y junio*           |

Para no dejarse nada, conviene repasar seis temas: política y leyes, economía, sociedad, tecnología, entorno físico y competencia; y después debilidades, amenazas, fortalezas y oportunidades. Incluir también si el cambio climático es relevante, que la norma lo pide desde la enmienda de 2024.

| **Parte interesada**                            | **Qué espera**                                   | **¿Se atiende en el SGSI?** | **Dónde**                                             |
|-------------------------------------------------|--------------------------------------------------|-----------------------------|-------------------------------------------------------|
| Clientes                                        |                                                  |                             |                                                       |
| Plantilla y colaboradores                       |                                                  |                             |                                                       |
| Proveedores                                     |                                                  |                             |                                                       |
| Autoridades                                     |                                                  |                             |                                                       |
| Dirección y socios                              |                                                  |                             |                                                       |
| *Ejemplo ficticio: Familias de alumnos menores* | *Que no se difundan fotos ni datos de sus hijos* | *Sí*                        | *Registro de tratamientos y norma de uso de imágenes* |

## 10. Alcance (cl. 4.3)

El SGSI de \[ORGANIZACIÓN\] cubre \[servicios y procesos\], que se prestan desde \[centros de trabajo\] con \[sistemas y plataformas\] y con el apoyo de \[proveedores\].

| **Campo**                                 | **Contenido** |
|-------------------------------------------|---------------|
| Servicios y procesos incluidos            |               |
| Centros de trabajo                        |               |
| Sistemas y redes                          |               |
| Personas                                  |               |
| Dependencias de terceros (quién hace qué) |               |
| Lo que queda fuera y por qué              |               |
| Firma y fecha                             |               |

Comprobación: ¿lo que se deja fuera afecta a lo que está dentro? Si la respuesta es sí, hay que incluirlo o explicar cómo se controla.

| **Texto de ejemplo**                                                                                                                                                                                                                      |
|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| *Ejemplo ficticio: Matrícula, clases y evaluación de alumnos en la sede única de Empresa Ejemplo, S.L., incluida la aplicación de matrículas contratada. Fuera: la cafetería del edificio, que es de otra empresa y tiene su propia red.* |

## 11. Política de seguridad (cl. 5.2)

Una página. Lleva reglas y compromisos, no el estado de los sistemas ni los problemas pendientes.

> 1\. Para qué sirve esta política y a quién se aplica: \[alcance y destinatarios\].
>
> 2\. La dirección de \[ORGANIZACIÓN\] pone los medios para proteger la información propia y la que le confían.
>
> 3\. Los riesgos se analizan al menos una vez al año y cuando haya cambios importantes.
>
> 4\. Se cumplen la ley, los contratos y las normas internas.
>
> 5\. Cada persona tiene solo los accesos que necesita y los usa de forma personal.
>
> 6\. Cualquier incidente o sospecha se avisa a \[canal\] en cuanto se detecta.
>
> 7\. Los objetivos se fijan cada año y se revisan. Lo que falla se corrige y se deja escrito.
>
> 8\. No cumplir estas reglas puede tener consecuencias según el contrato y la ley.

| **Campo**             | **Contenido** |
|-----------------------|---------------|
| Aprobada por          |               |
| Cargo                 |               |
| Fecha                 |               |
| Firma                 |               |
| Próxima revisión      |               |
| Cómo se ha comunicado |               |

## 12. Políticas por temas (A.5.1)

Mejor pocas y que se lean. Cada una ocupa una página: a quién se aplica, reglas, excepciones, quién contesta dudas y fecha de revisión.

| **Tema**                           | **Qué hay que decidir**                                     | **Frase de partida**                                                                                              |
|------------------------------------|-------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------|
| Uso aceptable                      | Uso personal, programas, memorias USB, servicios en la nube | Se usan los equipos y servicios autorizados por \[cargo\]. Lo que no esté en la lista se pregunta antes.          |
| Acceso                             | Quién aprueba, cada cuánto se revisa, segundo factor        | Los permisos los aprueba \[cargo\] y se revisan cada \[periodo\]. Las cuentas son personales.                     |
| Contraseñas                        | Longitud, gestor, qué hacer si se filtra                    | Cada servicio lleva una contraseña distinta, guardada en \[gestor\].                                              |
| Clasificación                      | Cuántos niveles y cómo se marcan                            | La información es pública, interna o confidencial. Si no lleva marca, es interna.                                 |
| Cifrado                            | Qué se cifra, quién guarda las claves                       | Los portátiles y las copias que salen de la oficina van cifrados. Las claves las guarda \[cargo\] y hay suplente. |
| Trabajo a distancia                | Equipos, redes, documentos en papel                         | Se trabaja con equipos de \[ORGANIZACIÓN\] y la pantalla se bloquea al levantarse.                                |
| Copias                             | Qué, cuánto se guarda, cuándo se prueba                     | Se guarda una copia fuera del sitio principal y se prueba cada \[periodo\].                                       |
| Actualizaciones y vulnerabilidades | Plazos según gravedad, excepciones                          | Lo crítico se corrige en \[n\] días. Si no se puede, lo aprueba \[cargo\] con fecha de fin.                       |
| Desarrollo                         | Revisión, pruebas, datos de prueba                          | Nadie publica su propio cambio sin que lo mire otra persona. No se prueba con datos reales.                       |
| Proveedores                        | Qué se pide según la importancia                            | Antes de contratar se rellena el cuestionario y se decide qué cláusulas hacen falta.                              |
| Asistentes de IA                   | Herramientas y datos permitidos, revisión                   | Solo se usan \[herramientas\]. No se escriben datos personales ni claves, y una persona revisa el resultado.      |

| **Campo**                                        | **Contenido** |
|--------------------------------------------------|---------------|
| Excepción a una regla: qué regla y quién la pide |               |
| Motivo y riesgo que añade                        |               |
| Qué se hace mientras                             |               |
| Hasta cuándo                                     |               |
| Quién la aprueba                                 |               |

## 13. Funciones y responsabilidades (cl. 5.3)

R: lo hace. A: responde de ello. C: se le consulta. I: se le informa. En cada fila hay una sola A.

| **Actividad**                                   | **Dirección** | **Resp. SGSI** | **Resp. técnico** | **Plantilla** |
|-------------------------------------------------|---------------|----------------|-------------------|---------------|
| Aprobar política, alcance y presupuesto         | A             | R              | C                 | I             |
| Mantener riesgos y declaración de aplicabilidad | A             | R              | C                 | I             |
| Configurar y mantener los controles técnicos    | I             | C              | A/R               | I             |
| Altas, cambios y bajas de accesos               | I             | A              | R                 | I             |
| Avisar de incidentes                            | I             | A              | R                 | R             |
| Auditoría interna                               | A             | C              | C                 | I             |
| Aceptar riesgos altos                           | A/R           | C              | C                 | I             |

La auditoría interna la hace alguien que no audite su propio trabajo.

### Nombramiento del responsable del SGSI

| **Campo**                                   | **Contenido** |
|---------------------------------------------|---------------|
| Persona                                     |               |
| Funciones que asume                         |               |
| Autoridad (qué puede decidir sin preguntar) |               |
| A quién informa y cada cuánto               |               |
| Suplente                                    |               |
| Fecha y firmas                              |               |

## 14. Método de riesgos (cl. 6.1)

Riesgo = probabilidad × impacto. El impacto es el más alto de los que salgan al mirar cinco dimensiones: confidencialidad, integridad, trazabilidad, autenticidad y disponibilidad. Las dimensiones vienen de MAGERIT v3.

| **Valor** | **Probabilidad**                      | **Impacto**                                                      |
|-----------|---------------------------------------|------------------------------------------------------------------|
| 1         | Muy rara: no se espera en varios años | Molestia sin efecto en el servicio                               |
| 2         | Rara: una vez cada uno o dos años     | Efecto pequeño, se arregla en el día                             |
| 3         | Posible: una vez al año               | Servicio parado unas horas o datos internos expuestos            |
| 4         | Probable: varias veces al año         | Daño serio a clientes, sanción posible o parada de más de un día |
| 5         | Casi segura: cada mes o más           | Daño grave o irreversible, o peligro para la continuidad         |

| **Puntuación** | **Nivel** | **Qué se hace**                                                     |
|----------------|-----------|---------------------------------------------------------------------|
| 1 a 4          | Bajo      | Se acepta y se revisa una vez al año                                |
| 5 a 9          | Medio     | Se trata si el coste es razonable; si no, se acepta con motivo      |
| 10 a 14        | Alto      | Se trata con plazo                                                  |
| 15 a 25        | Crítico   | Se trata lo primero. Solo la dirección puede aceptarlo, por escrito |

Los cortes son una propuesta. Cada organización fija los suyos y la dirección los aprueba antes de puntuar.

> 1\. Partir del inventario y agrupar los activos que comparten riesgos.
>
> 2\. Escribir el escenario: qué puede pasar, por qué y a qué afecta.
>
> 3\. Puntuar con lo que hay hoy, no con lo que se piensa poner.
>
> 4\. Decidir: reducir, evitar, compartir o aceptar.
>
> 5\. Elegir controles y compararlos con el Anexo A, por si falta alguno.
>
> 6\. Volver a puntuar con los controles ya funcionando. Hasta entonces, el riesgo residual es una previsión.
>
> 7\. Pedir a cada dueño del riesgo que apruebe el plan y lo que queda.

Los riesgos, el inventario y los 93 controles se rellenan en la hoja de seguimiento.

## 15. Plan de tratamiento (cl. 6.1.3)

| **Riesgo**                                                                             | **Medida**                                     | **Control**      | **Responsable** | **Coste**     | **Plazo** | **Cómo se comprueba**                       |
|----------------------------------------------------------------------------------------|------------------------------------------------|------------------|-----------------|---------------|-----------|---------------------------------------------|
|                                                                                        |                                                |                  |                 |               |           |                                             |
| *Ejemplo ficticio: Un aula se queda sin material si se rompe el portátil del profesor* | *Material en la nube y un portátil de reserva* | *A.8.13, A.8.14* | *Coordinación*  | *0 € + 450 €* | *Marzo*   | *Dar una clase de prueba con el de reserva* |

| **Campo**                     | **Contenido** |
|-------------------------------|---------------|
| Aceptación del riesgo: código |               |
| Motivo para aceptarlo         |               |
| Hasta cuándo vale             |               |
| Dueño del riesgo y firma      |               |

## 16. Objetivos y cambios (cl. 6.2 y 6.3)

| **Objetivo**                                                | **Medida**                      | **Valor hoy** | **Meta** | **Fecha** | **Responsable** | **Recursos**    |
|-------------------------------------------------------------|---------------------------------|---------------|----------|-----------|-----------------|-----------------|
|                                                             |                                 |               |          |           |                 |                 |
| *Ejemplo ficticio: Que nadie comparta cuenta en secretaría* | *Cuentas personales / personas* | *2 de 5*      | *5 de 5* | *30/04*   | *Coordinación*  | *Media jornada* |

Cambio en el SGSI: qué cambia, para qué, qué puede salir mal, quién lo hace, con qué medios y cuándo se comprueba.

## 17. Personas: competencia, concienciación y comunicación (cl. 7.2 a 7.4)

| **Función**                    | **Qué tiene que saber**                            | **Qué sabe ya (y prueba)**   | **Qué falta** | **Cómo y cuándo se cubre** |
|--------------------------------|----------------------------------------------------|------------------------------|---------------|----------------------------|
| Resp. SGSI                     |                                                    |                              |               |                            |
| Resp. técnico                  |                                                    |                              |               |                            |
| *Ejemplo ficticio: Secretaría* | *Reconocer un correo falso y saber a quién avisar* | *Curso de 2025, certificado* | *Práctica*    | *Simulacro en febrero*     |

| **Trimestre** | **Tema**                                     | **Formato**                | **Prueba**             |
|---------------|----------------------------------------------|----------------------------|------------------------|
| 1             | Contraseñas, segundo factor y correos falsos | Charla corta con preguntas | Asistencia y resultado |
| 2             | Datos personales en el trabajo diario        | Caso práctico              | Asistencia             |
| 3             | Cómo avisar de un incidente                  | Simulacro                  | Tiempo hasta el aviso  |
| 4             | Repaso de lo que falló en el año             | Reunión                    | Acta                   |

| **Qué se comunica**                            | **Cuándo**           | **A quién**           | **Quién**    | **Canal**         |
|------------------------------------------------|----------------------|-----------------------|--------------|-------------------|
| Política y cambios                             | Al aprobarla         | Plantilla             | Dirección    |                   |
| Incidente con datos personales                 | Según el plazo legal | Autoridad y afectados | Dirección    | Sede electrónica  |
| Requisitos de seguridad                        | Antes de contratar   | Proveedores           | Compras      | Contrato          |
| *Ejemplo ficticio: Cierre del aula por avería* | *El mismo día*       | *Alumnos y familias*  | *Secretaría* | *Correo y cartel* |

## 18. Operación y proveedores (cl. 8.1, A.5.19 a A.5.23 y A.8)

| **Procedimiento**        | **Qué tiene que responder**                                              |
|--------------------------|--------------------------------------------------------------------------|
| Altas y bajas de accesos | Quién lo pide, quién lo aprueba, en cuánto tiempo y dónde queda apuntado |
| Cambios en sistemas      | Qué se cambia, quién lo prueba y cómo se vuelve atrás                    |
| Actualizaciones          | Cada cuánto se revisan y qué plazo hay según la gravedad                 |
| Copias                   | Qué se copia, cada cuánto, dónde y quién comprueba que se recupera       |
| Registros de actividad   | Qué se guarda, cuánto tiempo y quién lo mira                             |
| Trabajo a distancia      | Con qué equipos, desde dónde y qué no se puede hacer                     |

Preguntas para un proveedor antes de contratar:

- ¿Qué datos va a ver o guardar y en qué país?

- ¿Hace falta contrato de encargado de tratamiento (art. 28 RGPD)? ¿Está firmado?

- ¿Tiene alguna certificación vigente y cubre el servicio que se contrata?

- ¿Cómo y en cuánto tiempo avisa de un incidente?

- ¿Qué pasa con los datos al terminar? ¿Se pueden sacar en un formato abierto?

- ¿Quién se queda sin servicio si cierra mañana?

## 19. Copias y continuidad (A.8.13, A.5.29 y A.5.30)

| **Servicio**                                    | **Cuánto puede estar parado (RTO)** | **Cuántos datos se pueden perder (RPO)** | **Quién lo recupera**        | **Cómo se trabaja mientras** |
|-------------------------------------------------|-------------------------------------|------------------------------------------|------------------------------|------------------------------|
|                                                 |                                     |                                          |                              |                              |
| *Ejemplo ficticio: Lista de alumnos y horarios* | *1 día*                             | *1 día*                                  | *Proveedor de la aplicación* | *Listado en papel del lunes* |

### Acta de prueba de recuperación

| **Campo**                                                       | **Contenido** |
|-----------------------------------------------------------------|---------------|
| Fecha y lugar                                                   |               |
| Qué se recupera y de qué copia                                  |               |
| Dónde se restaura (nunca encima de lo que está en uso)          |               |
| Hora de inicio y de fin                                         |               |
| Fecha del último dato recuperado                                |               |
| Comprobaciones: abre, está completo, los permisos son correctos |               |
| ¿Cumple el tiempo fijado?                                       |               |
| Problemas y qué se cambia                                       |               |
| Quién la hizo y quién lo comprobó                               |               |

### Plan ante una parada

> 1\. Quién decide que hay que activar el plan y cómo se le localiza.
>
> 2\. Lista de contactos, guardada también fuera de los sistemas.
>
> 3\. Orden en que se recuperan los servicios.
>
> 4\. Qué se dice a clientes y quién lo dice.
>
> 5\. Cuándo se vuelve a la normalidad y qué se revisa después.

## 20. Incidentes (A.5.24 a A.5.28)

> 1\. Detectar y avisar: cualquiera avisa a \[canal\], sin esperar a estar seguro.
>
> 2\. Valorar: qué ha pasado, a qué afecta y si hay datos personales.
>
> 3\. Contener: cortar el daño sin destruir pruebas.
>
> 4\. Notificar si toca.
>
> 5\. Arreglar y recuperar.
>
> 6\. Revisar en frío: qué falló y qué se cambia.

| **Campo**                                         | **Contenido** |
|---------------------------------------------------|---------------|
| Código, fecha y hora en que se detecta            |               |
| Quién avisa                                       |               |
| Qué ha pasado                                     |               |
| Sistemas y datos afectados                        |               |
| Gravedad                                          |               |
| Qué se hizo, con hora                             |               |
| ¿Hay datos personales? ¿Riesgo para las personas? |               |
| Notificaciones: a quién, cuándo y referencia      |               |
| Causa                                             |               |
| Cambios para que no se repita                     |               |

| **Obligación**                                            | **Plazo**                                                              | **Comprobación**                                |
|-----------------------------------------------------------|------------------------------------------------------------------------|-------------------------------------------------|
| Brecha de datos personales, a la autoridad (art. 33 RGPD) | 72 horas desde que se conoce, salvo que sea improbable que haya riesgo | ¿Está apuntada aunque no se notifique?          |
| Brecha con alto riesgo, a los afectados (art. 34 RGPD)    | Sin dilación indebida                                                  | ¿El texto se entiende?                          |
| Incidente significativo, si aplica NIS2 (art. 23)         | Alerta en 24 horas, notificación en 72 e informe final en un mes       | ¿A qué autoridad? Mirar la ley española vigente |
| Contratos con clientes                                    | \[lo que diga cada contrato\]                                          |                                                 |

## 21. Protección de datos

Registro de actividades de tratamiento (art. 30 RGPD). Una ficha por tratamiento.

| **Campo**                                 | **Contenido** |
|-------------------------------------------|---------------|
| Tratamiento y finalidad                   |               |
| Responsable y contacto                    |               |
| Delegado de protección de datos, si hay   |               |
| Base legal                                |               |
| De quién son los datos                    |               |
| Qué datos (¿hay categorías especiales?)   |               |
| A quién se comunican y qué encargados hay |               |
| Transferencias fuera del EEE              |               |
| Plazo de borrado                          |               |
| Medidas de seguridad                      |               |

¿Hace falta una evaluación de impacto (art. 35)? Mirarlo con la lista de la autoridad. Son señales de que sí: datos especiales a gran escala, seguimiento sistemático de personas, decisiones automáticas, menores o colectivos vulnerables, y tecnología nueva. Si se dan dos o más, lo normal es hacerla.

## 22. Requisitos legales

| **Norma**         | **Pregunta para saber si aplica**                                                                                 | **¿Aplica?** | **Qué obliga a hacer** | **Quién lo revisa** |
|-------------------|-------------------------------------------------------------------------------------------------------------------|--------------|------------------------|---------------------|
| RGPD y LOPDGDD    | ¿Se tratan datos de personas?                                                                                     |              |                        |                     |
| NIS2              | ¿El sector está en los anexos y el tamaño llega a mediana empresa? ¿Algún cliente obligado lo exige por contrato? |              |                        |                     |
| ENS (RD 311/2022) | ¿Se presta servicio a una administración pública?                                                                 |              |                        |                     |
| LSSI-CE           | ¿Hay web o venta por internet?                                                                                    |              |                        |                     |
| Laboral           | ¿Se controla a la plantilla con cámaras, ubicación o registros?                                                   |              |                        |                     |
| Contratos         | ¿Qué seguridad piden los clientes?                                                                                |              |                        |                     |

### Textos de una web

- Aviso legal: quién está detrás, datos registrales y contacto.

- Privacidad: quién trata los datos, para qué, base legal, plazos, destinatarios y derechos.

- Cookies: rechazar tiene que costar lo mismo que aceptar, y nada que no sea técnico se carga antes de elegir.

- Formularios: información básica al lado del botón y casillas sin marcar.

---

[← Volver al README](../README.md)

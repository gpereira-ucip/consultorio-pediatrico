# Consultorio Pediátrico — 100 mejoras

Lista de trabajo de la tarea diaria. Se resuelven **en orden**, **un solo ítem por corrida** (pedido de Gonzalo, 11/11/2026: el uso se reparte entre seis apps).
Estados: `[ ]` pendiente · `[x]` hecho (con versión y fecha) · `[~]` en curso (anotar qué falta) · `[!]` bloqueado (anotar por qué: falta fuente oficial, necesita decisión de Gonzalo, etc.).
Todo contenido clínico nuevo va con fuente oficial (SAP, MSAL, Garrahan, OMS) y queda en «Pendiente de revisión médica» de PROYECTO.md.

## A. Velocidad y flujo de trabajo
1. [x] (v1.4.1, 09/11) Arreglar el desborde horizontal en celular (≈390 px): selector Consulta/Control/Alta y barra inferior.
2. [x] (v1.4.2, 09/11) Atajos de teclado: Alt+1…6 para pestañas, Ctrl+K buscar cuadro, Esc cerrar ventanas; ayuda de atajos con «?».
3. [x] (v1.4.3, 09/11) Buscador rápido de intercurrencias: escribir «otitis» y elegir, en lugar de la lista larga.
4. [x] (v1.4.4, 09/11) Cuadros más usados primero en el selector (contador local, sin datos de pacientes).
5. [x] (v1.4.5, 09/11) Copias parciales: «Copiar solo examen físico», «Copiar solo plan/conducta», «Copiar solo antropometría».
6. [x] (v1.4.6, 09/11) Formato del texto desde la barra inferior: con títulos / texto corrido / con viñetas.
7. [x] (v1.4.7, 09/11) Deshacer «Nuevo paciente» durante 30 segundos.
8. [!] Recuperar el borrador si se cierra la pestaña sin querer (solo en la sesión, sin nombre ni DNI). Necesita OK de Gonzalo, porque guarda datos clínicos de forma temporal.
9. [x] (v1.4.8, 09/11) Edad corregida para prematuros (hasta los 2 años), aplicada a hitos y percentilos, con aviso en el texto.
10. [x] (v1.4.9, 09/11) Validación de datos: avisar valores imposibles o improbables (peso, talla, T°, FC, FR, SatO₂) para la edad.
11. [x] (v1.7.1, 08/12) Signos vitales con rango normal por edad: FC (despierto) y FR de PALS 2020 (AHA). Gonzalo no eligió referencia; se usó PALS por ser verificable, se cambia si prefiere la del Garrahan. Los campos se marcan en color y aparece un cuadro con el rango.
12. [x] (v1.7.1, 08/12) Frase de signos vitales: botón «＋ agregar» que suma «taquicardia / bradicardia / taquipnea / bradipnea para la edad (FC/FR …)» a datos positivos; a propósito no se agrega sola (la fiebre y el llanto elevan los valores).
13. [x] (v1.4.10, 09/11) Modo compacto para pantallas chicas o ventana partida al lado del sistema de turnos.
14. [x] (v1.4.11, 09/11) Tamaño de letra ajustable (A−/A+) guardado en Ajustes.
15. [x] (v1.4.12, 09/11) Pantalla de inicio rápida: tres botones grandes (Control · Intercurrencia · Apto) al abrir la app.

## B. Control de salud
16. [x] (v1.4.13, 09/11) Impresión diagnóstica automática y editable («Niño sano. Crecimiento y desarrollo acordes a edad»).
17. [x] (v1.4.14, 09/11) Alertas de crecimiento en pantalla y frase sugerida: Pc <3 o >97, cruce de 2 líneas, IMC con sobrepeso u obesidad (OMS).
18. [x] (v1.4.15, 09/11) Recién nacido: % de descenso de peso respecto del nacimiento y alerta si no recuperó el peso a los 10-15 días.
19. [x] (v1.4.16, 09/11) Chips rápidos de alimentación por edad (tomas, volumen, semisólidos, agua, jugos, ultraprocesados).
20. [x] (v1.4.17, 09/11) Chips de sueño, esfínteres, pantallas y lectura según la edad.
21. [x] (v1.4.18, 09/11) Pesquisas por edad del MSAL 2018 (OEA, reflejo rojo, caderas, anemia, visión, audición, PA desde los 3 años, lípidos) con estado hecho/pendiente.
22. [!] M-CHAT-R/F a los 18-24 meses con puntaje y conducta (verificar condiciones de uso de la versión en español). Bloqueado 09/11: el M-CHAT-R/F (© Robins, Fein y Barton) no es de código abierto; su documento oficial (mchatscreen.com, rev. marzo 2025) pide permiso a Diana L. Robins para cualquier uso electrónico o en software (un consultorio puede cargar las preguntas en su propia HC, pero no distribuirlas). Necesita que Gonzalo decida si pide el permiso (y qué traducción oficial al español usar).
23. [!] (parcial v1.4.19, 09/11) Pesquisa de depresión puerperal (Escala de Edimburgo) en los controles del primer año. Hecho: campo de puntaje total 0-30 que sale en el texto sin interpretación. Falta: los 10 ítems y el punto de corte, que requieren la versión oficial en español validada (no la encontré en MSAL/SAP, segunda búsqueda 09/11 tarde sin resultado; si Gonzalo usa una, que la pase y se completa).
24. [x] (v1.4.20, 09/11) Salud bucal por edad: flúor, primera consulta odontológica, riesgo de caries.
25. [x] (v1.4.21, 09/11) Prevención de lesiones por edad ampliada con la SAP, como chips.
26. [x] (v1.4.22, 09/11) Adolescencia: guía HEEADSSS con chips (lo confidencial no se guarda).
27. [x] (v1.4.23 y v1.5.9, 20/11) Tanner con selector visual y edad esperable de cada estadio. v1.5.9: edad media de inicio (mamas 10,8 años, 8,3-13,3; testículos 11,8 años, 8,9-14,7; menarca 12,5 ± 2,2) según SAP 2013 p. 110, y autoevaluación con dibujos esquemáticos para el paciente que prefiere no ser revisado (pedido de Gonzalo). ⚕
28. [x] (v1.4.24, 09/11) Plantilla de seguimiento del prematuro (ROP, OEA, edad corregida, suplementos, vacunas).
29. [x] (v1.4.25, 10/11) Plantilla de control en síndrome de Down (guía SAP) con estudios por edad. Fuente: Kaminker y Armando, Arch Argent Pediatr 2008 (SAP). Sin curvas de SD (ítem 54).
30. [x] (v1.4.26, 10/11) Certificado de salud escolar / libreta de salud listo para copiar (en Apto físico). Cada jurisdicción tiene su formulario: el texto es para transcribir.

## C. Intercurrencias
31. [x] (v1.4.27, 10/11) Nuevos cuadros (1): dermatitis atópica, cólicos del lactante, reflujo, prúrigo/picaduras.
32. [x] (v1.4.28, 10/11) Nuevos cuadros (2): sinusitis, adenitis, epistaxis, cuerpo extraño (nariz/oído), intoxicaciones (teléfonos del MSAL: Posadas, Gutiérrez, Sor María Ludovica).
33. [!] (parcial v1.4.29, 10/11) Nuevos cuadros (3): pediculosis, molusco, tiña, vulvovaginitis, balanopostitis, sinequias. Hecho: pediculosis, molusco, tiña capitis, vulvovaginitis inespecífica y sinequias vulvares. Falta: balanopostitis y tiña corporis — no encontré guía SAP/MSAL/Garrahan con su tratamiento (solo fuentes extranjeras); si Gonzalo pasa la referencia que usa, se cargan.
34. [x] (v1.4.30, 10/11; v1.9.8, 19/12) Nuevos cuadros (4): crisis asmática, escarlatina, mononucleosis, coqueluche, convulsión febril (consulta posterior). v1.9.8 (19/12): convulsión febril cargada con banderas rojas, criterios de internación/derivación y pautas de alarma; fuente: Kohn Loncarica G y col. (Hospital Garrahan), Medicina Infantil 2011;18(3):285-290 (guía de emergencias, no consenso SAP).
35. [!] (parcial v1.4.31, 10/11) Nuevos cuadros (5): quemaduras, mordedura de perro, cojera/dolor de miembros, cefalea, síncope. Hecho: mordedura de perro y síncope. Falta: quemaduras (solo encontré primeros auxilios del Garrahan, sin manejo ambulatorio ni criterios de derivación), cojera/dolor de miembros y cefalea — sin guía SAP/MSAL/Garrahan; si Gonzalo pasa las referencias que usa, se cargan.
36. [x] (v1.4.32, 10/11) Fiebre: chips de máximo, días, horario y respuesta a antitérmicos.
37. [!] (v1.4.33, 10/11) Banderas rojas por cuadro, en pantalla (no en el texto), con fuente. v1.9.1 (12/12): parotiditis (MSAL e INEI-ANLIS Malbrán, 5/7/2024; es un documento de vigilancia de brotes: complicaciones, notificación y confirmación, sin tratamiento). v1.8.1 (11/12): parálisis facial periférica (Gómez y col., Arch Argent Pediatr 2026; estudio observacional, no guía). Búsqueda 11/12 sin guía accesible para escarlatina (MSAL 2023 no abre) ni gingivoestomatitis herpética. v1.7.5 (10/12): molusco contagioso (SAP, Comité de Dermatología 2019; Larralde y Angles). Búsqueda 10/12 sin guía SAP/MSAL accesible para parotiditis y escarlatina; pediculosis solo tiene el artículo SAP 2001, sin banderas. v1.7.4 (09/12): TEC leve (SAP 2026, Testa y col., conmoción cerebral en niños y adolescentes; es de contexto deportivo). v1.6.1 (07/12): dermatitis del pañal (SAP, Comité de Dermatología: diagnósticos diferenciales). v1.5.24 (03/12): urticaria (SAP, Comité Nacional de Alergia 2021). Hecho: tarjeta «🚩 Banderas rojas y derivación» (objeto `ALERTA`) cargada en 19 cuadros (bql, bronco, da, colico, rge, prurigo, sinus, adenitis, epist, ce, intox, coq, mono, mord, sincope, vv, sineq, tina). v1.5.12 (22/11): agregados NAC, OMA, faringitis, CVAS y rinofaringitis (SAP IRAB 2021; MSAL 2023). v1.5.13 (23/11): asma (alta y control, SAP 2021 vía ateneo Garrahan). v1.5.15 (26/11): laringitis e ITU (SAP 2022). v1.5.16 (27/11): dengue (MSAL 2024). v1.5.17 (27/11): SFSF (SAP 2017). v1.5.23 (02/12): escabiosis (SAP, Comité de Dermatología Pediátrica: sobreinfección, sarna costrosa, ivermectina, lactantes). v1.5.22 (01/12): celulitis (SAP 2014, consenso de piel y partes blandas, Parte 2). v1.5.21 (30/11): impétigo (SAP 2014, consenso de piel y partes blandas, Parte 1). v1.5.19 (28/11): constipación (SAP 2021, Tabla 3 y cuándo pedir estudios). v1.5.18 (27/11): varicela (MSAL, solo grupos de riesgo y complicaciones; sin criterios de internación porque no hay guía SAP/MSAL accesible). Corrida 08/12: GEA reintentada sin éxito (la Guía N.º 8 en bancos.salud.gob.ar y las páginas de la comunidad SAP no se pueden abrir desde el entorno; el artículo SAP 2022 de diarrea es una encuesta, no una guía). Bloqueado 13/12: GEA reintentada (la Guía N.º 8 sigue sin abrirse: bancos.salud.gob.ar corta y ministeriodesalud.cba.gov.ar da 403; la búsqueda solo trae guías de otros países); necesita que Gonzalo pase la referencia que usa o se habilite el acceso. Falta: cargar con fuente los demás cuadros originales (otitis externa, GEA, dolor abdominal, conjuntivitis, exantema, oxiuriasis, trauma, herida, tortícolis, muguet, escarlatina, pediculosis). Búsqueda 12/12 sin fuente SAP/MSAL/Garrahan para tortícolis, muguet y herida cortante (solo fuentes extranjeras). Búsqueda 07/12 sin guía SAP/MSAL/Garrahan accesible para conjuntivitis, otitis externa, dolor abdominal agudo, TEC leve, exantemas y oxiuriasis (esta última solo la Res. 898/2001, de 2001).
38. [!] (parcial; v1.9.12, 24/12: conjuntivitis, sospecha de uveítis y derivación a oftalmología, García Munitis y col., Arch Argent Pediatr 2016. Bloqueado 24/12 para el resto, tras varias búsquedas sin guía argentina accesible: CVAS y rinofaringitis (derivación), faringitis con test negativo, herpangina, gingivoestomatitis herpética, otitis externa, dolor abdominal/vómitos, exantema viral, escabiosis, oxiuriasis, traumatismo, herida, tortícolis, muguet, pediculosis, vulvovaginitis, mononucleosis y cólico. Si Gonzalo pasa las referencias que usa, se cargan.) (v1.4.33, 10/11; v1.9.3, 14/12; v1.9.4, 15/12; v1.9.5, 16/12; v1.9.6, 17/12; v1.9.9, 20/12; v1.9.10, 21/12; v1.9.11, 23/12) Criterios de derivación o internación por cuadro, en pantalla, con fuente. v1.9.11 (23/12): faringitis estreptocócica y escarlatina, cuándo ir a guardia (SAP, comunicado «Streptococcus pyogenes», 13/9/2018; dirigido a las familias, no es consenso). v1.9.10 (21/12): varicela (Neyro y col., Arch Argent Pediatr 2019;117(1):12-18, estudio retrospectivo de 3 hospitales: inmunocomprometidos, complicaciones que motivaron la internación en niños sanos y edades de mayor riesgo; es descriptivo, no una guía). Búsqueda 21/12 sin guía SAP/MSAL/Garrahan accesible para vulvovaginitis (solo estudios y una recomendación SAP de 2000 sin acceso al texto), sibilancias del lactante (solo la guía IRAB ya usada), faringitis/sinusitis (el algoritmo MSAL 2023 no aparece), conjuntivitis y oxiuriasis (solo fuentes extranjeras). v1.9.9 (20/12): gastroenteritis (Hospital Garrahan, «Hidratación endovenosa», MIP, año octavo, 2014: indicaciones de hidratación endovenosa, signos de shock y cuadro de la OPS; es material de formación del Garrahan, no consenso SAP/MSAL; la Guía N.º 8 del MSAL sigue sin abrirse desde el entorno, pero el Garrahan sí). Búsqueda 20/12 sin guía SAP/MSAL/Garrahan accesible para faringitis (derivación) y dolor abdominal agudo (solo fuentes extranjeras y un reporte de casos). Búsqueda 18/12 sin guía SAP/MSAL/Garrahan accesible para faringitis (solo una hoja SAP 2001 para familias y un caso clínico de 2014), mononucleosis (el artículo SAP 2011 es un caso, ya usado, sin criterios de derivación), escabiosis (el documento SAP de Dermatología ya está cargado y no trae derivación), varicela y conjuntivitis; esa corrida avanzó con el ítem 39. v1.9.6 (17/12): bronquiolitis (SAP, IRAB 2021, Arch Argent Pediatr 119(4):S171-S197: criterios de internación y de UCI, Tabla 2 de factores de riesgo, categorías de Tal con SatO2, seguimiento ambulatorio; se conservaron los cortes de Tal del MSAL). Búsqueda 17/12 sin guía SAP/MSAL accesible para herpangina y otitis externa; ms.gba.gov.ar no se puede abrir desde el entorno. v1.9.5 (16/12): tiña capitis (Russo y col., Arch Argent Pediatr 2024;122(6):e202310254, SAP: micológico antes de tratar, terbinafina vs. griseofulvina según agente, querión, derivar si hay dudas; es un reporte de casos, no una guía). Búsqueda 16/12: varicela sin criterios de internación SAP accesibles. v1.9.4 (15/12): reflujo del lactante (SAP 2021, Recomendaciones de reflujo gastroesofágico, Arch Argent Pediatr 119(6):S222, Tabla 2 y Figura 1: manejo escalonado y derivación al gastroenterólogo infantil; banderas ampliadas). Búsqueda 15/12: Toca 2015 (cólicos) no trae criterios de derivación, no se tocó cólico. v1.9.3 (14/12): coqueluche (MSAL, guía de vigilancia, prevención y control, dic. 2025: derivar según edad < 6 meses, dificultad respiratoria, apneas, cianosis, deshidratación, comorbilidades; contactos de alto riesgo). Búsqueda 14/12 sin criterios de internación SAP/MSAL accesibles para varicela. v1.5.17 (27/11): sumado SFSF. Hecho: misma tarjeta del ítem 37 (sección «Derivación / internación / interconsulta»), con datos en bql, bronco, da, sinus, adenitis, epist, ce, intox, mord, sincope y sineq. v1.5.12 (22/11): sumados NAC y OMA. Falta: el resto de los cuadros, con fuente.
39. [~] (v1.4.34, 10/11; v1.7.3, 08/12; v1.9.2, 13/12; v1.9.7, 18/12) Pautas de alarma específicas por cuadro, editables, que salen en la conducta. v1.9.7 (18/12): faringitis (membranas que sangran al despegarse, hinchazón dolorosa en el cuello) y parálisis facial periférica (ojo que no cierra, vesículas en la oreja, otros síntomas neurológicos, sin recuperación al mes), con las señales ya cargadas en sus banderas rojas. v1.7.3: CVAS, rinofaringitis, OMA, NAC, ITU, constipación, asma y síncope ahora traen pautas armadas solo con las señales ya cargadas (con fuente) en sus banderas rojas. v1.9.2 (13/12): síndrome febril sin foco, parotiditis y cuerpo extraño (nariz/oído), con las señales de sus banderas rojas (SAP 2017; MSAL/INEI 2024; Arch Argent Pediatr 2012). Hecho: campo editable (`iPA`) precargado con las pautas del cuadro, que sale en la conducta y se guarda en Mis plantillas; 25 cuadros ya traen pautas específicas. Falta: cargar con fuente las pautas de los cuadros que siguen diciendo solo «Se dan pautas de alarma» (faringitis, estreptococo, herpangina, trauma, tortícolis, PFP, escarlatina, conjuntivitis, otitis externa, GEH, etc.; sus banderas no traen signos para la familia; mientras tanto Gonzalo puede escribirlas y guardarlas como plantilla propia).
40. [x] (v1.4.35, 10/11) Dos diagnósticos en la misma consulta (ej. OMA + conjuntivitis): combinar cuadros.
41. [x] (v1.4.36, 10/11) Antecedentes con chips (asma, alergias, prematurez, cardiopatía, internaciones).
42. [x] (v1.4.37, 10/11) Alergia a penicilina tildada: ocultar o advertir los betalactámicos y sugerir la alternativa de la plantilla.
43. [x] (v1.4.38, 10/11) Peso ≥40 kg o adolescente: aviso de dosis de adulto y topes visibles.
44. [x] (v1.4.39, 11/11) Fecha de fin del tratamiento calculada («por 10 días, hasta el 19/11»).
45. [x] (v1.4.40, 11/11) Control evolutivo con chips (mejoró / igual / peor, afebril desde…, completa tratamiento).
46. [x] (v1.7.0, 07/12) Hidratación: plan A/B/C con volúmenes por peso. Hecho con la fuente argentina: MSAL, «Plan de abordaje integral de la enfermedad diarreica aguda», Guía para el equipo de salud n.º 8, 2015 (con SAP, SADI, SAIP y OPS): tabla de evaluación A/B/C y planes A, B y C en la tarjeta «Escalas clínicas» de Intercurrencia (se abre sola en Gastroenteritis y Dolor abdominal/vómitos). Botones «Copiar plan» y «Agregar el plan a la conducta».
47. [~] Presentaciones comerciales frecuentes en Argentina por fármaco y redondeo práctico a ml o gotas (revisión médica). No empezado: sin acceso web el 11/11 (ver ítem 46); además conviene que Gonzalo pase la lista de presentaciones que receta. Reintentar.
48. [x] (v1.4.41, 11/11) Revisar y unificar el estilo de todas las plantillas de intercurrencia (abreviaturas, tildes, orden).

## D. Crecimiento y percentilos
49. [x] (v1.4.42, 11/11) Peso para la talla (OMS, 0-5 años). Tablas LMS oficiales (repo «anthro» de la OMS); Pc y z en encabezado, texto, tabla, curva y alertas.
50. [x] (v1.4.43, 11/11) Velocidad de crecimiento (cm/año) a partir de las mediciones previas. Solo el cálculo (sin percentilos de velocidad: no hay tablas cargadas).
51. [x] (v1.4.44, 11/11) Percentilo de presión arterial (tablas AAP 2017) por edad, sexo y talla. Ubica PAS y PAD respecto de P50/P90/P95 (1-17 años); no clasifica estadios de hipertensión (falta verificar los criterios en la guía original).
52. [!] Tablas SAP (Lejarraga) 5-19 años como alternativa a OMS 2007 (solo con valores oficiales).
53. [!] Curvas de prematuros (Intergrowth-21st o Fenton), si se consiguen los datos oficiales con licencia de uso. Bloqueado 11/11: necesita decisión de Gonzalo — (a) cuál usar (Fenton 2013 o INTERGROWTH-21st posnatal de prematuros); (b) los datos existen en paquetes de terceros (p. ej. «gigs» para INTERGROWTH-21st), pero no pude confirmar la licencia de uso de las tablas originales (sin acceso web a los sitios oficiales el 11/11).
54. [~] Curvas para síndrome de Down (SAP), si se consiguen los datos oficiales. No empezado: sin acceso web a sap.org.ar el 11/11 (ver ítem 46). Reintentar; si la SAP no publica tablas numéricas (LMS o percentilos), pasar a [!].
55. [x] (v1.4.45, 11/11) Lector de mediciones previas más tolerante (pegar «12/3 7,2kg 66cm» o el texto de la HC).
56. [x] (v1.4.46, 11/11) Imagen única con las curvas en formato A4 para pegar o imprimir.
57. [x] (v1.4.47, 11/11) Blanco genético dibujado en la curva de talla.
58. [x] (v1.4.48, 11/11) Frase automática de crecimiento («crece en el canal del Pc 50, sin cruces de líneas»).

## E. Vacunas
59. [~] Esquemas atrasados: plan de recupero con intervalos mínimos (Lineamientos MSAL). No empezado: sin acceso web a las fuentes oficiales el 11/11 (red del entorno limitada; ver «Problemas conocidos» en PROYECTO.md). Reintentar. La v1.4.49 ya lista las dosis atrasadas según el carnet tildado, sin intervalos.
60. [~] Vacunas para grupos de riesgo como recordatorio (antigripal, neumococo, meningococo B, etc.). No empezado: sin acceso web a las fuentes oficiales el 11/11 (red del entorno limitada; ver «Problemas conocidos» en PROYECTO.md). Reintentar.
61. [x] (v1.7.1, 08/12) Dengue: casilla «Reside en un departamento priorizado para dengue» en Vacunas; según la edad: 15-39 años corresponde (estrategia focalizada MSAL, Qdenga 2 dosis separadas por 3 meses); 4-14 años indicación individual (ANMAT desde 4 años); < 4 años no corresponde. Fuente: argentina.gob.ar/node/490259 (21/01/2026).
62. [x] (v1.4.49, 11/11) Tildar dosis recibidas en la tabla y calcular la próxima fecha exacta.
63. [x] (v1.7.1, 08/12) Aviso antigripal según el mes de la fecha del turno (marzo-julio: período de campaña; resto: confirmar disponibilidad). Campaña 2026 iniciada el 11/03/2026. Revisar la fecha cada año.
64. [x] (v1.4.50, 11/11) Texto para la familia: «Próximas vacunas: … a partir del …» (para WhatsApp).
65. [x] (v1.7.1, 08/12) Recordatorio en Vacunas para menores de 6 meses: vacunas de la madre en el embarazo (antigripal cualquier trimestre, dTpa desde la semana 20, VSR semanas 32 a 36,6) y antigripal para convivientes de prematuros < 1500 g (MSAL, argentina.gob.ar/salud/vacunas/antigripal).
66. [x] (v1.7.2, 08/12) Contraindicaciones y precauciones en pantalla (Vacunas): anafilaxia como única contraindicación general, vivas en inmunocompromiso grave y embarazo, precauciones (enfermedad moderada o grave, hemoderivados) y falsas contraindicaciones (MSAL 2012 y Normas 2008).

## F. Recetas, certificados e indicaciones
67. [x] (v1.4.51, 11/11) Receta de medicamentos: fármaco, presentación, dosis, frecuencia, días y cantidad de envases. En la pestaña nueva «Recetas» (Alt+7).
68. [x] (v1.4.52, 11/11) Certificado de reposo o evicción con fechas desde/hasta.
69. [x] (v1.4.53, 11/11) Certificado de apto escolar / educación física (pestaña Recetas; el certificado de salud escolar completo sigue en Apto físico).
70. [x] (v1.4.54, 11/11) Certificado de apto para natación (piel, uñas, pies).
71. [~] (v1.4.55, 11/11) Indicaciones para la familia en lenguaje simple, para copiar a WhatsApp. Hecho: tarjeta «Mensaje para la familia» en Intercurrencia que arma el mensaje con la conducta tildada (sin el cálculo en mg/kg), reposo, pautas de alarma y control. Falta: reescribir en lenguaje llano las indicaciones de cada cuadro (hoy salen con la redacción de la HC, p. ej. «Medidas higiénico-dietéticas»); necesita redacción revisada por Gonzalo o fuente para familias (SAP/MSAL), sin acceso web el 11/11.
72. [x] (v1.4.55, 11/11) Pautas de alarma para la familia por cuadro (WhatsApp). Usa las pautas de alarma del cuadro (editables); los cuadros sin pautas específicas dependen del ítem 39.
73. [x] (v1.7.2, 08/12) Hoja de alimentación por edad para la familia (Control → Hojas para la familia), según las Guías Alimentarias para la Población Infantil del MSAL (Res. 12/2006). Pendiente: revisar con la GPC de alimentación complementaria MSAL 2021 (Res. 1533/2021), que no se pudo abrir.
74. [x] (v1.7.2, 08/12) Hojas de sueño seguro (SAP 2025) y prevención de lesiones por edad (SAP 2012 + MSAL) para copiar o imprimir. Lactancia: queda para otra versión.
75. [x] (v1.4.56, 11/11) Interconsultas y derivaciones redactadas (cardiología, ORL, oftalmología, traumatología…).
76. [x] (v1.4.57, 11/11) Pedido de estudios redactado (laboratorio, Rx, ecografía) con diagnóstico presuntivo.

## G. Scores y calculadoras
77. [x] (v1.7.0, 07/12) Pulmonary Score. La guía SAP de asma ≥ 6 años 2021 no usa puntaje (clasifica con la tabla 11, sin puntos), así que se usó el original: Smith SR y col., Acad Emerg Med 2002;9:99-104, con la tabla y la gravedad combinada con SatO2 de SEUP, Protocolos 4.ª ed. 2024. Toma la SatO2 del encabezado.
78. [x] (v1.7.0, 07/12) Westley (Westley CR y col., Am J Dis Child 1978; cortes de SEUP 2024). Cuando está completa reemplaza «Score de Westley: 0-2 (leve).» de la plantilla de laringitis.
79. [!] (07/12) Gorelick: las publicaciones no coinciden en los ítems ni en los cortes (versión de 10 signos en Gorelick 1997 frente a versiones de 8 o 4 signos en otras fuentes). En su lugar se cargó la tabla oficial del MSAL (ítem 46). Si Gonzalo quiere Gorelick igual, decidir qué versión.
80. [x] (v1.7.0, 07/12) Glasgow modificado para lactantes y niños (Manual MSD, adaptado de Davis RJ y col., 1985). Reemplaza «Glasgow 15/15.» de la plantilla de TEC.
81. [~] (v1.5.14, 24/11) Holliday-Segar y déficit de líquidos. Hecho: calculadora de líquidos de mantenimiento por peso (100/50/20 ml/kg/día; fuente: Bilkis y col., Arch Argent Pediatr 2007;105(5):436, que cita a Holliday y Segar). Falta: la parte de déficit (planes A/B/C del MSAL, Guía N.º 8: el PDF no se pudo leer el 24/11, ver «Problemas conocidos»).
82. [x] (v1.4.59, 11/11) Superficie corporal (Mosteller).
83. [x] (v1.4.58, 11/11) Calculadora de dosis libre (mg/kg → ml según concentración, con tope).
84. [x] (v1.7.0, 07/12) McIsaac (McIsaac WJ y col., CMAJ 1998, calculadora del Manual MSD). Edad desde el encabezado; en menores de 3 años no puntúa (no validado). Aclaración en pantalla: orienta el test, no reemplaza la confirmación microbiológica.
85. [x] (v1.5.17 y v1.7.1, 08/12) Fiebre sin foco < 3 meses: los criterios de bajo riesgo de la SAP 2017 ya estaban en las banderas de «Síndrome febril sin foco» (v1.5.17); desde v1.7.1, con T ≥ 38 °C en menores de 90 días aparece un aviso en la ficha con acceso directo a esos criterios.
86. [x] (v1.4.60, 11/11) Conversor de unidades (lb↔kg, °F↔°C, pulgadas↔cm).

## H. Diseño y experiencia
87. [x] (v1.4.65, 12/11) Íconos propios, coherentes con los logos, en lugar de emojis. 34 íconos SVG de línea (sprite interno, color de la paleta); los signos tipográficos (★ ☆ ✓ ✕ ↺ ＋) y los de las listas desplegables siguen como texto.
88. [x] (v1.4.61, 11/11) Microanimaciones suaves al copiar, abrir tarjetas y cambiar de pestaña.
89. [x] (v1.4.66, 13/11) Vista previa con resaltado de lo agregado o modificado respecto de la plantilla.
90. [x] (v1.5.2, 14/11) Modo oscuro opcional para guardias nocturnas. Botón en el encabezado y «Tema» en Ajustes (Claro / Oscuro / Automático); las curvas quedan sobre fondo blanco.
91. [x] (v1.5.3, 15/11) Diseño de impresión (Ctrl+P) limpio para indicaciones, recetas y curvas. Botón «Imprimir» en la vista previa y «Imprimir curvas» en Percentilos; hoja A4 solo con el texto o las curvas, siempre negro sobre blanco.
92. [x] (v1.5.4, 16/11) Accesibilidad: foco visible, navegación completa con Tab, etiquetas ARIA, contraste AA. Auditado con axe-core (WCAG 2 A/AA, claro y oscuro, todas las pestañas): 0 infracciones.
93. [x] (v1.4.62, 11/11) Pantalla «Novedades» con lo que cambió en cada versión.
94. [x] (v1.5.5, 16/11) Tarjeta del paciente más compacta cuando se hace scroll (encabezado pegajoso con edad, sexo y peso). Franja bajo el encabezado con sexo, edad (y edad corregida), peso, talla, PC y T°; aparece al salir la tarjeta de la pantalla y un toque vuelve arriba.

## I. Calidad, respaldo y confianza
95. [x] (v1.5.6, 16/11) Sección «Fuentes y actualización» con fecha de cada referencia. En Ajustes, desplegable con 25 referencias: año/edición, uso en la app y versión/fecha de carga. No verifica actualizaciones (la app es sin conexión).
96. [x] (v1.4.64, 11/11) Autodiagnóstico interno (botón en Ajustes) que verifique todas las plantillas y cálculos.
97. [x] (v1.4.63, 11/11) Exportar e importar toda la configuración (frases, plantillas, ajustes) en un solo archivo.
98. [!] Adaptar el texto al sistema de HC que usa Gonzalo (campos separados para pegar uno por uno). Necesita que Gonzalo diga qué campos tiene su sistema.
99. [x] (v1.5.7, 17/11) Revisión ortográfica y de estilo de todo el contenido. Sin errores de ortografía en el texto visible; se unificó «percentil» → «percentilo» en el texto generado de crecimiento.
100. [x] (v1.5.8, 18/11) Optimizar peso y velocidad del archivo sin perder funciones. 641 → 625 KB (gzip 249 → 238 KB): favicon a 48 px, CSS compactado, backlog viejo fuera del comentario. Las fuentes (Inter en woff, ~87 KB) ya estaban subseteadas y el JS/tablas ya eran compactos; no se minificó el JS por riesgo (el CHANGELOG del comentario lo lee «Novedades», no recortarlo).

## Ya hechas antes de esta lista
- Mis frases (v1.2.0) · Mis plantillas de intercurrencia (v1.3.0) · Puntaje de Tal (v1.4.0).

## Pedidos directos de Gonzalo
- (08/12/2026) Neurodesarrollo insuficiente (probó con 25 meses): faltaban palabras esperables por edad y qué pedir si no cumple. Hecho en v1.7.2. Próximos pasos posibles: lenguaje receptivo, motor y social por edad exacta con el mismo formato, y M-CHAT si se resuelven las condiciones de uso (ítem 22).


## Pedido de Gonzalo del 10/12/2026 (v1.8.0): «presentable ante una mesa de trabajo»
- [x] Bibliografía auditada (68 referencias, Vancouver, enlaces verificados el 10/12/2026, observaciones). Duplicado SAP fiebre sin foco unificado.
- [x] «Acerca de»: autor, método, límites, privacidad.
- [x] Neurodesarrollo de 2 meses a 5 años en 4 áreas (CDC 2022).
- [x] Hoja de lactancia (MSAL/Hospital Posadas).
- [ ] Pendiente de Gonzalo: confirmar Manual Breve SAP (edición), cotejar cronograma MSAL 2025, libro verde SAP 4.ª ed. 2021, INTERGROWTH vs Fenton, PALS vs Garrahan.

## Pedido de Gonzalo del 11/12/2026 (v1.9.0)
- [x] Rediseño visual completo (no solo pantallas nuevas).
- [x] Neurodesarrollo siempre desplegado, sin «acorde a edad» escondido.
- [x] «Condiciones preexistentes»: Down (AAP 2022 + SAP 2008), mielomeningocele, 22q11.2, Williams, NF1, prematurez.
- [ ] Sumar Turner, X frágil, acondroplasia, Prader-Willi y parálisis cerebral, cada uno con guía verificada.

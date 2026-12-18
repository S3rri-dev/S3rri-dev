<p align="right">Español · <a href="README.en.md">English</a></p>

<picture>
  <source media="(prefers-reduced-motion: reduce) and (max-width: 600px)" srcset="assets/header.mobile.static.svg">
  <source media="(prefers-reduced-motion: reduce)" srcset="assets/header.static.svg">
  <source media="(max-width: 600px)" srcset="assets/header.mobile.svg">
  <img src="assets/header.svg" width="100%" alt="S3rri.dev · Software y sistemas. Modelar, construir, verificar.">
</picture>

**Luis Serrano Cardoso** · Estudiante de Ingeniería Telemática en la Universidad de Alcalá.

Construyo aplicaciones para resolver problemas concretos. Me interesa conectar **desarrollo de software, datos e integración de sistemas**, desde el comportamiento de una interfaz hasta la persistencia que la sostiene.

**[Proyectos](#proyectos-destacados)** · **[Experiencia técnica](#de-la-aviónica-al-software)** · **[Contacto](#hablemos)**

<p>
<a href="https://www.linkedin.com/in/luis-serrano-cardoso-51809419b/" title="LinkedIn · Luis Serrano Cardoso"><img src="assets/social-linkedin.svg" width="100" height="36" alt="LinkedIn · Luis Serrano Cardoso"></a>
<a href="https://www.instagram.com/serri.18/" title="Instagram · @serri.18"><img src="assets/social-instagram.svg" width="110" height="36" alt="Instagram · @serri.18"></a>
<a href="mailto:s3rri.dev@gmail.com" title="Escribir a s3rri.dev@gmail.com"><img src="assets/social-email.svg" width="86" height="36" alt="Correo · s3rri.dev@gmail.com"></a>
</p>

## Proyectos destacados

<table>
<tr>
<td colspan="2" valign="top">

<a href="https://github.com/LuisSerranoC/acuarios#readme"><img src="assets/proyecto-acuarios.webp" alt="Acuarios. Ilustración de un acuario plantado con un betta rojo" width="100%"></a>

### 01 · Acuarios

**Dos acuarios plantados y una futura estación de medición.**

Bitácora del gambario de 28 L y del BLAU de 38 L, con fotos, equipo, mantenimiento y lecturas del agua. El siguiente paso es medir la temperatura y otros parámetros de las dos urnas con una sola placa LPC1768.

**[Ver la bitácora](https://github.com/LuisSerranoC/acuarios#readme)** · [Gambario](https://github.com/LuisSerranoC/acuarios/blob/main/gambario.md) · [Beto](https://github.com/LuisSerranoC/acuarios/blob/main/beto.md)

</td>
</tr>
<tr>
<td width="50%" valign="top">

<a href="https://github.com/LuisSerranoC/nodal"><img src="https://raw.githubusercontent.com/LuisSerranoC/nodal/main/docs/images/today-dark.jpg" alt="Nodal: agenda académica en modo oscuro con datos ficticios" width="100%"></a>

### 02 · Nodal

**Organización académica local para Mac.**

Calendario, tareas, estudio y notas. Actualización de planes sin perder el progreso.

**Reto técnico:** importaciones XML/XSD con vista previa y transacciones.

`Swift` `AppKit` `WebKit` `SQLite` `XML/XSD`

**[Caso técnico](proyectos/nodal.md)** · [Código](https://github.com/LuisSerranoC/nodal) · [Descarga](https://github.com/LuisSerranoC/nodal/releases/latest)

</td>
<td width="50%" valign="top">

<a href="https://github.com/LuisSerranoC/caudal"><img src="https://raw.githubusercontent.com/LuisSerranoC/caudal/main/docs/images/overview-dark.jpg" alt="Caudal: resumen financiero en modo oscuro con datos ficticios" width="100%"></a>

### 03 · Caudal

**Finanzas personales locales para Mac.**

Registro manual de ingresos, presupuestos, ahorro y deudas. Copias SQLite y exportación CSV.

**Reto técnico:** céntimos enteros y separación de principal, intereses y transferencias.

`Swift` `AppKit` `WebKit` `SQLite` `CSV`

**[Caso técnico](proyectos/caudal.md)** · [Código](https://github.com/LuisSerranoC/caudal) · [Descarga](https://github.com/LuisSerranoC/caudal/releases/latest)

</td>
</tr>
<tr>
<td colspan="2" valign="top">

<a href="https://github.com/LuisSerranoC/umbral"><img src="https://raw.githubusercontent.com/LuisSerranoC/umbral/v1.0.0/docs/images/welcome.png" alt="Bienvenida de Umbral renderizada desde su interfaz SwiftUI" width="410" align="left"></a>

### 04 · Umbral

**Catálogo nativo de utilidades para Mac.**

Bienvenida guiada, búsqueda y acceso rápido desde la barra de menús.

**Reto técnico.** Navegación compartida entre el panel y la ventana del catálogo.

`SwiftUI` `AppKit` `SwiftPM` `Apple Silicon`

**[Caso técnico](proyectos/umbral.md)** · [Código](https://github.com/LuisSerranoC/umbral) · [Descarga](https://github.com/LuisSerranoC/umbral/releases/latest)

</td>
</tr>
</table>

Las capturas de Nodal y Caudal usan datos ficticios. Los repositorios de las aplicaciones documentan la instalación, la firma y las comprobaciones de sus versiones publicadas.

## Qué puedes revisar

- **Diseño de dominio.** Reglas y estados explícitos, con validación en el almacén. [Importaciones de Nodal](https://github.com/LuisSerranoC/nodal/blob/main/Sources/Import.swift).
- **Integración.** Interfaz WebKit, puente Swift y SQLite del sistema. [Arquitectura de Nodal](https://github.com/LuisSerranoC/nodal/blob/main/docs/ARCHITECTURE.md).
- **Integración con macOS.** Selección compartida entre el panel rápido y la ventana SwiftUI. [Panel de Umbral](https://github.com/LuisSerranoC/umbral/blob/v1.0.0/Sources/MacUtilities/QuickPanel.swift).
- **Verificación.** Comprobaciones reproducibles, resultados y límites documentados. [Pruebas de Caudal](https://github.com/LuisSerranoC/caudal/blob/main/tests/main.swift).

Son proyectos personales desarrollados con asistencia de IA. El código, las decisiones y las comprobaciones están disponibles para revisión; el estado de CI se consulta en cada repositorio.

## De la aviónica al software

**Responsable del departamento de aviónica · UAH MotorSport · 2021–2024.** Coordinación de un equipo de estudiantes de ingeniería y actividades de interconexión de sistemas empotrados para Formula Student.

Esa experiencia orienta mi interés por la integración, las comunicaciones y las pruebas de sistemas, además del desarrollo de aplicaciones.

## Herramientas y formación

| Contexto | Tecnologías |
| --- | --- |
| En estos proyectos | Swift · SwiftUI · AppKit · WebKit · SQLite · JavaScript · HTML/CSS · Git |
| Formación académica | C · C# · Python · Java · ensamblador · MATLAB |
| Laboratorio y sistemas | ARM Cortex-M3 / LPC1768 · Ubuntu · Wireshark · Cisco Packet Tracer |

## Actividad pública

<picture>
  <source media="(prefers-reduced-motion: reduce) and (max-width: 600px)" srcset="assets/activity.mobile.static.svg">
  <source media="(prefers-reduced-motion: reduce)" srcset="assets/activity.static.svg">
  <source media="(max-width: 600px)" srcset="assets/activity.mobile.svg">
  <img src="assets/activity.svg" width="100%" alt="Contribuciones públicas de GitHub durante 365 días. Captura fechada y actualización diaria. Totales accesibles y recuentos diarios también en data/activity.json.">
</picture>

[Calendario público](https://github.com/LuisSerranoC?tab=overview) · [Datos accesibles y procedencia](docs/ACTIVITY.md). Las contribuciones describen actividad, no horas trabajadas ni calidad del código.

## Hablemos

Estoy orientando mi carrera hacia oportunidades de **desarrollo de software e integración de sistemas**. Este perfil reúne proyectos que permiten revisar mi trabajo y conversar sobre sus decisiones técnicas.

<p>
<a href="https://www.linkedin.com/in/luis-serrano-cardoso-51809419b/" title="LinkedIn · Luis Serrano Cardoso"><img src="assets/social-linkedin.svg" width="100" height="36" alt="LinkedIn · Luis Serrano Cardoso"></a>
<a href="https://www.instagram.com/serri.18/" title="Instagram · @serri.18"><img src="assets/social-instagram.svg" width="110" height="36" alt="Instagram · @serri.18"></a>
<a href="mailto:s3rri.dev@gmail.com" title="Escribir a s3rri.dev@gmail.com"><img src="assets/social-email.svg" width="86" height="36" alt="Correo · s3rri.dev@gmail.com"></a>
</p>

<img src="assets/footer.svg" width="100%" alt="S3rri.dev · Software, datos, sistemas.">

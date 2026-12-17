# DHub — Demostración

Sistema de gestión de prestadores, aranceles y autorizaciones para una obra social, en una versión de
demostración para probarlo sin instalar nada.

📥 **Descargar:** [`DHub_Demo.exe`](DHub_Demo.exe) (este mismo repositorio).

Este documento explica qué es el archivo `DHub_Demo.exe`, cómo abrirlo y qué hace cada pantalla del sistema.
Está pensado para alguien que **no va a instalar nada técnico**: solo descarga el archivo y hace doble clic.

> **Todo lo que contiene es inventado.** Prestadores, afiliados, valores, trámites: ningún dato es real ni pertenece
> a ninguna institución. Es una copia del sistema hecha específicamente para mostrarlo.

## 1. Qué es

`DHub_Demo.exe` es el sistema completo (el mismo código que corre en producción) empaquetado en un solo archivo,
con una base de datos de demostración que se arma sola la primera vez que se abre. No hace falta instalar Python
ni ninguna otra cosa. Corre en la propia computadora de quien lo abre; no se conecta a ningún servidor externo
ni envía datos a ningún lado.

Por tratarse de un sistema que se muestra a terceros, el código fuente de las pantallas no viaja en texto plano
dentro del `.exe`: está compilado. El objetivo es que se pueda **ver el sistema funcionando** sin entregar el
código para copiarlo.

## 2. Cómo abrirlo

1. Descargar [`DHub_Demo.exe`](DHub_Demo.exe) de este repositorio (botón "⤓" o "Raw" en GitHub).
2. Doble clic en el archivo descargado.
3. Windows puede mostrar un aviso azul de **"Windows protegió su PC"** (SmartScreen), porque el archivo no tiene
   firma digital de un editor reconocido — es normal en un ejecutable armado así, no es un virus. Tocar
   **"Más información"** y después **"Ejecutar de todas formas"**.
4. Se abre una **ventana negra de consola**. Ahí corre el sistema: **no cerrarla** mientras se está usando.
   La primera vez tarda unos segundos en crear la base de datos de demostración.
5. El navegador se abre solo en la pantalla de inicio de sesión. Si no se abre, entrar a mano a
   `http://127.0.0.1:8000/login`.
6. Para cerrar el sistema, cerrar la ventana negra.

### Usuarios de prueba

| Usuario | Contraseña | Perfil |
|---|---|---|
| `diego` | `diego123` | Administrador: ve y puede hacer todo, incluida la sección Admin. |
| `lucas` | `lucas123` | Usuario estándar: ve y edita, no agrega ni borra. |

### Un recorrido sugerido

**Prestadores** → abrir una ficha y ver sus prestaciones y valores · **Actualizaciones** → armar un aumento y mirar
la vista previa antes de aprobarlo · **Admin → Correcciones de datos** → ver la corrección de ejemplo que unifica
nombres y códigos repetidos (y que al correrla una segunda vez ya no encuentra nada pendiente) · **Trámites** →
abrir un ticket y ver cómo se deriva con comentarios y adjuntos.

## 3. Qué hace cada pantalla

### Prestadores y valores
Ficha de cada prestador (especialidades, sedes, contactos), con sus prestaciones —cada una con su código y su
nivel de autorización— y los valores vigentes, con historial de vigencias anteriores. Marcar "no toma aumento"
en un prestador solo pone esa marca: nunca borra valores ya cargados.

### Actualizaciones (aumentos)
Un aumento se define con un porcentaje general y excepciones manuales por prestación o por prestador. Antes de
aplicarse se ve una **vista previa** de todo lo que va a cambiar; recién ahí se aprueba, y es posible deshacerlo.
El sistema aplica solo las reglas de redondeo que correspondan y excluye automáticamente a quien no debe recibir
el aumento.

### Notas y respaldos
Genera, a partir de los datos vigentes, la nota en PDF que se le informa a cada prestador (con membrete) y un
Excel de respaldo con el histórico. Cada convenio puede tener su propio formato de tabla, leyendas o aclaraciones;
los archivos quedan ordenados en una carpeta por prestador.

### Nomenclador y niveles de autorización
Importa la planilla oficial (en la obra social real, la de Auditoría Médica) con su historial de cambios, y la
usa para unificar: un mismo nombre, un mismo código y un mismo nivel de autorización para cada prestación, en
vez de que cada prestador tenga el suyo.

### Tickets, presupuestos y trámites
El corazón del sistema de gestión entre sectores. Cada caso es un **ticket** con responsable, estado, comentarios
y adjuntos; un operador puede derivarlo a otra persona o sector sin perder nada de lo ya cargado ni su historial.
Sobre un presupuesto, compara lo cotizado contra el convenio vigente y contra otros prestadores, registra la
negociación, calcula el ahorro logrado y permite incorporar lo acordado al convenio.

### Autorizaciones
Emisión de una autorización con el prescriptor y el diagnóstico, controlada contra los topes, carencias y
cobertura que correspondan; genera el comprobante en PDF.

### Afiliados y empresas
Padrón de afiliados con su plan, su empresa y su estado, con búsqueda rápida. Es la base sobre la que se arman
las autorizaciones y los trámites.

### Biblos (guía de coberturas)
Fichas de consulta rápida: qué cubre cada prestación, si requiere autorización previa, con qué tope y carencia,
cuál es el procedimiento interno y qué pasos tiene que seguir el afiliado.

### Odontología y reintegros
Nomenclador propio de odontología, con sus planes y coseguros; importación de las planillas que arman los
prestadores y cálculo de reintegros a afiliados.

### Nomenclador Nacional
Consulta del texto público del Nomenclador Nacional de Prestaciones Médicas y calculadora del valor de una
cirugía en galenos (unidad de medida oficial).

### Envíos
Arma los mails de un aumento para que una persona los revise antes de mandarlos: se pueden descargar como
`.eml` o enviar como prueba a una casilla propia. **Ningún mail sale solo**: el envío productivo está bloqueado
por diseño.

### Administración
Usuarios y permisos por sección y por acción, correcciones de datos con vista previa (nunca se corrige "a mano"
con una consulta directa a la base), historial de cambios en español, papelera con motivo de borrado,
configuración general y copias de seguridad.

## 4. Cómo está armado por dentro (para quien tenga curiosidad técnica)

- Python 3, FastAPI, plantillas Jinja2, SQLite con SQL directo (sin ORM), ReportLab para los PDF y openpyxl para
  los Excel.
- Cada bloque de pantallas vive en un módulo propio dentro de `app/partes/`; un núcleo común (`app/main.py`)
  maneja seguridad, sesiones y utilidades compartidas.
- Las correcciones de datos siguen siempre el mismo patrón: una vista previa de lo que va a cambiar, una copia
  de seguridad automática, y recién después la aplicación. Son idempotentes: correrlas una segunda vez no
  encuentra nada pendiente.
- El sistema completo (código fuente, no el `.exe`) tiene más de 1.000 pruebas automáticas; vive en un
  repositorio aparte, de uso interno.

## 5. Preguntas frecuentes

**¿Esto se conecta a algún servidor o envía información a algún lado?**
No. Corre enteramente en la computadora donde se lo abre, sobre una base de datos de demostración que se crea
ahí mismo, en `%LOCALAPPDATA%\DHub_Demo`. Se puede desconectar internet y sigue funcionando igual.

**¿Por qué un .exe y no un link para entrar desde el navegador?**
Porque compartir el repositorio o levantar un servidor expone el código fuente completo. El `.exe` permite
mostrar el sistema funcionando sin entregar ese código.

**¿Los datos que cargue durante la prueba quedan guardados?**
Sí, en esa misma computadora, pero no afectan a ningún sistema real: es una base de demostración aparte, sin
ninguna relación con una instalación real.

**¿Puedo borrar todo y volver a empezar?**
Sí: cerrar el sistema y borrar la carpeta `%LOCALAPPDATA%\DHub_Demo`. La próxima vez que se abra el `.exe` se
crea una base nueva, otra vez con datos inventados.

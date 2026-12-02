<p align="center">
  <img src="assets/portada.webp" width="100%" alt="AgroPlane. Del vuelo al cliente.">
</p>

<p align="center">
  <a href="https://github.com/voralisdev/agroplane-releases/releases/latest/download/AgroPlane-Installer.exe">
    <img src="assets/boton-descargar.png" width="320" alt="Descargar AgroPlane Desktop para Windows">
  </a>
</p>

<p align="center">
  <a href="https://github.com/voralisdev/agroplane-releases/releases/latest"><img alt="Última versión" src="https://img.shields.io/github/v/release/voralisdev/agroplane-releases?style=flat-square&label=versi%C3%B3n&labelColor=1e231b&color=4d7c38"></a>
  <a href="https://github.com/voralisdev/agroplane-releases/releases"><img alt="Descargas" src="https://img.shields.io/github/downloads/voralisdev/agroplane-releases/total?style=flat-square&label=descargas&labelColor=1e231b&color=4d7c38"></a>
  <img alt="Windows 10 y 11, 64 bits" src="https://img.shields.io/badge/Windows-10%20%C2%B7%2011%20%C2%B7%2064%20bits-4d7c38?style=flat-square&labelColor=1e231b">
</p>

<p align="center">
  <sub>
    <a href="https://agroplane.com">agroplane.com</a> ·
    <a href="https://agroplane.com/documentacion">Documentación</a> ·
    <a href="https://github.com/voralisdev/agroplane-releases/releases">Todas las versiones</a> ·
    <a href="#requisitos">Requisitos</a> ·
    <a href="#preguntas-frecuentes">Preguntas frecuentes</a>
  </sub>
</p>

<br>

**AgroPlane Desktop** convierte las fotos del drone en ortomosaico, modelos de elevación, índices, zonas, prescripciones e informes, procesados en su propia PC. Cuando el trabajo está listo, lo publica en AgroCloud y su cliente lo ve en el navegador, sin instalar nada.

Este repositorio es el lugar oficial de descarga: acá se publica cada versión del instalador y de acá AgroPlane toma sus actualizaciones.

<br>

## Desktop

<p align="center">
  <img src="assets/capturas/desktop-visor.webp" width="100%" alt="El visor de AgroPlane Desktop con el ortomosaico de un lote, la barra de capas arriba y las herramientas abajo">
</p>

El mapa ocupa toda la ventana. Las capas van arriba, las herramientas abajo, y cada tarea se abre a la derecha con sus pasos y se cierra al terminar.

<table>
  <tr>
    <td width="50%"><img src="assets/capturas/desktop-indices.webp" alt="Índices: NDVI del lote con su lectura y filtros"></td>
    <td width="50%"><img src="assets/capturas/desktop-zonas.webp" alt="Zonas de manejo: tres zonas con rango, superficie y porcentaje"></td>
  </tr>
  <tr>
    <td><b>Índices.</b> NDVI, NDRE, GNDVI, VARI y más, con clases, áreas y recorrida.</td>
    <td><b>Zonas.</b> Los ambientes del lote desde el índice, y la dosis por celda al ancho de su máquina.</td>
  </tr>
  <tr>
    <td width="50%"><img src="assets/capturas/desktop-malezas.webp" alt="Detección de malezas: manchones numerados sobre el ortomosaico"></td>
    <td width="50%"><img src="assets/capturas/desktop-informe.webp" alt="Editor de informes con la vista previa del PDF"></td>
  </tr>
  <tr>
    <td><b>Malezas.</b> Manchones, revisión, mapa de aplicación y envío a la pulverizadora.</td>
    <td><b>Informes.</b> PDF con su firma, con vista previa en vivo mientras lo arma.</td>
  </tr>
</table>

| Trabajo | Qué hace |
| :-- | :-- |
| **Procesar** | Fotos del drone a ortomosaico, DSM, DTM, nube de puntos y modelo 3D con OpenDroneMap 3.6, en su PC. RTK, PPK, puntos GCP y marcas ArUco. |
| **Medir** | Distancia, área, perímetro, volumen, perfil y cotas, en POSGAR o UTM. |
| **Cultivo** | Nueve índices multiespectrales y cinco desde RGB, altura del cultivo, recuento de plantas y detección de malezas. |
| **Aplicar** | Zonas de manejo y dosis por celda, en Shapefile, ISOXML y DJI Agras. |
| **Terreno y agua** | Curvas de nivel, pendientes, escurrimiento, bajos y simulación de lluvia. |
| **Entregar** | Informe PDF con su matrícula, exportes GIS y el mapa en un enlace, sin cuenta. |

Entrada: JPG, PNG, TIFF, GeoTIFF, LAS/LAZ y GLB.

<br>

## Lo que ve su cliente

<p align="center">
  <img src="assets/capturas/web-visor.webp" width="100%" alt="El visor web de AgroCloud con el ortomosaico del lote, mediciones y anotaciones">
</p>

Lo que usted publica aparece en [agroplane.com](https://agroplane.com), en **Mis campos**. Su cliente abre el lote en el navegador o en el celular: ortomosaico, salud vegetal, superficie y terreno, en 2D y 3D, con sus mediciones, anotaciones, informes y descargas. Puede responderle ahí mismo en la conversación del lote, o usted puede compartirlo con un enlace, sin cuenta.

<br>

## Instalar

1. **Descargue** `AgroPlane-Installer.exe` con el botón de arriba.
2. **Ábralo** y siga el asistente. Instala en su usuario (`AppData\Local\Programs\AgroPlane Desktop`) y, si lo marca, descarga en el mismo paso el motor de procesamiento OpenDroneMap.
3. **Abra AgroPlane**, inicie sesión, cree un proyecto y cargue las fotos del vuelo.

> [!TIP]
> Si ya tiene AgroPlane instalado, no hace falta desinstalar nada: el asistente detecta la instalación y la actualiza en el mismo lugar, con sus proyectos y el motor intactos.

<br>

## Se actualiza solo

AgroPlane revisa este repositorio cada 12 horas. Cuando hay una versión nueva, descarga solo la aplicación en segundo plano, comprueba que esté firmada por AgroPlane y le avisa. Con **Reiniciar ahora** se actualiza en unos segundos, sin instalador y sin pedir permisos.

- **Si algo sale mal, vuelve atrás.** Si la versión nueva no llega a abrir, AgroPlane vuelve a la anterior y le avisa.
- **No corta su trabajo.** Si hay un procesamiento o una publicación en curso, o cambios sin guardar, se lo avisa antes de reiniciar.
- **No vuelve a descargar el motor.** Solo se reemplaza la aplicación; OpenDroneMap y sus proyectos quedan como estaban.
- **Sin conexión, sigue funcionando.** Busca la actualización la próxima vez.
- **Más tarde** deja la actualización descargada para instalarla desde *Configuración › Actualizaciones*.

Las novedades de cada versión están en su [release](https://github.com/voralisdev/agroplane-releases/releases) y en [agroplane.com/documentacion](https://agroplane.com/documentacion).

<br>

## Qué trae cada versión

| Archivo | Para qué sirve |
| :-- | :-- |
| `AgroPlane-Installer-X.Y.Z.exe` | El instalador de esa versión. Es el que conviene guardar si necesita una versión puntual. |
| `AgroPlane-Installer.exe` | El mismo instalador con nombre fijo: el botón de descarga siempre apunta a la última versión. |
| `agroplane-desktop-X.Y.Z.exe` | La aplicación sola. Es lo que descarga AgroPlane para actualizarse; no hace falta bajarlo a mano. |
| `*.exe.sig` | Las firmas. La app las verifica antes de instalar; si no coinciden, rechaza la actualización. |
| `latest.json` · `latest-installer.json` | Los avisos que consulta la app para saber si hay una versión nueva y cómo instalarla. |

<br>

## Requisitos

| Requisito | Detalle |
| :-- | :-- |
| **Sistema** | Windows 10 u 11 de 64 bits |
| **Componentes** | WebView2, que ya viene con Windows 10 y 11 actualizados |
| **Motor de procesamiento** | OpenDroneMap, opcional, ~1,8 GB de descarga durante la instalación |
| **Conexión** | Para instalar el motor, iniciar sesión, publicar y recibir actualizaciones. Procesar no la necesita. |
| **Equipo** | Cuanta más memoria RAM, más fotos por vuelo se procesan de una vez. |

<br>

## Preguntas frecuentes

<details>
<summary><b>Windows dice «Windows protegió su PC». ¿Es seguro?</b></summary>
<br>

Es el aviso de SmartScreen para programas nuevos que todavía tienen pocas descargas. Si descargó el instalador desde este repositorio, elija **Más información → Ejecutar de todos modos**. Las actualizaciones que instala la app van firmadas y se verifican antes de instalarse.

</details>

<details>
<summary><b>¿Dónde quedan mis proyectos?</b></summary>
<br>

En `Documentos\AgroPlane`. Ni las actualizaciones ni la desinstalación los tocan.

</details>

<details>
<summary><b>¿Cómo desinstalo AgroPlane?</b></summary>
<br>

Desde *Configuración de Windows › Aplicaciones › Aplicaciones instaladas › AgroPlane Desktop › Desinstalar*. Se quitan la aplicación, el motor de procesamiento y los accesos directos. Sus proyectos y su configuración se conservan: si lo vuelve a instalar, los encuentra como estaban.

</details>

<details>
<summary><b>Tenía AgroPlane instalado en «Archivos de programa». ¿Cambia algo?</b></summary>
<br>

Las primeras versiones beta se instalaban ahí. Se siguen actualizando, pero Windows pide permiso de administrador en cada actualización. Para que se actualice sin preguntar, desinstálelo y vuelva a instalar con la carpeta que propone el asistente: sus proyectos no se pierden.

</details>

<details>
<summary><b>¿Puedo volver a una versión anterior?</b></summary>
<br>

Sí: descargue el `AgroPlane-Installer-X.Y.Z.exe` de esa versión desde [todas las versiones](https://github.com/voralisdev/agroplane-releases/releases) y ejecútelo. La app le va a ofrecer de nuevo la última cuando la detecte.

</details>

<details>
<summary><b>¿Dónde está el código?</b></summary>
<br>

AgroPlane no es de código abierto. Este repositorio contiene solo los instaladores publicados y lo que la app necesita para actualizarse.

</details>

<br>

## Ayuda

¿Algo no funciona o tiene una idea? Escríbanos a **[ayuda@agroplane.com](mailto:ayuda@agroplane.com)** con la versión que usa (*Configuración › Actualizaciones*) y qué estaba haciendo. Para informar un problema de seguridad, use esa misma dirección: está publicada en [agroplane.com/.well-known/security.txt](https://agroplane.com/.well-known/security.txt).

<br>

<p align="center">
  <sub>
    © AgroPlane · <a href="https://agroplane.com/terminos">Términos y condiciones</a> · <a href="https://agroplane.com/privacidad">Privacidad</a><br>
    OpenDroneMap es un proyecto de código abierto de su comunidad; AgroPlane lo instala tal como lo publican sus autores.
  </sub>
</p>

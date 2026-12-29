# Arquitectura

## Introducción

La arquitectura del proyecto está formada por varios componentes que trabajan conjuntamente para permitir la administración y monitorización del router Wi-Fi.

El sistema se divide principalmente en el **router Wi-Fi**, la **aplicación web** y la **base de datos MySQL**.

## Componentes principales

### Router Wi-Fi

El router Wi-Fi proporciona la conexión de red y permite que diferentes dispositivos se conecten a Internet y entre sí.

### Aplicación web

La aplicación web proporciona una interfaz mediante la cual el usuario puede consultar información de la red y de los dispositivos conectados.

La interfaz utiliza:

- **HTML5** para estructurar el contenido.
- **CSS** para definir el diseño.
- **JavaScript** para añadir funcionalidad e interacción.

### Base de datos MySQL

MySQL se utiliza para almacenar la información necesaria para la aplicación, como los datos relacionados con los dispositivos y la monitorización de la red.

## Funcionamiento

El funcionamiento básico del sistema es el siguiente:

1. El router Wi-Fi proporciona la conexión de red.
2. Los dispositivos se conectan al router.
3. La aplicación web obtiene y muestra información sobre la red.
4. Los datos necesarios se almacenan en la base de datos MySQL.
5. El usuario puede consultar la información desde el panel web.

## Diagrama de arquitectura

El siguiente diagrama representa la relación entre los principales componentes del sistema.

![Diagrama de arquitectura del sistema](img/ArquitecturaSistemaWi‑Fi.png)

*Imagen. Arquitectura básica del sistema de administración y monitorización del router Wi-Fi.*

## Tecnologías

| Componente | Tecnología |
|---|---|
| Interfaz | HTML5 y CSS |
| Lógica | JavaScript |
| Base de datos | MySQL |
| Hardware | Router Wi-Fi |
| Documentación | Markdown |
| Publicación | GitHub Pages |

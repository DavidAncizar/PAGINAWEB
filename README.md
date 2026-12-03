# Vanguard · Rockola web

Aplicación web para agregar videos a un catálogo, consultar el listado y explorar canciones recomendadas. El proyecto Java está dentro de [`Vanguard-main.zip`](Vanguard-main.zip).

## Tecnologías y estructura

- Java 8, Java EE y Maven para construir el archivo WAR.
- JSP para la portada, el formulario de registro, el listado y las recomendaciones.
- `SvVideo.java` procesa las operaciones sobre el catálogo. Usa serialización de Java para guardar datos en `Listademusica.data` dentro de la aplicación desplegada.

## Ejecutar en local

1. Descarga y extrae `Vanguard-main.zip`.
2. Con un JDK compatible con Java 8 y Maven, entra a la carpeta `Vanguard-main` y ejecuta `mvn clean package`.
3. Despliega `target/serializacion-1.0-SNAPSHOT.war` en un servidor compatible con Java EE 8.
4. Abre el contexto asignado, agrega un video de prueba y consulta el listado. El servidor necesita permiso de escritura para guardar el catálogo.

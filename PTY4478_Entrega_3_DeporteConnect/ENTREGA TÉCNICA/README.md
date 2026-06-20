# Deporte Connect

Deporte Connect es una aplicación móvil nativa diseñada para la gestión, organización y coordinación de actividades deportivas comunitarias. La plataforma permite a los usuarios registrarse, configurar perfiles basados en sus intereses deportivos y niveles de juego, buscar o filtrar partidos disponibles en su zona geográfica, inscribirse en eventos existentes o crear nuevas actividades, coordinando todos los detalles logísticos a través de un sistema de mensajería básico integrado en cada actividad.

## Integrantes del Equipo
* Catalina Pizarro
* Daniel Méndez
* Nicolás Diamond

## Arquitectura del Sistema
El sistema implementa una arquitectura cliente-servidor estructurada en tres capas principales:

1. Capa de Presentación (Frontend): Aplicación móvil desarrollada de forma nativa en Android Studio utilizando el lenguaje de programación Kotlin. Se encarga de la interfaz de usuario, la navegación fluida y el consumo asíncrono de servicios externos.
2. Capa de Negocio (Backend): API de tipo REST construida sobre el framework Spring Boot en Java. Alberga los controladores, servicios, la lógica de negocio central y la gestión estructurada de los datos.
3. Capa de Persistencia (Base de Datos): Motor relacional PostgreSQL alojado en la plataforma en la nube Supabase, encargado de resguardar de forma íntegra y segura toda la información transaccional del sistema.

La comunicación entre la aplicación móvil y el servidor backend se realiza mediante peticiones HTTP transportando payloads en formato JSON, mientras que el backend se comunica con la base de datos utilizando consultas SQL.

## Tecnologías Utilizadas
* Desarrollo Móvil: Android Studio e hilos de ejecución en Kotlin.
* Desarrollo de Servicios: Spring Boot para la exposición de la API REST.
* Gestión de Base de Datos: PostgreSQL administrado a través de Supabase.
* Gestión de Proyecto: Planificación ágil y asignación de requerimientos mediante Jira.
* Control de Versiones: Repositorio centralizado y gestión de ramas en GitHub.

## Requisitos de Instalación Mínimos
* Dispositivo móvil o emulador con Android 8.0 (API 26) o superior.
* Conexión activa a internet para la sincronización de datos con el Backend y Supabase.
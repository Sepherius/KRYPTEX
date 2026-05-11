<<<<<<< HEAD
﻿# KRYPTEX - Simulador Web de Concientizacion en Ciberseguridad

## Descripcion
Simulador web educativo y adaptativo para fortalecer la cultura de autoproteccion digital en estudiantes universitarios de Medellin, frente a amenazas como phishing y robo de credenciales.

**Proyecto:** Ingenieria de Software 2
**Estudiante:** Juan Diego Tamayo Rodriguez
**Docente:** Gloria Amparo Lora Patino
**Institucion:** Corporacion Universitaria Remington

## Tecnologias
- Java 17
- Spring Boot 3.5.1
- Spring Security + JWT
- Spring Data JPA + Hibernate
- PostgreSQL 16
- Maven

## Requisitos previos
- JDK 17 o superior
- PostgreSQL 16
- Maven 3.x

## Configuracion local

### 1. Clonar el repositorio
git clone https://github.com/TU_USUARIO/kryptex-backend.git
cd kryptex-backend

### 2. Crear la base de datos
Crear una base de datos en PostgreSQL llamada: kryptex_db

### 3. Configurar credenciales
Editar src/main/resources/application.properties con tu usuario y password de PostgreSQL

### 4. Ejecutar
./mvnw spring-boot:run

El servidor arranca en: http://localhost:8080

## Estructura del proyecto
- src/ - Codigo fuente Spring Boot
- docs/ - Artefactos de diseno y analisis
- bitacora/ - Registro semanal de avance
- docs/analisis/ - Artefactos de analisis (E1-E7)
- docs/diseno/ - Artefactos de diseno por fase
- docs/trazabilidad/ - Matrices de trazabilidad

## Estado del proyecto
- [x] Semana 1 - Estructura base y framework inicializado
- [ ] Semana 2 - Capa de datos y entidades JPA
- [ ] Semana 3 - Logica de negocio y CRUD
- [ ] Semana 4 - Tablas transaccionales
=======
# KRYPTEX
Simulador web educativo y adaptativo de concientizacion en ciberseguridad. Permite a estudiantes universitarios identificar ataques de phishing mediante simulaciones interactivas con retroalimentacion de IA. Desarrollado con Spring Boot, PostgreSQL y JWT.
>>>>>>> bd18adda8c33af0c4eb22951de9611a50a5a1488

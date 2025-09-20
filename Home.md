# UNIVERSIDAD PRIVADA DE TACNA

## FACULTAD DE INGENIERÍA  
### Escuela Profesional de Ingeniería de Sistemas

---

# Sistema web con integración de Machine Learning para la detección anticipada de keyloggers en instituciones educativas - 2025

**Curso:** Calidad y Pruebas de Software  
**Docente:** Ing. Patrick Cuadros Quiroga Rodríguez  

**Integrantes:**  
- Brant Antony Chata Choque (2019062886)  
- Sebastian Arce Bracamonte (2020067577)  

**Tacna – Perú**  
**2025**

---

## Documento de Visión  
**Versión 1.0**

---

## CONTROL DE VERSIONES

| Versión | Hecha por | Revisada por | Aprobada por | Fecha     | Motivo           |
|--------|-----------|--------------|---------------|-----------|------------------|
| 1.0    | SAB       | SAB          | SAB           | 20/08/2025| Primera versión  |

---

## ÍNDICE GENERAL

1. Introducción  
   1.1 Propósito  
   1.2 Alcance  
   1.3 Definiciones, Siglas y Abreviaturas  
   1.4 Referencias  
2. Visión General  
   2.1 Posicionamiento  
   2.2 Oportunidad de Negocio  
   2.3 Definición del Problema  
3. Descripción de los Interesados y Usuarios  
   3.1 Resumen de los Interesados  
   3.2 Resumen de los Usuarios  
   3.3 Entorno del Usuario  
4. Vista General del Proyecto  
   4.1 Perspectiva del Producto  
   4.2 Resumen de Capacidades  
   4.3 Suposiciones y Dependencias  
5. Características del Proyecto  
6. Restricciones  
7. Satisfacción al Cliente  
8. Rangos de Calidad  
9. Precedencia y Prioridad  
10. Otros Requerimientos del Producto  
11. Conclusiones  
12. Recomendaciones  

---

## 1. Introducción

### 1.1 Propósito

El propósito de este documento es proporcionar una visión detallada del sistema de detección de keyloggers que se está desarrollando. Esto incluye la justificación del proyecto, los objetivos a alcanzar y las expectativas de resultados. Se busca alinear los intereses de todas las partes involucradas, definir cómo funcionará el sistema y asegurar que satisfaga las necesidades de las instituciones educativas, mejorando su seguridad cibernética.

### 1.2 Alcance

El sistema se enfocará en:

- **Monitoreo en Tiempo Real:** Vigilancia continua de procesos y tráfico de teclado.
- **Detección Automática:** Algoritmos de ML para identificar patrones sospechosos.
- **Clasificación y Respuesta:** Cuarentena y alertas automáticas.
- **Interacción con Usuarios:** Interfaces intuitivas para todo tipo de usuarios.
- **Capacitación y Soporte:** Formación y asistencia técnica continua.

### 1.3 Definiciones, Siglas y Abreviaturas

- **ML:** Machine Learning  
- **C++:** Lenguaje de programación de bajo nivel  
- **Python:** Lenguaje de programación de alto nivel  
- **Keylogger:** Software malicioso para registrar teclas  
- **API Hook:** Técnica para interceptar funciones del sistema  

### 1.4 Referencias

- CISA (2020). *Guide to Keyloggers*
- Stojanovic, J. et al. (2021). *Machine Learning for Cybersecurity – A Systematic Review*, *International Journal of Information Security*, 20(5), 445–460.
- Smith, J. (2022). *Cybersecurity Best Practices for Educational Institutions*, *Educational Technology Magazine*, 22(3), 34–39.
- NIST (2018). *Framework for Improving Critical Infrastructure Cybersecurity*

---

## 2. Visión General

### 2.1 Posicionamiento

Este sistema se posiciona como una solución **proactiva**, **adaptativa** e **integrada** para instituciones educativas, ofreciendo:

- Detección en tiempo real con ML
- Aprendizaje continuo
- Interfaz intuitiva para usuarios no técnicos
- Integración con infraestructura existente

### 2.2 Oportunidad de Negocio

- Aumento de amenazas en entornos educativos
- Demanda creciente en ciberseguridad
- Posibilidad de modelo de negocio por suscripción
- Potencial para alianzas estratégicas

### 2.3 Definición del Problema

- Robo de información sensible
- Falta de concientización en seguridad
- Limitaciones de soluciones convencionales
- Impacto en reputación institucional

---

## 3. Descripción de los Interesados y Usuarios

### 3.1 Resumen de los Interesados

- **Administración Institucional**
- **Docentes y Personal Académico**
- **Personal de TI**
- **Estudiantes**
- **Proveedores de Tecnología**

### 3.2 Resumen de los Usuarios

- **Administrador de Seguridad**
- **Usuarios Finales (Docentes/Administrativos)**
- **Estudiantes (beneficiarios indirectos)**

### 3.3 Entorno del Usuario

- **Infraestructura tecnológica compatible**
- **Uso de plataformas digitales**
- **Cultura institucional respecto a la tecnología y ciberseguridad**

---

## 4. Vista General del Proyecto

### 4.1 Perspectiva del Producto

- Detección en tiempo real
- Algoritmos de ML
- Interfaz intuitiva
- Escalabilidad y extensibilidad
- Informes automáticos

### 4.2 Resumen de Capacidades

| Capacidad               | Descripción |
|-------------------------|-------------|
| Detección Proactiva     | ML en tiempo real |
| Automatización de Respuestas | Aislamiento y alertas |
| Análisis de Datos       | Métricas e insights |
| Capacitaciones Integradas | Módulos de formación |
| Documentación y Soporte | Manuales y asistencia técnica |

### 4.3 Suposiciones y Dependencias

- Supuestos: Infraestructura básica, disposición al cambio, rendimiento adecuado de ML  
- Dependencias: Mantenimiento continuo, colaboración institucional, formación

---

## 5. Características del Proyecto

- **Monitoreo Continuo**
- **Interfaz Amigable**
- **Adaptabilidad**
- **Reportes Personalizados**
- **Integración con herramientas existentes**

---

## 6. Restricciones

- Recursos tecnológicos limitados
- Necesidad de capacitación
- Presupuesto restringido
- Normativas legales
- Dependencia tecnológica

---

## 7. Satisfacción al Cliente

- **Encuestas periódicas**
- **Formación continua**
- **Retroalimentación activa**
- **Compromiso con mejoras continuas**

---

## 8. Rangos de Calidad

- **Confiabilidad:** 99% de disponibilidad  
- **Eficiencia:** Tiempo real sin sobrecargar CPU  
- **Seguridad:** Cifrado de logs, acceso restringido  
- **Mantenibilidad:** Código modular y documentado  
- **Usabilidad:** Interfaces intuitivas

---

## 9. Precedencia y Prioridad

| Código | Requerimiento                       | Prioridad  |
|--------|-------------------------------------|------------|
| RF01   | Captura de procesos activos         | Alta       |
| RF02   | Monitoreo de hooks de teclado       | Muy Alta   |
| RF03   | Análisis de tráfico de red          | Alta       |
| RF04   | Clasificación ML de procesos        | Muy Alta   |
| RF05   | Supresión automática de keyloggers  | Muy Alta   |
| RF06   | Reportes y métricas de detección    | Alta       |

---

## 10. Otros Requerimientos del Producto

- **Cumplimiento legal**
- **Formato de logs (JSON)**
- **Compatibilidad con Windows 10/11 (64-bit)**
- **Autenticación y cifrado (AES)**

---

## 11. Conclusiones

El sistema híbrido en **C++ y Python** con técnicas de **Machine Learning** representa una solución innovadora y eficiente contra amenazas cibernéticas como los keyloggers. Su enfoque proactivo fortalecerá la confianza digital en entornos educativos, cumpliendo requerimientos técnicos y de usabilidad.

---

## 12. Recomendaciones

- **Mantenimiento y actualización continua**
- **Capacitación periódica**
- **Auditorías de seguridad**
- **Fomentar una cultura de ciberseguridad**

---

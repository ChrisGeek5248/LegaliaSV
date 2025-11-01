\# \*\*Legalia Suite – Infraestructura Cloud (Evaluación Técnica)\*\*



\## 🧩 Descripción General

La aplicación \*\*Legalia Suite\*\* es un sistema jurídico en la nube basado en \*\*Java Spring Boot\*\*, con manejo de usuarios (Administrador, Coordinador, Abogado), repositorio de archivos y trazabilidad de casos.  

Se evalúan tres combinaciones de infraestructura orientadas a costos, escalabilidad y seguridad.



---



\## 🚀 \*\*Opción 1 – Heroku + Heroku Postgres + Amazon S3\*\*



\### \*\*Arquitectura\*\*

\- \*\*Backend:\*\* Java Spring Boot desplegado en un \*\*Heroku Dyno (Standard o Eco)\*\*.  

\- \*\*Base de Datos:\*\* \*\*Heroku Postgres Essential Tier\*\* (~1 GB).  

\- \*\*Almacenamiento:\*\* \*\*Amazon S3\*\* (repositorio de documentos).  

\- \*\*Dominio y SSL:\*\* Cloudflare o Namecheap.  

\- \*\*Logs:\*\* Papertrail integrado con Heroku.



\### \*\*Costos estimados\*\*

| Componente | Servicio | Costo (USD/mes) |

|-------------|-----------|----------------|

| Heroku Dyno | Contenedor Spring Boot | 25 – 50 |

| Heroku Postgres | DB 1 GB + backups | 5 – 9 |

| Amazon S3 | 5 GB almacenamiento | 2 – 5 |

| Dominio + SSL | Cloudflare/Route53 | 10 |

| Logs | Papertrail | 5 |

| \*\*Total estimado\*\* |  | \*\*≈ 45 – 75 USD/mes\*\* |



\### \*\*Ventajas\*\*

\- Despliegue inmediato sin administración compleja.  

\- Integración nativa Heroku ↔ PostgreSQL ↔ S3.  

\- Ideal para proyectos ligeros y medianos.



\### \*\*Desventajas\*\*

\- Escalabilidad limitada en planes bajos.  

\- Precio sube si aumentan los dynos o tamaño de base.



---



\## ☁️ \*\*Opción 2 – AWS (RDS Aurora Serverless + S3 + EC2 / Elastic Beanstalk)\*\*



\### \*\*Arquitectura\*\*

\- \*\*Backend:\*\* Java Spring Boot desplegado en \*\*AWS Elastic Beanstalk o EC2\*\*.  

\- \*\*Base de Datos:\*\* \*\*Amazon Aurora Serverless (PostgreSQL compatible)\*\*.  

\- \*\*Almacenamiento:\*\* \*\*Amazon S3\*\*.  

\- \*\*Monitoreo:\*\* CloudWatch.  

\- \*\*Seguridad:\*\* IAM Roles + HTTPS/SSL + backups automáticos.



\### \*\*Costos estimados\*\*

| Componente | Servicio | Costo (USD/mes) |

|-------------|-----------|----------------|

| EC2/Beanstalk | Contenedor Spring Boot | 25 – 40 |

| Aurora Serverless | PostgreSQL compatible | 15 – 40 |

| Amazon S3 | 5 GB + transferencias | 5 – 10 |

| CloudWatch + IAM | Monitoreo y roles | 5 |

| \*\*Total estimado\*\* |  | \*\*≈ 60 – 95 USD/mes\*\* |



\### \*\*Ventajas\*\*

\- Escalabilidad automática real.  

\- Alta disponibilidad y redundancia nativa.  

\- Integración completa con servicios AWS (S3, IAM, CloudWatch).



\### \*\*Desventajas\*\*

\- Curva de configuración más alta.  

\- Costos variables según tráfico.



---



\## 🌐 \*\*Opción 3 – Google Cloud (App Engine + Cloud SQL + Cloud Storage)\*\*



\### \*\*Arquitectura\*\*

\- \*\*Backend:\*\* Java Spring Boot desplegado en \*\*Google App Engine\*\* (Flex o Standard).  

\- \*\*Base de Datos:\*\* \*\*Cloud SQL (MySQL o PostgreSQL)\*\*.  

\- \*\*Almacenamiento:\*\* \*\*Google Cloud Storage (GCS)\*\*.  

\- \*\*Monitoreo:\*\* Stackdriver Logging \& Monitoring.



\### \*\*Costos estimados\*\*

| Componente | Servicio | Costo (USD/mes) |

|-------------|-----------|----------------|

| App Engine | Contenedor Spring Boot | 20 – 40 |

| Cloud SQL | PostgreSQL 1 vCPU / 10 GB | 10 – 25 |

| Cloud Storage | 5 GB + tráfico | 2 – 5 |

| Stackdriver | Logging / métricas | 5 |

| \*\*Total estimado\*\* |  | \*\*≈ 45 – 75 USD/mes\*\* |



\### \*\*Ventajas\*\*

\- Ecosistema unificado y moderno.  

\- Buen balance costo/seguridad.  

\- Ideal si se prevé uso de servicios Google (OAuth, Maps, Workspace).



\### \*\*Desventajas\*\*

\- Facturación más granular (por uso real).  

\- Menor soporte comunitario para Java que Heroku o AWS.



---



\## 🔐 \*\*Comparativa resumida\*\*



| Opción | Escalabilidad | Costo inicial | Complejidad | Ideal para |

|--------|----------------|----------------|--------------|-------------|

| \*\*Heroku + S3\*\* | Media | ⭐ Bajo | Muy baja | MVP, startups, despliegue rápido |

| \*\*AWS (Aurora)\*\* | Alta | ⭐⭐ Medio | Alta | Escalamiento y producción estable |

| \*\*Google Cloud SQL\*\* | Media-Alta | ⭐⭐ Medio | Media | Integración con entorno Google |



---



\## 🧭 \*\*Recomendación final\*\*



Para \*\*Legalia Suite\*\*, con una base de datos ligera (~5 usuarios, carga media):  

1\. \*\*Iniciar con Heroku + Postgres + S3\*\* → costo bajo, rápida implementación.  

2\. \*\*Escalar a AWS Aurora Serverless\*\* si crece la cantidad de casos y documentos.  

3\. Mantener arquitectura modular y roles en contenedores (Spring Boot + API REST + Cloud Storage).



---



\### ✍️ Autor

\*\*Informe técnico:\*\* Evaluación Cloud – \*Legalia Suite\*  

\*\*Fecha:\*\* Noviembre 2025  

\*\*Elaborado por:\*\* ChatGPT – Asesoría DevOps \& Cloud Architecture  

\# \*\*Legalia Suite – Infraestructura Cloud (Evaluación Técnica)\*\*



\## 🧩 Descripción General

La aplicación \*\*Legalia Suite\*\* es un sistema jurídico en la nube basado en \*\*Java Spring Boot\*\*, con manejo de usuarios (Administrador, Coordinador, Abogado), repositorio de archivos y trazabilidad de casos.  

Se evalúan tres combinaciones de infraestructura orientadas a costos, escalabilidad y seguridad.



---



\## 🚀 \*\*Opción 1 – Heroku + Heroku Postgres + Amazon S3\*\*



\### \*\*Arquitectura\*\*

\- \*\*Backend:\*\* Java Spring Boot desplegado en un \*\*Heroku Dyno (Standard o Eco)\*\*.  

\- \*\*Base de Datos:\*\* \*\*Heroku Postgres Essential Tier\*\* (~1 GB).  

\- \*\*Almacenamiento:\*\* \*\*Amazon S3\*\* (repositorio de documentos).  

\- \*\*Dominio y SSL:\*\* Cloudflare o Namecheap.  

\- \*\*Logs:\*\* Papertrail integrado con Heroku.



\### \*\*Costos estimados\*\*

| Componente | Servicio | Costo (USD/mes) |

|-------------|-----------|----------------|

| Heroku Dyno | Contenedor Spring Boot | 25 – 50 |

| Heroku Postgres | DB 1 GB + backups | 5 – 9 |

| Amazon S3 | 5 GB almacenamiento | 2 – 5 |

| Dominio + SSL | Cloudflare/Route53 | 10 |

| Logs | Papertrail | 5 |

| \*\*Total estimado\*\* |  | \*\*≈ 45 – 75 USD/mes\*\* |



\### \*\*Ventajas\*\*

\- Despliegue inmediato sin administración compleja.  

\- Integración nativa Heroku ↔ PostgreSQL ↔ S3.  

\- Ideal para proyectos ligeros y medianos.



\### \*\*Desventajas\*\*

\- Escalabilidad limitada en planes bajos.  

\- Precio sube si aumentan los dynos o tamaño de base.



---



\## ☁️ \*\*Opción 2 – AWS (RDS Aurora Serverless + S3 + EC2 / Elastic Beanstalk)\*\*



\### \*\*Arquitectura\*\*

\- \*\*Backend:\*\* Java Spring Boot desplegado en \*\*AWS Elastic Beanstalk o EC2\*\*.  

\- \*\*Base de Datos:\*\* \*\*Amazon Aurora Serverless (PostgreSQL compatible)\*\*.  

\- \*\*Almacenamiento:\*\* \*\*Amazon S3\*\*.  

\- \*\*Monitoreo:\*\* CloudWatch.  

\- \*\*Seguridad:\*\* IAM Roles + HTTPS/SSL + backups automáticos.



\### \*\*Costos estimados\*\*

| Componente | Servicio | Costo (USD/mes) |

|-------------|-----------|----------------|

| EC2/Beanstalk | Contenedor Spring Boot | 25 – 40 |

| Aurora Serverless | PostgreSQL compatible | 15 – 40 |

| Amazon S3 | 5 GB + transferencias | 5 – 10 |

| CloudWatch + IAM | Monitoreo y roles | 5 |

| \*\*Total estimado\*\* |  | \*\*≈ 60 – 95 USD/mes\*\* |



\### \*\*Ventajas\*\*

\- Escalabilidad automática real.  

\- Alta disponibilidad y redundancia nativa.  

\- Integración completa con servicios AWS (S3, IAM, CloudWatch).



\### \*\*Desventajas\*\*

\- Curva de configuración más alta.  

\- Costos variables según tráfico.



---



\## 🌐 \*\*Opción 3 – Google Cloud (App Engine + Cloud SQL + Cloud Storage)\*\*



\### \*\*Arquitectura\*\*

\- \*\*Backend:\*\* Java Spring Boot desplegado en \*\*Google App Engine\*\* (Flex o Standard).  

\- \*\*Base de Datos:\*\* \*\*Cloud SQL (MySQL o PostgreSQL)\*\*.  

\- \*\*Almacenamiento:\*\* \*\*Google Cloud Storage (GCS)\*\*.  

\- \*\*Monitoreo:\*\* Stackdriver Logging \& Monitoring.



\### \*\*Costos estimados\*\*

| Componente | Servicio | Costo (USD/mes) |

|-------------|-----------|----------------|

| App Engine | Contenedor Spring Boot | 20 – 40 |

| Cloud SQL | PostgreSQL 1 vCPU / 10 GB | 10 – 25 |

| Cloud Storage | 5 GB + tráfico | 2 – 5 |

| Stackdriver | Logging / métricas | 5 |

| \*\*Total estimado\*\* |  | \*\*≈ 45 – 75 USD/mes\*\* |



\### \*\*Ventajas\*\*

\- Ecosistema unificado y moderno.  

\- Buen balance costo/seguridad.  

\- Ideal si se prevé uso de servicios Google (OAuth, Maps, Workspace).



\### \*\*Desventajas\*\*

\- Facturación más granular (por uso real).  

\- Menor soporte comunitario para Java que Heroku o AWS.



---



\## 🔐 \*\*Comparativa resumida\*\*



| Opción | Escalabilidad | Costo inicial | Complejidad | Ideal para |

|--------|----------------|----------------|--------------|-------------|

| \*\*Heroku + S3\*\* | Media | ⭐ Bajo | Muy baja | MVP, startups, despliegue rápido |

| \*\*AWS (Aurora)\*\* | Alta | ⭐⭐ Medio | Alta | Escalamiento y producción estable |

| \*\*Google Cloud SQL\*\* | Media-Alta | ⭐⭐ Medio | Media | Integración con entorno Google |



---



\## 🧭 \*\*Recomendación final\*\*



Para \*\*Legalia Suite\*\*, con una base de datos ligera (~5 usuarios, carga media):  

1\. \*\*Iniciar con Heroku + Postgres + S3\*\* → costo bajo, rápida implementación.  

2\. \*\*Escalar a AWS Aurora Serverless\*\* si crece la cantidad de casos y documentos.  

3\. Mantener arquitectura modular y roles en contenedores (Spring Boot + API REST + Cloud Storage).



---



\### ✍️ Autor

\*\*Informe técnico:\*\* Evaluación Cloud – \*Legalia Suite\*  

\*\*Fecha:\*\* Noviembre 2025  

\*\*Elaborado por:\*\* ChatGPT – Asesoría DevOps \& Cloud Architecture  




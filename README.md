<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/header-dark.svg">
  <img src="./assets/header-light.svg" alt="Sebastián Hernández, Desarrollador de Software Junior. Backend Java e IA aplicada con Python. Buenos Aires." width="100%">
</picture>

[![Portfolio](https://img.shields.io/badge/Portfolio-00825a?style=for-the-badge)](https://sebastianhernandezdev.github.io/Portafolio/)
[![CV](https://img.shields.io/badge/CV-4da3ff?style=for-the-badge&logo=googledrive&logoColor=black)](https://drive.google.com/file/d/1BK8WNJN6CDipGsw7NvFm1BP3yZdrUt7z/view)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge)](https://www.linkedin.com/in/sebastian-david-hernandez-perez-dev/)
[![Email](https://img.shields.io/badge/Email-a77bff?style=for-the-badge&logo=gmail&logoColor=black)](mailto:ssshernandezperez@gmail.com)

</div>

## Sobre mí

Soy desarrollador de software junior en Buenos Aires. Construyo **APIs REST con Java y Spring Boot** seguras, probadas y listas para desplegar, y estoy sumando **Python e inteligencia artificial** a mi perfil.

- **Busco** mi primera oportunidad en desarrollo: presencial, híbrida o remota.
- **Estudio** Ingeniería en Informática en la UBA (CBC en curso).
- **Desarrollo hoy** AI Workflow Automation, un backend en Python para automatizar la carga de datos.

## Proyectos

### La Cafetalera | E-commerce full stack

<a href="https://lacafetalera.vercel.app/"><img src="./assets/lacafetalera.jpg" alt="Captura de la tienda La Cafetalera" width="100%"></a>

Tienda de café de origen creada por un **equipo de cinco personas con Scrum**. Lideré el aporte al frontend y, después del bootcamp, reestructuré el backend.

```mermaid
flowchart LR
    U([Cliente]) --> F[Frontend<br/>JavaScript + Bootstrap]
    F -->|JWT| S[Spring Security]
    S --> A[API REST<br/>Spring Boot 3]
    A -->|Compra transaccional| D[(MySQL / PostgreSQL)]
```

- **Seguridad:** login con JWT, roles y contraseñas con BCrypt.
- **Consistencia:** bloqueo pesimista para evitar la sobreventa en compras simultáneas.
- **Calidad:** pruebas de integración, CI con GitHub Actions e imagen Docker.

[![Demo](https://img.shields.io/badge/Ver_demo-19e6a1?style=flat-square&logo=vercel&logoColor=black)](https://lacafetalera.vercel.app/)
[![Swagger](https://img.shields.io/badge/Probar_API-85EA2D?style=flat-square&logo=swagger&logoColor=black)](https://lacafetalera-api.onrender.com/swagger-ui.html)
[![Backend](https://img.shields.io/badge/Backend-24292f?style=flat-square&logo=github)](https://github.com/SebastianHernandezDev/LaCafetaleraBackend)
[![Frontend](https://img.shields.io/badge/Frontend-24292f?style=flat-square&logo=github)](https://github.com/SebastianHernandezDev/LaCafetalera)

> La API usa un plan gratuito: la primera carga puede tardar uno o dos minutos.

### AI Workflow Automation | Python e IA, en curso

Backend que recibe documentos PDF y mensajes, los procesa en segundo plano y guarda datos estructurados en PostgreSQL. Lo desarrollo con Claude Code como asistente de programación.

```mermaid
flowchart LR
    I([PDF o mensaje]) --> A[API<br/>FastAPI]
    A --> Q[(Cola en<br/>PostgreSQL)]
    Q --> W[Worker<br/>Python]
    W -.-> L[Modelo de lenguaje<br/>próxima etapa]
    L -.-> R[(Datos<br/>estructurados)]
```

- [x] Modelo de datos y migraciones
- [x] Tipado estricto, análisis de código y CI
- [x] API REST con FastAPI
- [x] Worker con reintentos y cola de trabajos
- [ ] Integración con un modelo de lenguaje (hoy la extracción es simulada)
- [ ] Esquemas y validación de datos
- [ ] Docker completo

[![Código](https://img.shields.io/badge/Código-24292f?style=flat-square&logo=github)](https://github.com/SebastianHernandezDev/ai-workflow-automation)

## Tecnologías

| Área | Herramientas |
|---|---|
| **Backend** | ![Java](https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white) ![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white) ![Spring Security](https://img.shields.io/badge/Spring_Security-6DB33F?style=flat-square&logo=springsecurity&logoColor=white) ![JWT](https://img.shields.io/badge/JWT-24292f?style=flat-square&logo=jsonwebtokens) ![Hibernate](https://img.shields.io/badge/JPA_/_Hibernate-59666C?style=flat-square&logo=hibernate&logoColor=white) |
| **Datos** | ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white) ![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white) |
| **Calidad y entrega** | ![JUnit 5](https://img.shields.io/badge/JUnit_5-25A162?style=flat-square&logo=junit5&logoColor=white) ![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white) ![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white) ![Maven](https://img.shields.io/badge/Maven-C71A36?style=flat-square&logo=apachemaven&logoColor=white) ![Swagger](https://img.shields.io/badge/Swagger-85EA2D?style=flat-square&logo=swagger&logoColor=black) |
| **Frontend** | ![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black) ![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white) ![CSS](https://img.shields.io/badge/CSS-663399?style=flat-square&logo=css&logoColor=white) ![Bootstrap](https://img.shields.io/badge/Bootstrap-7952B3?style=flat-square&logo=bootstrap&logoColor=white) |
| **Aprendiendo ahora** | ![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white) ![Pydantic](https://img.shields.io/badge/Pydantic-E92063?style=flat-square&logo=pydantic&logoColor=white) ![pytest](https://img.shields.io/badge/pytest-0A9EDC?style=flat-square&logo=pytest&logoColor=white) ![Claude Code](https://img.shields.io/badge/Claude_Code-D97757?style=flat-square&logo=claude&logoColor=white) |

## Formación

| Estudio | Institución | Fecha |
|---|---|---|
| Ingeniería en Informática | Universidad de Buenos Aires (CBC) | En curso |
| Bootcamp Full Stack Java | Generation Colombia | Sep 2025 |
| Técnico en Sistemas | Formación vinculada al SENA | Nov 2022 |
| Fundamentos de Programación, módulo 1 | Misión TIC 2022, MinTIC y Universidad Tecnológica de Pereira | Dic 2021 |

**Idiomas:** español nativo, inglés A2 en mejora continua.

<div align="center">
<br>

**¿Tenés una búsqueda junior de backend, Java o Python?** [Escribime](mailto:ssshernandezperez@gmail.com)

</div>

<div align="center">
  <img src="assets/banner.svg" alt="Bookshop — Academic Java Web Application" width="100%" />

  <br />

  ![Java](https://img.shields.io/badge/Java-8-E76F00?style=flat-square&logo=openjdk&logoColor=white)
  ![Spring Boot](https://img.shields.io/badge/Spring_Boot-2.1.4-6DB33F?style=flat-square&logo=springboot&logoColor=white)
  ![Thymeleaf](https://img.shields.io/badge/Thymeleaf-3.0-005F0F?style=flat-square&logo=thymeleaf&logoColor=white)
  ![Hibernate](https://img.shields.io/badge/Hibernate-5.3-59666C?style=flat-square&logo=hibernate&logoColor=white)
  ![Maven](https://img.shields.io/badge/Maven-Build-C71A36?style=flat-square&logo=apachemaven&logoColor=white)

  **Full-stack Java web application · Academic team project · 2019**

</div>

## 📖 About the project

Bookshop is an online bookstore prototype developed as a collaborative university project in 2019. It combines server-side Java development, relational data modeling and dynamic web interfaces using the Spring ecosystem.

The repository preserves the original academic implementation, created before the adoption of modern generative AI development tools.

## ✦ Core functionality

| Feature | Description |
| --- | --- |
| Book catalog | Paginated listings, book details and configurable page size |
| Search & filtering | Author search and genre-based filtering |
| Ratings & favorites | Book ratings, average rating calculation and personal favorites |
| Shopping basket | Add and remove books, view an order summary |
| User accounts | Registration, login and role-aware interface components |
| Catalog management | Book, author and publisher management workflows |
| Currency display | Price formatting using predefined exchange rates |

## ⚙ Technology stack

| Layer | Technologies |
| --- | --- |
| Backend | Java 8, Spring Boot 2.1.4, Spring MVC |
| Persistence | Spring Data JPA, Hibernate 5.3, H2 in-memory database |
| Authentication | Spring Security 5.1 |
| Frontend | Thymeleaf 3, Bootstrap 4, HTML, CSS, jQuery |
| Build & testing | Maven, WAR packaging, JUnit 4 |

## ◈ Application architecture

The application follows a server-rendered Spring MVC architecture with controllers, JPA repositories, domain entities, DTOs and reusable Thymeleaf fragments. A service layer is partially implemented.

```mermaid
flowchart LR
    A[Browser] --> B[Spring MVC Controllers]
    B --> C[Spring Data JPA]
    C --> D[(H2 Database)]
    B --> E[Thymeleaf Views]
    E --> A
```

The relational model includes books, authors, genres, publishers, users, roles, favorites and ratings.

## ▶ Local development

Original requirements: JDK 8 and Apache Maven 3.x.

```bash
cd bookshop
mvn spring-boot:run
```

Default application address: `http://localhost:8080/`.

These commands reflect the original project configuration and have not been retested against current environments.

## Project status

Preserved for academic and portfolio purposes. This historical prototype is not production-ready: checkout is incomplete, dependencies are outdated, and authentication and authorization require security improvements before any public deployment.

---

<div align="center">

**Anna Martynova · AnchikM**

[Current portfolio](https://anchik.net/) · [LinkedIn](https://www.linkedin.com/in/martynova-anna/)

</div>

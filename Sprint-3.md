# Sprint 3
📅 September 4 – September 17

---

## 📝 Planned
### [Stefan Drljevic](https://github.com/Stefan-Dr)

*Spent most of the sprint on vacation*

- Collaborate on integrating **Docker Compose** into the project to enable centralized startup of all services.  
- Add **CurrencyService** to Docker Compose so it runs within the same setup, removing the need to manually start a separate image or container.  
- Add **IdentityServer** to the repository as a centralized service for authentication and authorization.

### [Milos Obrenovic](https://github.com/misikori)

- Implement core Budget domain logic and persistence layer
- Expose CRUD operations and prepare API endpoints

### [Marko Radosavljevic](https://github.com/Markic01)

- Collaborate with Milos on Identity Service architecture and implementation approach
- Integrate SwaggerUI for Identity Service to improve API testing capabilities
- Implement database migrations for Identity Service data models

### [Lazar Kracunovic](https://github.com/kracunovic92)

- Build routing system (public/private routes with role guards).
- Test protected route access and basic UI states for authenticated users.
- Frontend core architecture with working login and navigation.

---

## ✅ Done
### [Stefan Drljevic](https://github.com/Stefan-Dr)

- Added Dockerfiles for my service components.
- Collaborated with a colleague to create a shared `docker-compose.yml`, enabling centralized startup of all services.
- Discussed ideas for further development with team members.
- Conducted code reviews for several pull requests.

### [Milos Obrenovic](https://github.com/misikori)

- Implemented Budget Service with full CRUD functionality and EF Core integration
- Added gRPC communication setup for inter-service calls
- Created DTOs, validation, and controller endpoints
- Budget Service production-ready for integration with other components

### [Marko Radosavljevic](https://github.com/Markic01)

- Coordinated with Milos on Identity Service development and established task division
- Successfully integrated SwaggerUI into Identity Service for enhanced API documentation and testing
- Implemented and configured database migrations for Identity Service schema management

### [Lazar Kracunovic](https://github.com/kracunovic92)

- Built routing system (public/private routes with role guards).
- Tested protected route access and basic UI states for authenticated users.
- Frontend core architecture with working login and navigation.
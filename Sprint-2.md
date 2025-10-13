# Sprint 2
📅 August 21 – September 3

## Goals
- Have an implemented **Currency Service** that can be used by other services to test and validate their functionalities once developed 

---

## 📝 Planned
### [Stefan Drljevic](https://github.com/Stefan-Dr)

- Implement **Currency.API** to fetch and store currency rates.
- Complete **Currency.GRPC** server implementation.

### [Milos Obrenovic](https://github.com/misikori)

- Create repositories and implement CI/CD pipeline
- Containerize all services with Docker and Compose for local orchestration

### [Marko Radosavljevic](https://github.com/Markic01)

- Coordinate with team on Currency Service integration requirements
- Review Currency Service implementation for architecture compliance
- Validate service contracts and API specifications

### [Lazar Kracunovic](https://github.com/kracunovic92)

- Implement data caching and persistence for quotes, candles, and metadata.
- Create unified API responses for portfolio service consumption
- Validate connection stability and performance of live market data

---

## ✅ Done
### [Stefan Drljevic](https://github.com/Stefan-Dr)

- Implemented `Currency.API` **REST API** with endpoints for retrieval, conversion, and updates; rates fetched on startup from external API and stored in Redis.
- Implemented `Currency.GRPC` **gRPC service** with contracts and server logic to read from Redis and provide internal conversion/currency data.
- Fixed `Currency.Common` by changing classes from internal to public for cross-project usage.
- Optimized Redis storage by moving from per-user rates to a single global rates list, improving consistency and scalability.

### [Milos Obrenovic](https://github.com/misikori)

- Configured GitHub Actions for automated build, test, and format checks
- Added Dockerfiles for all microservices and created Docker Compose setup
- Introduced pre-commit hooks for .NET formatting and gitlint

### [Marko Radosavljevic](https://github.com/Markic01)

- Synchronized with team on Currency Service architecture and project integration
- Conducted detailed code review of Stefan's Currency Service PR and identified several issues
- Validated service implementation against agreed specifications and standards

### [Lazar Kracunovic](https://github.com/kracunovic92)

- Validated connection stability and performance of live market data.
- Integrated logging and error handling for all vendor calls.
- Added data normalization layer (DTO → Entity → Domain).
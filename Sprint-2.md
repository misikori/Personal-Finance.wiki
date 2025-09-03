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

-
-
-

### [Marko Radosavljevic](https://github.com/Markic01)

-
-
-

### [Lazar Kracunovic](https://github.com/kracunovic92)

-
-
-

---

## ✅ Done
### [Stefan Drljevic](https://github.com/Stefan-Dr)

- Implemented `Currency.API` **REST API** with endpoints for retrieval, conversion, and updates; rates fetched on startup from external API and stored in Redis.
- Implemented `Currency.GRPC` **gRPC service** with contracts and server logic to read from Redis and provide internal conversion/currency data.
- Fixed `Currency.Common` by changing classes from internal to public for cross-project usage.
- Optimized Redis storage by moving from per-user rates to a single global rates list, improving consistency and scalability.

### [Milos Obrenovic](https://github.com/misikori)

-
-
-

### [Marko Radosavljevic](https://github.com/Markic01)

-
-
-

### [Lazar Kracunovic](https://github.com/kracunovic92)

-
-
-
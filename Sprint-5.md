# Sprint 5
📅 October 2 – October 15

---

## 📝 Planned
### [Stefan Drljevic](https://github.com/Stefan-Dr)

- Implement integration with **RabbitMQ** as message broker  
- Assist with **Budget Service** publisher implementation  
- Create a **Report Service** that consumes messages from RabbitMQ  
- Implement **consumer logic** in Report Service for `TransactionsReportEvent`  
- Extend **docker-compose** configuration for RabbitMQ and Report Service  
- Write and improve **README documentation** for new and existing services  
- Perform **code reviews** and provide feedback on team pull requests  


### [Milos Obrenovic](https://github.com/misikori)

- Connect frontend with backend APIs and finalize deployment
- Fix known issues, improve UI, and ensure stable authentication flow
- Implement RabbitMQ messaging for async workflows (e.g., reports).

### [Marko Radosavljevic](https://github.com/Markic01)

- Integrate Portfolio Service with Budget Service for complete financial tracking
- Connect Portfolio Service with frontend for user interface functionality
- Finalize project integration and prepare for deployment
- Complete project wrap-up activities and documentation

### [Lazar Kracunovic](https://github.com/kracunovic92)

- Complete recommendations, portfolio summary, and distribution charts using real data.
- Integrate with other backend services (budget, transactions).
- End-to-end working system combining MarketGateway backend and React frontend.

---

## ✅ Done
### [Stefan Drljevic](https://github.com/Stefan-Dr)

- **RabbitMQ integrated**
  - Added service and queues in `docker-compose`
  - Defined `IntegrationBaseEvent` and `TransactionsReportEvent`
  - Fixed Currency.API endpoint (`localhost:8002`)  

- **Report Service implemented**
  - Consumes RabbitMQ messages and generates **PDF reports** using QuestPDF  
  - Stores reports locally (`./reports` via Docker volume)  

- **Documentation**
  - Helped a teammate add a detailed **README** with setup, payload example, and architecture overview  

- Helped with event publishing and reviewed PRs 

### [Milos Obrenovic](https://github.com/misikori)

- Performed final bug fixes and refinements
- Integrated frontend with backend services
- Fixed known bugs with Budget Service
- Added RabbitMQ Publisher for report generation and coordinated with Stefan for deploying

### [Marko Radosavljevic](https://github.com/Markic01)

- Completed integration between Portfolio and Budget services for unified financial tracking
- Tested and fixed bugs in the frontend after integration
- Reviewed and provided feedback on frontend pull request
- Updated project documentation, including a detailed `README.md` file

### [Lazar Kracunovic](https://github.com/kracunovic92)

- Integrated with other backend services (budget, transactions).
- End-to-end working system combining MarketGateway backend and React frontend.
- Conducted final testing, optimizations, and deployment readiness checks.
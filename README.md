![Behruz Toshpulatov, backend developer. Order events progress through payment to notification.](./assets/backend-profile.svg)

**Tashkent, Uzbekistan · Open to backend engineering roles**

[LinkedIn](https://linkedin.com/in/behruzdeveloper) · [Email](mailto:behruzdev0000@gmail.com) · [Telegram](https://t.me/behruzdeveloper) · [Instagram](https://www.instagram.com/behruzdeveloper/)

I build APIs with NestJS and PostgreSQL. My projects cover access control, transaction boundaries and services that communicate through events.

## Selected projects

### [Order, Payment & Notification Services](https://github.com/BehruzDev0000/microservices)

Three NestJS services communicate through RabbitMQ. Each service owns its PostgreSQL database, and Docker Compose starts the local infrastructure.

**Start here** · [Architecture and setup](https://github.com/BehruzDev0000/microservices#architecture) · [Walk through an order, payment and notification](https://github.com/BehruzDev0000/microservices#test-complete-order-flow)

### [Airways Booking API](https://github.com/BehruzDev0000/airways)

A REST API for flights, seats and tickets. When two requests try to book the same seat, a PostgreSQL row lock serializes the writes. The ticket, balance debit and ledger entry are committed in one transaction. An integration test checks that only one ticket and one charge are created.

**Start here** · [Run the API and open Swagger](https://github.com/BehruzDev0000/airways#run-locally) · [Read the booking integration test](https://github.com/BehruzDev0000/airways/blob/main/test/tickets.e2e-spec.ts)

### [ERP Dashboard](https://github.com/BehruzDev0000/ERPFront)

A React and TypeScript admin dashboard connected to a NestJS and PostgreSQL backend. The dashboard source and demo are public. The backend repository is private.

**Start here** · [View the frontend source](https://github.com/BehruzDev0000/ERPFront) · [Open the dashboard demo](https://erp-front-flame.vercel.app)

## Technical toolkit

| Area | Tools and practices |
| --- | --- |
| API development | Node.js, TypeScript, NestJS, REST, Swagger/OpenAPI |
| Data | PostgreSQL, Sequelize, relational modeling, transactions |
| Messaging & development | RabbitMQ, Docker Compose |
| Verification | Jest, Supertest, PostgreSQL integration tests, GitHub Actions |

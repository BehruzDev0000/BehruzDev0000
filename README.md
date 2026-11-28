<picture>
  <source media="(prefers-reduced-motion: reduce)" srcset="./assets/backend-hero.png">
  <img src="./assets/backend-hero.gif" alt="Behruz Toshpulatov, full-stack developer. Three data blocks orbit a central server." width="920" height="294">
</picture>

**Tashkent, Uzbekistan · Open to full-stack, frontend and backend roles**

<a href="https://linkedin.com/in/behruzdeveloper"><img src="./assets/linkedin.svg" alt="LinkedIn" height="33"></a>
<a href="mailto:behruzdev0000@gmail.com"><img src="./assets/email.svg" alt="Email" height="33"></a>
<a href="https://t.me/behruzdeveloper"><img src="./assets/telegram.svg" alt="Telegram" height="33"></a>
<a href="https://www.instagram.com/behruzdeveloper/"><img src="./assets/instagram.svg" alt="Instagram" height="33"></a>

I build web applications across the stack, from React and Next.js interfaces to NestJS APIs and PostgreSQL databases. My projects include admin dashboards, localized interfaces, booking transactions and event-driven services.

![Full-stack toolkit: React, Next.js, NestJS, PostgreSQL and RabbitMQ](./assets/toolkit.svg)

## Selected projects

### [ERP Dashboard](https://github.com/BehruzDev0000/ERPFront)

A React and TypeScript admin dashboard built with Vite and Ant Design. Redux Toolkit manages shared client state, and TanStack Query handles requests to the NestJS backend.

**Start here** · [View the frontend source](https://github.com/BehruzDev0000/ERPFront) · [Open the dashboard demo](https://erp-front-flame.vercel.app)

### [Order, Payment & Notification Services](https://github.com/BehruzDev0000/microservices)

Three NestJS services communicate through RabbitMQ. Each service owns its PostgreSQL database, and Docker Compose starts the local infrastructure.

**Start here** · [Architecture and setup](https://github.com/BehruzDev0000/microservices#architecture) · [Walk through an order, payment and notification](https://github.com/BehruzDev0000/microservices#test-complete-order-flow)

### [Airways Booking API](https://github.com/BehruzDev0000/airways)

A REST API for flights, seats and tickets. When two requests try to book the same seat, a PostgreSQL row lock serializes the writes. The ticket, balance debit and ledger entry are committed in one transaction. An integration test checks that only one ticket and one charge are created.

**Start here** · [Run the API and open Swagger](https://github.com/BehruzDev0000/airways#run-locally) · [Read the booking integration test](https://github.com/BehruzDev0000/airways/blob/main/test/tickets.e2e-spec.ts)

### [Exam Practice App](https://github.com/BehruzDev0000/exam)

A Next.js and TypeScript frontend that uses Tailwind CSS, Radix UI, next-intl and TanStack Query.

## Technical toolkit

| Area | Tools and practices |
| --- | --- |
| Frontend | React, Next.js, TypeScript, Vite, Tailwind CSS, Ant Design, Radix UI |
| Client state and data | Redux Toolkit, TanStack Query, next-intl |
| API development | Node.js, TypeScript, NestJS, REST, Swagger/OpenAPI |
| Data | PostgreSQL, Sequelize, relational modeling, transactions |
| Messaging & development | RabbitMQ, Docker Compose |
| Verification | Jest, Supertest, PostgreSQL integration tests, GitHub Actions |

## More code

- [Hospital Management API](https://github.com/BehruzDev0000/Hospital) — NestJS API for patient records and appointments.
- [JS-Todo](https://github.com/BehruzDev0000/JS-Todo) — JavaScript application with a Vercel API.

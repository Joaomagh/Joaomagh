# João Pedro Magalhães

**Java Full Stack Developer** (Spring Boot and Angular) · Fortaleza, Brazil (UTC-3) · open to junior roles, remote or local

[Portfolio](https://joaomagh.pages.dev/en/) · [LinkedIn](https://linkedin.com/in/joaomagh) · [joaomagdev@gmail.com](mailto:joaomagdev@gmail.com)

## Projects

### ingressos.dev: ticketing for tech events
[Live demo](https://ingressos.138-2-243-253.sslip.io) · [Code](https://github.com/Joaomagh/ingressos)

The last seat cannot be sold twice: a conditional `UPDATE` lets the database decide. A [test](https://github.com/Joaomagh/ingressos/blob/main/backend/src/test/java/dev/ingressos/pedidos/PedidoIT.java) sends 40 concurrent buyers after 5 seats and checks that exactly 5 get one.

Java 21 · Spring Boot 4 · PostgreSQL · Angular 22 · Testcontainers · Playwright

### CredPay: billing for freelancers and small businesses
[Live demo](https://credpay.joaomagdev.workers.dev) · [Code](https://github.com/Joaomagh/credpay)

Retrying a request with the same idempotency key does not create a duplicate charge. It also offers a simulated payment API that ingressos.dev consumes.

Java 21 · Spring Boot 4 · Spring Security · PostgreSQL · Angular 22

### PetDoc: digital vaccination records for pets
[Live demo](https://petdoc.138-2-243-253.sslip.io) · [Code](https://github.com/Joaomagh/petdoc)

Built by a team of three as our capstone project. I later moved it on my own to an Angular frontend, deployed it to Oracle Cloud and added end-to-end tests to CI. Try it without signing up.

Java 21 · Spring Boot 3 · PostgreSQL · Angular 22 · Docker

## Experience

**Java Developer, Ceará State Court of Justice (TJCE)**, 2026, remote
- Cut a slow delete operation from 82.9 s to under 0.5 s in local tests.
- Added support for Brazil's new alphanumeric company ID (CNPJ) in 3 systems.
- Built REST APIs and screens with Spring Boot and Angular, and maintained Java EE applications.

## Education

B.Sc. in Computer Science, University of Fortaleza (UNIFOR), 2026

## Stack

Java, Spring Boot, Java EE, SQL (PostgreSQL, Oracle), REST APIs, Angular, TypeScript, JUnit, Docker, GitHub Actions, Jenkins

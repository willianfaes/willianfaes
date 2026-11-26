# Java backend developer. Spring Boot, Kafka, AWS, and the tests to prove it.

  Open to Java backend roles. Based in Turin, Italy, open to relocating within the EU
  (EU citizen, no visa required).

  ## What I built

  **[events-manager-api](https://github.com/willianfaes/events-manager-api)**: an event
  registration API, live on AWS. → [Try the live
  demo](https://events.williansoares.dev/swagger-ui.html)

  - 200 users racing for the last 50 spots: exactly 50 get in, and a load test checks it.
  - Every registration publishes a Kafka message through a transactional outbox, consumed by
    [events-notification-service](https://github.com/willianfaes/events-notification-service).
  - Infrastructure in Terraform; every merge to `main` is tested and deployed by GitHub
  Actions.

## Worth a look

- [Why one EC2](https://github.com/willianfaes/events-manager-api/blob/main/ARCHITECTURE.md#why-one-ec2): what a production setup would add, and why this one doesn't.
- [Decisions and trade-offs](https://github.com/willianfaes/events-manager-api/blob/main/ARCHITECTURE.md#decisions-and-trade-offs): what each choice costs.
- [Testing strategy](https://github.com/willianfaes/events-manager-api/blob/main/ARCHITECTURE.md#testing-strategy): what each layer proves, from concurrency races to mutation testing.

  ## How I work

  Business rules start as Given/When/Then cases, tests come before the code, and every
  change is a small pull request with CI. Each design decision is written down with the
  trade-off it costs.

![Java 21](https://img.shields.io/badge/Java_21-2b2b2b?style=flat&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-2b2b2b?style=flat&logo=springboot&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-2b2b2b?style=flat&logo=postgresql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-2b2b2b?style=flat&logo=redis&logoColor=white)
![Kafka](https://img.shields.io/badge/Kafka-2b2b2b?style=flat&logo=apachekafka&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2b2b2b?style=flat&logo=docker&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-2b2b2b?style=flat)
![Terraform](https://img.shields.io/badge/Terraform-2b2b2b?style=flat&logo=terraform&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2b2b2b?style=flat&logo=githubactions&logoColor=white)

  [LinkedIn](https://www.linkedin.com/in/willianfaes)

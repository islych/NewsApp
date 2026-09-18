# NewsApp

NewsApp is a Spring Boot REST application for publishing, importing and interacting with news articles. It combines a conventional secured backend with external news ingestion and AI-generated summaries.

## What it demonstrates

- REST endpoints for articles, users, comments, likes and saved articles
- Registration and login secured with Spring Security and JWT
- Role-aware administration and journalist workflows
- Top-headline and search integration with NewsAPI
- Article summarization through Hugging Face's `facebook/bart-large-cnn` model
- Persistence with Spring Data JPA and MySQL

## Architecture

```text
HTTP clients
    |
Controllers (auth, articles, interactions, external news)
    |
Services (business rules, NewsAPI, AI summarization)
    |
Repositories (Spring Data JPA)
    |
MySQL

External integrations: NewsAPI + Hugging Face Inference API
```

## Technology stack

- Java 21 and Spring Boot 4
- Spring Web MVC, Spring Security and JWT
- Spring Data JPA and MySQL
- Maven
- NewsAPI
- Hugging Face Inference API

## Local setup

### Prerequisites

- Java 21
- MySQL
- A NewsAPI key
- A Hugging Face access token with inference permissions

### Configuration

Create a MySQL database or keep the default `news_app` database name, then provide configuration through environment variables:

| Variable | Purpose | Required |
| --- | --- | --- |
| `DB_URL` | JDBC connection URL | No; a localhost default is provided |
| `DB_USERNAME` | MySQL username | No; defaults to `root` |
| `DB_PASSWORD` | MySQL password | Yes when the database requires one |
| `NEWS_API_KEY` | NewsAPI access key | Yes for external news endpoints |
| `HUGGINGFACE_API_KEY` | Hugging Face access token | Yes for AI summaries |

Never commit real credentials to the repository.

### Run

```bash
git clone https://github.com/islych/NewsApp.git
cd NewsApp
./mvnw spring-boot:run
```

On Windows, use `mvnw.cmd spring-boot:run`.

## Main API areas

| Path | Responsibility |
| --- | --- |
| `/auth` | Registration, login and current-user access |
| `/articles` | Article creation, editing, browsing and AI summaries |
| `/news` | NewsAPI headlines and search |
| `/comments` | Article comments |
| `/likes` | Article reactions |
| `/saved-articles` | Personal saved-article collection |
| `/admin` | Administrative statistics |

This is an academic project. Production deployment would require stricter secret management, database migrations and operational monitoring.


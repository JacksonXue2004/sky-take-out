# Sky Take-Out

A food-ordering platform with a customer app and a merchant portal. Customers browse the menu, fill a cart, and place and pay for an order; merchants get a real-time alert and accept, deliver and complete it.

## Architecture

```mermaid
flowchart LR
    customer["Customer app<br/>React :3000"] -->|"/user/*"| backend
    merchant["Merchant portal<br/>React :8081"] -->|"/api/* → /admin/*"| backend
    stripe["Stripe"] -->|"signed webhook<br/>/notify/stripe"| backend
    backend["Spring Boot<br/>:8080"] --> mysql[("MySQL 8")]
    backend --> redis[("Redis 7<br/>menu cache")]
    backend -.->|"WebSocket alerts"| merchant
    worker["RefundWorker<br/>every 10 s"] -->|"refund + Idempotency-Key"| stripe
    worker --- mysql
    actuator["Actuator :9090<br/>health, metrics"] --- backend
```

| Part | Directory | Role |
| --- | --- | --- |
| Customer app | `sky-frontend-user/` | React 19, TypeScript, Vite, Zustand, Tailwind CSS. Menu, cart, checkout and orders |
| Merchant portal | `sky-frontend-admin/` | React 18, TypeScript, Vite, Ant Design, ECharts. Menu management, orders with WebSocket alerts, reports |
| Backend | `sky-server/`, `sky-common/`, `sky-pojo/` | Java 8, Spring Boot 2.7, MyBatis, JWT, WebSocket, Resilience4j. REST APIs, MySQL, the Redis menu cache, Stripe payments and refunds |
| Database scripts | `docker/mysql/init/` | Schema and demo menu, loaded when the database is first created |
| Deployment | `deploy/`, `render.yaml`, `vercel.json` files | Render, Vercel and TiDB Cloud setup, and scripts for a single VM |

Each React app is served by Nginx, which proxies API calls to the backend. The backend and its management port are not published outside Docker.

## Getting started

Requirements: Git, and Docker with Compose.

1. Clone the repository and create the environment file:

   ```bash
   git clone https://github.com/JacksonXue2004/sky-take-out.git
   cd sky-take-out
   cp .env.docker.example .env
   ```

   Replace every `replace-with-...` value in `.env`.

2. Start the stack:

   ```bash
   docker compose up -d --build
   ```

3. Open the apps once the backend is healthy (`docker compose ps`). Checkout simulates the payment locally, so no card is needed.

   | App | URL | Sign in |
   | --- | --- | --- |
   | Customer app | http://localhost:3000 | Register in the app |
   | Merchant portal | http://localhost:8081 | `admin` / `123456` |

## Deployment

The project deploys for free on Vercel (both React apps), Render (backend and Redis) and TiDB Cloud (MySQL-compatible database), or on a single VM. [docs/DEPLOY.md](docs/DEPLOY.md) has the steps for both.

<div align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:1F6FEB,100:58A6FF&height=180&section=header&text=Antonio%20David&fontSize=48&fontColor=ffffff&animation=fadeIn&fontAlignY=38&desc=Desarrollador%20Backend%20y%20Cloud&descAlignY=58&descSize=18" width="100%" alt="Antonio David · Desarrollador Backend y Cloud" />
</div>

<div align="center">

España · Remoto

Construyo backends orientados a eventos en GCP e integro pagos, CRM y e-commerce,<br/>
con reintentos, idempotencia y colas de mensajes fallidos, para que los errores se gestionen en vez de perderse.

[**Portfolio**](https://admaal.com) · [**LinkedIn**](https://linkedin.com/in/admaal) · [**Email**](mailto:admaal96@gmail.com)

</div>

---

## Lo que he llevado a producción

- **Servicio de suscripciones orientado a eventos en GCP**: diseñado y construido en solitario, de principio a fin. Pub/Sub con OIDC y DLQ, workers en Cloud Run con reintentos idempotentes y alertas de Cloud Monitoring a Google Chat. **El 99 % de los eventos se procesa sin intervención manual.**
- **Integración e-commerce ↔ plataforma de clases ↔ CRM** (PHP 8, WooCommerce): cubre todo el ciclo de vida de la suscripción, con idempotencia, recuperación de trabajos fallidos y roles y permisos.
- **Infraestructura como código** con Terraform: una cuenta de servicio por servicio en IAM, Secret Manager y entornos de staging y producción separados.
- **Calidad medida**: tests de aceptación en Gherkin, mutation testing con Stryker (umbral del 75 %) y gates de cobertura y lint en CI.

## Proyectos destacados

| Proyecto | Qué demuestra | Stack |
| --- | --- | --- |
| **[Resolvo](https://github.com/Admaal/Resolvo)** · [demo](https://resolvo-6lc.pages.dev) | Helpdesk B2B multi-tenant. La IA redacta respuestas que **citan sus fuentes** (RAG) y una persona siempre las aprueba. Las evals se ejecutan contra el modelo real en CI. | Java 21 · Spring Boot · Angular · PostgreSQL/pgvector · Gemini |
| **[Nexus Platform](https://github.com/Admaal/nexus-platform)** · [demo](https://nexus-store-nu.vercel.app) | Tienda y seguimiento de flota. Un outbox transaccional alimenta una cola y un worker idempotente procesa con backoff y DLQ. El progreso se ve en directo. | React · TypeScript · Supabase · pgmq · pgTAP · Playwright |
| **[PropTech](https://github.com/Admaal/PropTech)** · [demo](https://proptech-web-kappa.vercel.app) | SaaS inmobiliario multi-tenant aislado con RLS, con mapa interactivo y análisis de riesgo asíncrono de PDFs con IA vía MCP. | Next.js · Express · PostGIS · MCP · Terraform · Cloud Run |

Todos los proyectos tienen demo pública, CI y decisiones de arquitectura documentadas (ADRs).

## Stack

<div align="center">

**Backend**<br/>
<img src="https://skillicons.dev/icons?i=nodejs,ts,java,spring,express,php,postgres,supabase&perline=8" alt="Node.js, TypeScript, Java, Spring Boot, Express, PHP, PostgreSQL, Supabase" />

**Cloud y DevOps**<br/>
<img src="https://skillicons.dev/icons?i=gcp,terraform,docker,githubactions,vercel&perline=5" alt="GCP, Terraform, Docker, GitHub Actions, Vercel" />

**Frontend**<br/>
<img src="https://skillicons.dev/icons?i=react,angular,nextjs,tailwind&perline=4" alt="React, Angular, Next.js, Tailwind CSS" />

</div>

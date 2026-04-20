```mermaid
graph TB
    subgraph "Development Environment"
        Dev[Developer] -->|Local Dev| Herd[Laravel Herd]
        Herd --> PHP[PHP 8.4]
        Herd --> PG[PostgreSQL 18]
        Herd --> Redis[Redis Docker]
        Dev -->|Code| Git[Git Repository]
    end

    subgraph "CI/CD Pipeline"
        Git -->|Push to Main| GitHub[GitHub Actions]
        GitHub -->|Build| Composer[Composer Install]
        GitHub -->|Assets| Vite[Vite Compilation]
        GitHub -->|Deploy| Forge[Laravel Forge]
    end

    subgraph "Production Infrastructure"
        Forge -->|Production| AWS1[AWS Server 1<br/>zatiqeasy-backend-01]
        Forge -->|Production| AWS2[AWS Server 2<br/>zatiqeasy-backend-02]
        Forge -->|Staging| Contabo[Contabo Server<br/>Staging]

        AWS1 --> Octane[Laravel Octane]
        AWS2 --> Octane
        Contabo --> Octane

        Octane --> Frankenphp[Frankenphp<br/>HTTP/2 & HTTP/3]
    end

    subgraph "Storage & CDN"
        Octane -->|Upload| S3[AWS S3<br/>zatiq-receipt-printer<br/>ap-south-1]
        Octane -->|Assets| R2[Cloudflare R2<br/>zatiqeasy-assets-prod]
        R2 --> CloudFront[AWS CloudFront<br/>assets.zatiqeasy.com]
    end

    subgraph "Database Layer"
        AWS1 -->|Primary| PGMain[(PostgreSQL<br/>Primary)]
        AWS2 -->|Read| PGReplica[(PostgreSQL<br/>Read Replicas)]
    end

    subgraph "Cache & Queue"
        AWS1 -->|Cache/Queue| RedisProd[Redis Production]
        AWS2 -->|Cache/Queue| RedisProd
        RedisProd --> Workers[Queue Workers<br/>3 retries, 1h timeout]
    end

    subgraph "External Services"
        Octane -->|SMS| SMS[BulkSMSBD]
        Octane -->|Email| Zepto[ZeptoMail]
        Octane -->|Push| FCM[Firebase Cloud Messaging]
        Octane -->|Alerts| Telegram[Telegram Bot]

        Octane -->|Payments| SSL[SSLCommerz]
        Octane -->|Payments| bKash[bKash]
        Octane -->|Payments| Nagad[Nagad]
        Octane -->|Payments| Stripe[Stripe]
        Octane -->|Payments| Aamar[aamarPay]
    end

    subgraph "Monitoring & Backup"
        Octane --> Telescope[Laravel Telescope<br/>Dev/Staging Only]
        Octane --> Logs[Daily Logs]
        Octane --> Ignition[Spatie Ignition<br/>Local Dev]

        PGMain -->|Backup| SpatieBackup[Spatie Laravel Backup]
        Octane -->|Files Backup| SpatieBackup
        SpatieBackup -->|Store| BackupS3[S3/R2 Cloud Storage]
    end

    subgraph "Domains & Routing"
        Frankenphp -->|easybill.zatiq.tech| ProdDomain[Production Domain<br/>Load Balanced]
        Frankenphp -->|api.stg-7f91c2| StagingDomain[Staging Domain]
    end

    style Dev fill:#e1f5fe
    style GitHub fill:#f3f9ff
    style AWS1 fill:#d4edda
    style AWS2 fill:#d4edda
    style Contabo fill:#fff3cd
    style PGMain fill:#d1ecf1
    style RedisProd fill:#f8d7da
    style Octane fill:#e7f3ff
    style S3 fill:#ffe8cc
    style CloudFront fill:#ffe8cc
```

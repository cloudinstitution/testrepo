# testrepo

flowchart LR
    U[User Browser] -->|HTTPS jde.ritehite.com| DNS[RiteHite DNS]
    DNS --> ALB[Application Load Balancer]

    ALB --> L1[Listener: SSO route\nOIDC auth enabled]

    L1 -->|Unauthenticated| OKTA[Okta]
    OKTA -->|OIDC callback| ALB
    L1 -->|Injects x-amzn-oidc-data JWT| ECS[Target Group: ECS Service\nFargate tasks]

    ALB --> L2[Listener: Non-SSO route\nNo OIDC auth]
    L2 --> TG2[Target Group: Non-SSO servers]
    TG2 --> NSSO[JDE Non-SSO Web Servers pool]

    subgraph TASK[NGINX Container]
      EP[entrypoint.sh\nBuild upstream from JDE_SERVERS]
      NJS[strip-auth-headers.njs\nExtract email from JWT]
      NGINX[nginx\nSet JDE_SSO_UID headers\nStrip spoofed auth headers]
      EP --> NGINX
      NJS --> NGINX
    end

    ECS --> TASK
    NGINX -->|HTTPS proxy_pass| JDE[JDE SSO Web Servers pool]
    JDE --> NGINX
    NGINX --> ALB
    NSSO --> ALB
    ALB --> U

    ECS --> CWL[CloudWatch Logs]

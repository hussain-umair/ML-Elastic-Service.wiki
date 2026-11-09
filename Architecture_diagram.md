```mermaid
flowchart TD
    %% External
    LT["🖥️ load_tester<br/>(HTTP Requests w/ Image)"]
    
    subgraph Minikube["Minikube Cluster"]
        direction TB
        
        subgraph DispatcherPod["Dispatcher Pod"]
            API["🌐 FastAPI"]
            Q[("📦 asyncio.Queue")]
            W["⚙️ Workers"]
            
            API -- "1. Enqueues" --> Q
            Q -- "2. Dequeues" --> W
        end
        
        subgraph MLApps["ML App Deployment"]
            ML1["🧠 ml_app (ResNet18)"]
            ML2["🧠 ml_app (ResNet18)"]
            MLN["🧠 ml_app (ResNet18)"]
        end
        
        subgraph Metrics["Autoscaling Control Plane"]
            PROM(("📊 Prometheus"))
            CA["🔄 custom_autoscaler"]
            K8S{{"☸️ Kubernetes API"}}
        end
    end

    %% Data Flow
    LT -- "POST /predict" --> API
    W -- "3. Forwards Image" --> MLApps
    MLApps -- "4. Returns Label" --> W
    W -. "5. Resolves Future" .-> API
    API -. "6. HTTP Response" .-> LT
    
    %% Metrics Flow
    DispatcherPod -. "Scrapes queue_size" .-> PROM
    PROM -. "Queries Metric" .-> CA
    CA -- "Evaluates Threshold" --> K8S
    K8S -- "Scales Replicas Up/Down" --> MLApps
    
    %% Styling
    classDef default fill:#f9f9f9,stroke:#333,stroke-width:1px;
    classDef cluster fill:#e8f4f8,stroke:#0366d6,stroke-width:2px,stroke-dasharray: 5 5;
    classDef metrics fill:#fdf1da,stroke:#d18616,stroke-width:2px;
    classDef k8s fill:#326ce5,stroke:#fff,stroke-width:2px,color:#fff;
    
    class Minikube cluster;
    class PROM,CA metrics;
    class K8S k8s;
```
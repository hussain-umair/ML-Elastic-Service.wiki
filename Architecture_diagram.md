```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'background': '#090909'}}}%%
flowchart LR
    %% External
    LT["🖥️ load_tester<br/>(HTTP Requests w/ Image)"]
    
    subgraph Minikube["Minikube Cluster"]
        
        subgraph DispatcherPod["Dispatcher Pod"]
            direction LR
            API["🌐 FastAPI"]
            Q[("📦 asyncio.Queue")]
            W["⚙️ Workers"]
            
            API -- "1. Enqueues" --> Q
            Q -- "2. Dequeues" --> W
        end
        
        subgraph MLApps["ML App Deployment"]
            direction TB
            ML1["🧠 ml_app (ResNet18)"]
            ML2["🧠 ml_app (ResNet18)"]
            MLN["🧠 ml_app (ResNet18)"]
        end
        
        subgraph Metrics["Autoscaling Control Plane"]
            direction LR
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
    
    %% Dark Mode Custom Styling
    classDef default fill:#1e1e2e,stroke:#89b4fa,stroke-width:1px,color:#cdd6f4;
    classDef cluster fill:#11111b,stroke:#a6e3a1,stroke-width:2px,stroke-dasharray: 5 5,color:#a6e3a1;
    classDef metrics fill:#313244,stroke:#f9e2af,stroke-width:2px,color:#f9e2af;
    classDef k8s fill:#1e66f5,stroke:#fff,stroke-width:2px,color:#fff;
    
    class Minikube cluster;
    class PROM,CA metrics;
    class K8S k8s;
```
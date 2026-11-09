```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'background': '#090909', 'fontSize': '16px'}}}%%
flowchart TD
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
        
        %% Placing Metrics and ML Apps side-by-side below the Dispatcher
        subgraph Metrics["Autoscaling Control Plane"]
            direction TB
            PROM(("📊 Prometheus"))
            CA["🔄 custom_autoscaler"]
            K8S{{"☸️ Kubernetes API"}}
            
            PROM -. "Queries Metric" .-> CA
            CA -- "Evaluates Threshold" --> K8S
        end

        subgraph MLApps["ML App Deployment"]
            direction TB
            ML1["🧠 ml_app (ResNet18)"]
            ML2["🧠 ml_app (ResNet18)"]
            MLN["🧠 ml_app (ResNet18)"]
        end
        
        %% Hidden link to force side-by-side grid layout
        Metrics ~~~ MLApps
    end

    %% Data Flow
    LT -- "POST /predict" --> API
    W -- "3. Forwards Image" --> MLApps
    MLApps -- "4. Returns Label" --> W
    W -. "5. Resolves Future" .-> API
    API -. "6. HTTP Response" .-> LT
    
    %% Metrics Flow
    DispatcherPod -. "Scrapes queue_size" .-> PROM
    K8S -- "Scales Replicas out/in" --> MLApps
    
    %% Dark Mode Custom Styling with increased font sizes
    classDef default fill:#1e1e2e,stroke:#89b4fa,stroke-width:1px,color:#cdd6f4,font-size:15px;
    classDef cluster fill:#11111b,stroke:#a6e3a1,stroke-width:2px,stroke-dasharray: 5 5,color:#a6e3a1,font-size:18px;
    classDef metrics fill:#313244,stroke:#f9e2af,stroke-width:2px,color:#f9e2af,font-size:15px;
    classDef k8s fill:#1e66f5,stroke:#fff,stroke-width:2px,color:#fff,font-size:15px;
    
    class Minikube cluster;
    class PROM,CA metrics;
    class K8S k8s;
```
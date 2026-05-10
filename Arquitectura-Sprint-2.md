# Arquitectura

> Versión: 2.0

## Diagrama de Contexto
```mermaid
flowchart TB
    Visitante(["👤 Visitante
(Usuario anónimo)"])
    Coleccionista(["👤 Coleccionista
(Usuario registrado)"])

    subgraph SistemaVinilos["Sistema Vinilos"]
        AppMovil["App Móvil Vinilos"]
    end

    subgraph BackendVinilos["Backend Vinilos"]
        APIRest["Vinilos API REST"]
    end

    Visitante --> AppMovil
    Coleccionista -->AppMovil
    AppMovil --> APIRest
    AppMovil --> APIRest
 

    style SistemaVinilos fill:#dbeafe,stroke:#3b82f6
    style BackendVinilos fill:#f0fdf4,stroke:#22c55e
```

---

## Diagrama de Clases
<img width="1318" height="1880" alt="image" src="https://github.com/user-attachments/assets/44396e98-e937-4efd-9a1e-8fe039ac39aa" />


## Diagrama de Componentes
<img width="778" height="442" alt="image" src="https://github.com/user-attachments/assets/7bf78a65-ef96-4bc7-a5fa-2bfe71034070" />


## Diagrama de Paquetes
<img width="1569" height="1227" alt="image" src="https://github.com/user-attachments/assets/d91bc0d0-fd60-40b7-bee4-fa740abb48d3" />

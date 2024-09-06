```mermaid
erDiagram

    %% 회원 테이블
    p_users {
        BIGINT id PK
        VARCHAR username UK
        VARCHAR password
        VARCHAR name
        VARCHAR role
        BIT is_delete
        DATETIME created_at
        BIGINT created_by
        DATETIME updated_at
        BIGINT updated_by
        DATETIME deleted_at
        BIGINT deleted_by
    }

    %% 배송 담당자 테이블
    p_delivery_managers {
        BIGINT id PK
        BIGINT user_id FK
        BIGINT hub_id FK
        VARCHAR manage_type
        BIT is_delete
        DATETIME created_at
        BIGINT created_by
        DATETIME updated_at
        BIGINT updated_by
        DATETIME deleted_at
        BIGINT deleted_by
    }

    %% 담당자 알림 노선 테이블
    p_alert_routes {
        BIGINT id PK
        BIGINT delivery_manager_id FK
        VARCHAR channel_id UK
        VARCHAR channel_token UK
        VARCHAR route_type
        BIT is_on
        BIT is_delete
        DATETIME created_at
        BIGINT created_by
        DATETIME updated_at
        BIGINT updated_by
        DATETIME deleted_at
        BIGINT deleted_by
    }

    %% 알림 테이블
    p_alerts {
        BIGINT id PK
        VARCHAR name UK
        DATETIME period
        BIT is_delete
        DATETIME created_at
        BIGINT created_by
        DATETIME updated_at
        BIGINT updated_by
        DATETIME deleted_at
        BIGINT deleted_by
    }

    %% 알림 발송 내역 테이블
    p_alert_histories {
        BIGINT id PK
        BIGINT alert_id FK
        BIGINT delivery_manager_id FK
        BIGINT ai_qna_id FK
        TEXT content
        BIT is_success
        INTEGER try_count
        DATETIME created_at
        BIGINT created_by
        DATETIME updated_at
        BIGINT updated_by
        DATETIME deleted_at
        BIGINT deleted_by
    }

    %% gemini 연동 이력 테이블
    p_ai_qna_histories {
        BIGINT id PK
        VARCHAR question
        VARCHAR answer
        BIT is_delete
        DATETIME created_at
        BIGINT created_by
        DATETIME updated_at
        BIGINT updated_by
        DATETIME deleted_at
        BIGINT deleted_by
    }

    %% 허브 테이블
    p_hubs {
        BIGINT id PK
        VARCHAR name
        VARCHAR address
        DECIMAL latitude
        DECIMAL longitude
        BIT is_delete
        TIMESTAMP created_at
        BIGINT created_by
        TIMESTAMP updated_at
        BIGINT updated_by
        TIMESTAMP deleted_at
        BIGINT deleted_by
    }

    %% 허브간 이동경로 테이블
    p_hub_routes {
        BIGINT id PK
        BIGINT departure_hub_id FK
        BIGINT arrival_hub_id FK
        DECIMAL distance
        INTEGER duration
        VARCHAR route
        BIT is_delete
        TIMESTAMP created_at
        BIGINT created_by
        TIMESTAMP updated_at
        BIGINT updated_by
        TIMESTAMP deleted_at
        BIGINT deleted_by
    }

    %% 배송 테이블
    p_deliveries {
        BIGINT id PK
        BIGINT order_id FK
        VARCHAR status
        BIGINT departure_hub_id FK
        BIGINT arrival_hub_id FK
        VARCHAR delivery_address
        VARCHAR recipient
        VARCHAR recipient_slack_id
        BIT is_delete
        TIMESTAMP created_at
        BIGINT created_by
        TIMESTAMP updated_at
        BIGINT updated_by
        TIMESTAMP deleted_at
        BIGINT deleted_by
    }

    %% 배송 경로 기록 테이블
    p_delivery_route_records {
        BIGINT id PK
        BIGINT delivery_id FK
        INTEGER sequence
        BIGINT departure_hub_id FK
        BIGINT arrival_hub_id FK
        DECIMAL estimated_distance
        INTEGER estimated_duration
        DECIMAL actual_distance
        INTEGER actual_duration
        VARCHAR status
        BIT is_delete
        TIMESTAMP created_at
        BIGINT created_by
        TIMESTAMP updated_at
        BIGINT updated_by
        TIMESTAMP deleted_at
        BIGINT deleted_by
    }

    %% 업체 테이블
    p_companies {
        BIGINT id PK
        BIGINT hub_id FK
        VARCHAR company_name UK
        ENUM company_type
        VARCHAR company_address
        BIT is_delete
        DATETIME created_at
        BIGINT created_by
        DATETIME updated_at
        BIGINT updated_by
        DATETIME deleted_at
        BIGINT deleted_by
    }

    %% 상품 테이블
    p_products {
        BIGINT id PK
        BIGINT hub_id FK
        BIGINT company_id FK
        VARCHAR product_name
        INTEGER stock_quantity
        BIT is_delete
        DATETIME created_at
        BIGINT created_by
        DATETIME updated_at
        BIGINT updated_by
        DATETIME deleted_at
        BIGINT deleted_by
    }

    %% 주문 테이블
    p_orders {
        BIGINT id PK
        BIGINT supplier_id FK
        BIGINT receiver_id FK
        BIGINT product_id FK
        INTEGER order_quantity
        ENUM order_status
        BIT is_delete
        DATETIME created_at
        BIGINT created_by
        DATETIME updated_at
        BIGINT updated_by
        DATETIME deleted_at
        BIGINT deleted_by
    }

    %% 관계 설정
    p_delivery_managers ||--o| p_users : "has a"
    p_alert_routes ||--o| p_delivery_managers : "has a"
    p_alert_histories ||--o| p_alerts : "related to"
    p_alert_histories ||--o| p_delivery_managers : "sent to"
    p_alert_histories ||--o| p_ai_qna_histories : "related to"
    p_deliveries ||--o| p_hubs : "originates from"
    p_deliveries ||--o| p_hubs : "delivered to"
    p_delivery_route_records ||--o| p_deliveries : "tracks"
    p_companies ||--o| p_hubs : "managed by"
    p_products ||--o| p_companies : "offered by"
    p_orders ||--o| p_products : "contains"
    p_orders ||--o| p_companies : "sent by"
    p_orders ||--o| p_companies : "received by"

```
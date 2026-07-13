# Membuat ERD Sistem E-Wallet

```mermaid
---
title : Sistem E-Wallet
---

erDiagram
    USERS {
        int id PK
        string name
        string phone_number
        date created_at
        date updated_at
    }

    WALLET {
        int id PK
        int balance
        string currency
        int user_id FK
        date created_at
        date updated_at
    }

    TRANSACTIONS {
        int id PK
        int sender_wallet_id FK
        int receiver_wallet_id FK
        date transaction_time
        int amount
        int id_transaction_type FK
        string status
        date created_at
        date updated_at
    }

    TRANSACTION_TYPES{
        int id PK
        string name
        date created_at
        date updated_at
    }

    USERS ||--|| WALLET : memiliki
    WALLET ||--o{ TRANSACTIONS : penerima
    WALLET ||--o{ TRANSACTIONS : pengirim
    TRANSACTIONS ||--o{ TRANSACTION_TYPES : tipe
        

```
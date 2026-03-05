FLOW--DIAGRAM
---------------------
          User
            │
            ▼
      React Frontend
            │
            ▼
     Spring Boot Backend
            │
 ┌──────────┼───────────┐
 ▼          ▼           ▼
PostgreSQL  Vector DB   OpenAI API
 (data)     (embeds)    (AI)
            │
            ▼
           S3
        (files)
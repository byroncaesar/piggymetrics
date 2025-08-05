

| app    | port | description | Boot Sequence |
|--------|------|-------------|---------------|
| config | 8888 | Config Server        | 1             |
| registry | 8761 | Service Discovery     | 2             |
| auth-service | 5000 | Authorization Server       | 3             |
| notification-service | 8000 | notification        | 4             |
| statistics-service | 7000 | statistics        | 4             |
| turbine-stream-service | 8080 | turbine        | 4             |
| account-service | 6000 | account        | 5             |
| monitoring | 8080 | monitoring          | 6             |
| gateway | 4000 | API Gateway          | 7             |

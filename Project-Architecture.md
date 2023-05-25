```mermaid
graph LR;
  subgraph Database
    rds[("AWS RDS
      PostgreSQL")]
  end
  
  subgraph ECS
    direction LR
    
    container1["Django#1"]
    container2["Django#2"]
    container3["Django#3"]
  end

  LB{"Elastic Load Balancer
      https://api.indokntnu.no"}

  container1 <--> LB;
  container2 <--> LB;
  container3 <--> LB;

  Database <--> container1;
  Database <--> container2;
  Database <--> container3;

  subgraph Client
    react["React (Next.js)"]
  end

  LB <-- GraphQL --> Client;

  sentry["Sentry
  Error reporting"];
  ECS --> sentry;
  Client --> sentry;

  feide["Feide
  Authentication
  "];
  ECS <--> feide
```
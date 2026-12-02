---
title: "Mikael Lapierre"
---

**Génie logiciel**  
Laval, QC | mikael.lapierre.1@ens.etsmtl.ca | 438-888-8272 | Bilingue français / anglais

[Télécharger le CV en PDF](CV-Mikael-Lapierre.pdf)

---

## Profil

Diplômé en génie logiciel de l'ÉTS, spécialisé en IA générative et en agents. Dans l'équipe IA de Loto-Québec, je crée des outils d'IA de bout en bout, du code jusqu'à l'infrastructure AWS.

---

## Compétences

- **Langages :** Python, TypeScript, C#, Java, C/C++  
- **IA :** Claude, GPT, Gemini, Claude Code, Codex, agents, MCP, évaluation d'agents, LLM, vision par ordinateur  
- **Web :** FastAPI, Django, React, .NET, Node.js, REST  
- **AWS :** ECS Fargate, Lambda, Step Functions, EventBridge, API Gateway, S3, Aurora (RDS), DynamoDB, SQS, SageMaker, Bedrock, MWAA (Airflow), Glue, Athena, ECR, EC2, ALB, Route 53, VPC, IAM, KMS, Secrets Manager, CloudWatch, Cognito  
- **DevOps :** Terraform (HCP Terraform), Docker, GitLab CI/CD, Dynatrace, Langfuse, Prometheus, Grafana  
- **Données :** PostgreSQL, MongoDB, Redis, Kafka  

---

## Expérience

### Loto-Québec, équipe IA – Montréal

**Technicien en informatique** – *08/2026 – présent*  
- **Besoins clients :** rencontre des clients pour comprendre leurs besoins et les transformer en logiciels qui apportent de la valeur.  
- **Software Factory :** plateforme interne où des agents IA prennent un ticket et livrent le code.  
- **Orchestration agentique :** un orchestrateur confie chaque ticket à des agents spécialisés (code, revue, correction de la CI).  
- **Évaluation des agents :** qualité, coût et durée de chaque tâche, pour comparer les modèles et les réglages.  
- **Déploiement CI/CD via Terraform :** un seul pipeline GitLab teste, construit les images et déploie une infra AWS native (ECS Fargate, Aurora, ALB, Lambda).  
- **Catalogue de skills pour agents :** réutilisable par toute l'équipe via une marketplace.  


**Stagiaire en génie logiciel** – *01/2026 – 08/2026*  
- **Traduction des règles de jeux** de l'anglais au français : environ 1 000 jeux par année, traduits à l'interne. Mise en page des PDF conservée, logos repérés par un modèle YOLO entraîné sur SageMaker.  
- **Tri de CV par LLM :** plus de 300 CV en moins de 5 minutes. Réduction d'environ 70 % du temps de tri.  
- **Self-healing :** les erreurs en production (ex. HTTP 500) déclenchent AWS DevOps Agent, qui propose la correction.  
- **Gabarit CI/CD** (GitLab CI, Terraform Cloud) repris par l'équipe pour ses autres projets IA.  


### Pro Meubles Inc. (Artopex) – Granby

**Développeur logiciel (stage, puis temps partiel)** – *05/2024 – 12/2025*  
- **Mise en production automatisée** des meubles avec une application C# (MVC). Avant, tout se faisait à la main.  
- **Détection automatique des erreurs** dans les fichiers de production.  
- Tests unitaires et maintenance de l'application.  

---

## Projets

**BrokerX, plateforme de courtage en microservices** – *ÉTS*  
- **Architecture :** 4 microservices .NET 8 (identité, ordres, portefeuilles, données de marché) derrière une passerelle Kong.  
- **Événements :** les services communiquent par Kafka. Une saga chorégraphiée, sans orchestrateur central, relie ordres et portefeuilles.  
- **Ordres :** moteur d'appariement, pattern Outbox, cache Redis et carnets d'ordres diffusés en temps réel avec SignalR.  
- **Sécurité :** JWT, MFA par SMS et vérification par courriel.  
- **Suivi et documentation :** Prometheus et Grafana, décisions d'architecture (ADR), arc42 et DDD.  


---

## Hackathons

**Hackathon PolyFinances** – *Polytechnique Montréal, 2026*  

**ApplETS Mobile Challenge** – *ÉTS, 2025*  
Hackathon interuniversitaire de 24 h en développement mobile, en équipe.

---

## Formation

**Baccalauréat en génie logiciel** – ÉTS, Montréal – *2023 – 2026*  

**DEC en sciences de la nature** – Collège Montmorency, Laval – *2020 – 2023*

---

## Activités

Membre de l'équipe eSports de l'ÉTS.

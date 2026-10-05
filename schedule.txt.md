
---

# Day 1 – Django + Python + SQL (8–10 hrs)

## Session 1 (2 hrs) – Python Advanced

Revise

* OOP
* Decorators
* Generators
* Iterators
* Context Managers
* Multithreading vs Multiprocessing
* Asyncio
* GIL
* Memory Management
* Mutable vs Immutable
* Deep Copy vs Shallow Copy
* *args and **kwargs
* Lambda
* Closures
* Exception Handling
* PEP 8
* Recursion

### Coding Practice

* 

* Merge intervals
* Top K Elements
* Sliding Window
* Linked List
* Binary Search
* BFS & DFS

Target:

* 8–10 coding problems.

---

## Session 2 (3 hrs) – Django Deep Dive

Revise

### Architecture

* MVT
* Request Lifecycle
* Middleware
* URL Dispatcher
* ORM
* Signals
* Template Engine

### ORM

Interview Questions

* select_related
* prefetch_related
* annotate
* aggregate
* F expressions
* Q objects
* bulk_create
* bulk_update
* transactions
* atomic

Know SQL generated behind ORM.

---

### Django REST Framework

Revise

* ViewSets
* GenericAPIView
* APIView
* Routers
* Serializers
* Pagination
* Filtering
* Permissions
* Authentication
* JWT
* Versioning
* Throttling

Interview Questions

* Serializer vs ModelSerializer
* Authentication vs Permission
* APIView vs ViewSet
* When to use Generic Views

---

## Session 3 (2 hrs) – MySQL

Topics

Indexes

* Clustered
* Non Clustered
* Composite
* Covering Index

Explain

* ACID
* Isolation Levels
* Deadlock
* Locks
* Query Optimization
* Explain Plan

Practice

Write SQL

* Joins
* Window Functions
* Ranking
* Recursive Query
* Group By
* Having
* CTE

---

## Session 4 (2 hrs)

Project Discussion

Prepare

* Architecture
* Challenges
* Performance Improvements
* Scaling
* Authentication
* Deployment
* Monitoring


System Design
URL Shortener
Notification Service
Rate Limiter
Caching Strategy
Database Scaling
Microservices Basics

---+++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++

# Day 2 – FastAPI + Flask + APIs

---

## Session 1 (3 hrs)

FastAPI

Topics

* Dependency Injection
* Pydantic
* Validation
* Async APIs
* Background Tasks
* Middleware
* Exception Handlers
* Authentication
* OAuth2
* JWT
* OpenAPI
* Lifespan Events

Interview Questions

Why FastAPI?

Why async?

When not to use async?

Sync vs Async

---

### Practical

Create

Employee API

Features

* Login
* JWT
* CRUD
* Pagination
* Search
* Validation
* Swagger

---

## Session 2 (2 hrs)

Flask

Revise

* Blueprint
* Flask SQLAlchemy
* Marshmallow
* JWT
* App Factory
* WSGI
* Middleware
* Gunicorn

Interview Questions

Flask vs Django

When Flask?

---

## Session 3 (2 hrs)

REST API Design

Topics

HTTP Methods

* GET
* POST
* PATCH
* DELETE

Status Codes

Idempotency

Pagination

Caching

Versioning

Rate Limiting

Retry

Circuit Breaker

---

## Session 4 (2 hrs)

Coding

Build

* Authentication API
* CRUD API
* Upload File
* Pagination
* Logging

---++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++

# Day 3 – AWS + System Design

---

## Session 1 (3 hrs)

AWS

Revise

* EC2
* ECS
* EKS
* Lambda
* API Gateway
* S3
* CloudFront
* RDS
* Aurora
* IAM
* VPC
* ALB
* Route53
* Auto Scaling
* CloudWatch
* Secrets Manager
* SQS
* SNS
* EventBridge

Interview Questions

Difference

EC2 vs Lambda

SQS vs SNS

ALB vs NLB

RDS vs Aurora

ECS vs Kubernetes

---

## Session 2 (2 hrs)

Docker

Topics

Dockerfile

Volumes

Networks

Compose

Health Check

Entrypoint

CMD

Best Practices

---

## Session 3 (3 hrs)

System Design

Practice

Design

* URL Shortener
* Notification Service
* Payment API
* Chat Service
* Order Management
* Inventory Service

Must explain

API

DB

Cache

Queue

Scaling

Availability

Monitoring

Logging

Failure Recovery

---

## Session 4

Redis

Celery

RabbitMQ

Kafka

When to use each

---

# Day 4 – Mock Interview + Revision

---

## Session 1 (3 hrs)

Behavioral Questions

Prepare

Tell me about yourself

Current project

Biggest challenge

Production issue

Conflict

Leadership

Performance optimization

Failure

Achievements

---

## Session 2 (2 hrs)

Rapid Fire Questions

Python

Django

FastAPI

Flask

MySQL

AWS

Redis

Docker

Linux

Git

---

## Session 3 (2 hrs)

Coding Round

Solve

* LRU Cache
* Top K
* Binary Tree
* SQL
* REST API

Time yourself

---

## Session 4 (2 hrs)

System Design Mock

Explain in 30 minutes

Architecture

Database

Scaling

Authentication

Caching

Monitoring

Deployment

CI/CD

---

# Practical Projects to Build (During Preparation)

Complete these mini-projects to reinforce concepts:

### Project 1 – FastAPI Employee Management

* JWT authentication
* CRUD operations
* MySQL
* SQLAlchemy
* Alembic migrations
* Pagination and filtering
* Dockerized deployment

### Project 2 – Django E-commerce Backend

* Product catalog
* Cart
* Orders
* Payments (mock)
* Admin panel
* Django REST Framework APIs
* Redis caching

### Project 3 – Flask URL Shortener

* Short URL generation
* Click analytics
* JWT authentication
* MySQL
* Docker

### Project 4 – AWS Deployment

* Deploy a Dockerized FastAPI or Django app on EC2
* Configure Nginx + Gunicorn/Uvicorn
* Use RDS MySQL
* Store static files in S3
* Set up CloudWatch logs

---

# Frequently Asked Interview Questions

Be prepared to answer questions such as:

* Explain the Django request lifecycle.
* What is the difference between `select_related()` and `prefetch_related()`?
* How does FastAPI achieve high performance?
* When would you choose Flask over Django or FastAPI?
* How do you optimize slow MySQL queries?
* Explain indexing and when indexes can hurt performance.
* What are ACID properties and transaction isolation levels?
* How do you implement JWT authentication securely?
* What is the difference between threading, multiprocessing, and asyncio?
* How would you scale a Python backend to millions of users?
* How do you deploy a Python application on AWS?
* Explain Docker image optimization and multi-stage builds.
* Describe a production issue you resolved and how you diagnosed it.



#### Day 5

**Production Debugging & Performance Tuning**

* Slow API investigation
* Memory leaks
* CPU spikes
* Database bottlenecks
* Log analysis
* Monitoring (CloudWatch/Grafana/Prometheus)

Questions:

* API latency increased from 200ms to 2 sec. How would you investigate?
* Database CPU suddenly reached 95%.

***

#### Day 6

**Redis + Caching Strategies**

* Cache-aside
* Write-through
* Write-back
* Redis data structures
* Distributed locks
* Rate limiting
* Cache stampede

***

#### Day 7

**Kafka / RabbitMQ / Celery**

* Producer/Consumer
* Partitions
* Consumer Groups
* Retries
* Dead Letter Queues
* Celery architecture

Questions:

* Kafka vs RabbitMQ?
* When would you use Celery?

***

#### Day 8

**Security + CI/CD + Kubernetes**

Security:

* JWT
* OAuth2
* CSRF
* XSS
* SQL Injection

CI/CD:

* Jenkins
* GitHub Actions
* Blue-Green Deployment
* Canary Deployment

Kubernetes:

* Pods
* Deployments
* Services
* HPA
* Ingress




Python
 ↓
LLMs (GPT, Azure OpenAI)
 ↓
LangChain
 ↓
RAG
 ↓
Vector DB
 ↓
LangGraph
 ↓
AI Agents
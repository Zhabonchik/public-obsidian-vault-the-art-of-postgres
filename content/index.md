---
title: "The Art of PostgreSQL — Map of Content"
author: Dimitri Fontaine
edition: 2nd Edition
tags:
  - book/art-of-postgresql
  - postgresql
  - sql
  - moc
reading_status: in-progress
---

# 🐘 The Art of PostgreSQL — Index & MOC 

> *"SQL is code. Treat it as such."* — Dimitri Fontaine

Welcome to the index for **The Art of PostgreSQL**. This Map of Content organizes relational database design, advanced SQL idioms, and application architecture patterns into functional learning paths.

---

## 📊 Reading Progress Tracker
- [ ] **Progress**: 0 / 42 topics completed
- **Current Focus**: SQL Foundations & Relational Thinking

---

## 🗂️ Map of Content by Functional Domain

### 1. 🎯 SQL Foundations & Philosophy
*Overcoming SQL regression, treating SQL as code, and master data set principles.*
- [ ] [[Art of Postgres - The SQL Regression]]
- [ ] [[Art of Postgres - Thinking in Sets vs Iterations]]
- [ ] [[Art of Postgres - Software Architecture & Database Responsibilities]]
- [ ] [[Art of Postgres - SQL Tooling and psql Mastery]]

### 2. 🔍 Advanced SQL Queries & Relations
*Mastering declarative queries, joins, aggregations, and window functions.*
- [ ] [[Art of Postgres - Practical Use of JOIN Types]]
- [ ] [[Art of Postgres - Aggregations and GROUP BY]]
- [ ] [[Art of Postgres - Window Functions Essentials]]
- [ ] [[Art of Postgres - Advanced Window Functions (FRAME Clause, Lead, Lag)]]
- [ ] [[Art of Postgres - Grouping Sets, CUBE, and ROLLUP]]
- [ ] [[Art of Postgres - Subqueries vs JOINs vs CTEs]]

### 3. 🧩 PostgreSQL Rich Data Types
*Leveraging native Postgres types beyond standard SQL primitives.*
- [ ] [[Art of Postgres - Numeric Types and Precision]]
- [ ] [[Art of Postgres - Text Processing, Collation, and Regex]]
- [ ] [[Art of Postgres - Date, Time, Intervals, and Timezones]]
- [ ] [[Art of Postgres - Native Arrays and Matrix Operations]]
- [ ] [[Art of Postgres - JSON and JSONB Operations]]
- [ ] [[Art of Postgres - Range Types and Multiranges]]
- [ ] [[Art of Postgres - Custom Enum Types and Domains]]

### 4. 🏗️ Data Modeling & Relational Design
*Normalizing data, indexing strategies, and defining constraints.*
- [ ] [[Art of Postgres - Normalization and Business Entities]]
- [ ] [[Art of Postgres - Primary Keys, UUIDs, and Surrogate Keys]]
- [ ] [[Art of Postgres - Foreign Keys and Integrity Constraints]]
- [ ] [[Art of Postgres - Indexing Strategies (B-Tree, GIN, GiST, BRIN)]]
- [ ] [[Art of Postgres - Partial and Expression Indexes]]
- [ ] [[Art of Postgres - Database Migrations in Application Development]]

### 5. ⚡ Data Manipulation, Concurrency & Transactions
*Writing safe, performant mutations and managing concurrent access.*
- [ ] [[Art of Postgres - Transactions and ACID Guarantees]]
- [ ] [[Art of Postgres - Transaction Isolation Levels (Read Committed, Repeatable Read, Serializable)]]
- [ ] [[Art of Postgres - Concurrency Control, MVCC, and Row-Level Locking]]
- [ ] [[Art of Postgres - CTEs (Common Table Expressions) and Recursive CTEs]]
- [ ] [[Art of Postgres - UPSERT Patterns (ON CONFLICT)]]
- [ ] [[Art of Postgres - Batch Data Loading with COPY]]

### 6. 🏛️ Application Architecture & Business Logic
*Determining where logic belongs: application layer vs. database layer.*
- [ ] [[Art of Postgres - SQL in Application Code vs ORM Abstractions]]
- [ ] [[Art of Postgres - Database Views and Materialized Views]]
- [ ] [[Art of Postgres - Stored Procedures and PL/pgSQL Functions]]
- [ ] [[Art of Postgres - Triggers and Event-Driven Patterns]]
- [ ] [[Art of Postgres - Asynchronous Messaging with LISTEN and NOTIFY]]
- [ ] [[Art of Postgres - Connection Pooling and Scaling]]

### 7. 🔌 PostgreSQL Extension Ecosystem
*Extending database capabilities with specialized indexing and modules.*
- [ ] [[Art of Postgres - Managing Extensions (CREATE EXTENSION)]]
- [ ] [[Art of Postgres - Full-Text Search and pg_trgm]]
- [ ] [[Art of Postgres - Key-Value Storage with hstore]]
- [ ] [[Art of Postgres - Geospatial Data with PostGIS]]
- [ ] [[Art of Postgres - Audit Logging and Temporal Data]]

---

## 🧠 Master Syntheses & Query Cheatsheets
*Cross-topic reference notes and query pattern libraries.*

* [[PostgreSQL Query Performance Optimization Checklist]]
* [[Window Functions vs Aggregations Quick Reference]]
* [[Postgres Data Type Decision Tree]]
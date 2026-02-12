### University of California, Berkeley
### Master of Information and Data Science Program (MIDS)
### w205 - Fundamentals of Data Engineering

* Year: 2025
* Semester: Fall
* Section: 5
* Instructor: Kevin Crook
* Team Members:
    * Grace Suh
    * Sam Kane
    * Phil Dundas
    * Juba Cochran

---
# Graph Heist — Graph-Based Transit Optimization

## Project Overview

Graph Heist models French national rail and metro networks as a unified graph to compute optimal escape routes from the Louvre using shortest-path algorithms.

The project transforms messy, real-world transit datasets into a structured graph model and evaluates routing tradeoffs under different optimization objectives (distance vs. travel time).

The system was containerized with Docker, deployed on AWS EC2, and implemented using Neo4j for graph storage and querying.

---

## Dataset

**Sources:** SNCF national rail + Paris metro datasets  
**Scope:** France transit network  

**Entities:**
- Stations (nodes)
- Travel connections (edges)
- Distance and travel time weights

Key feature engineering:
- Stable `stop_id` primary keys  
- Deduplicated and normalized station names  
- Structured edge tables for graph ingestion  

---

## Methods

### Data Engineering
- Cleaned inconsistent station names and identifiers  
- Removed duplicates and invalid records  
- Designed relational schema (stations, lines, travel_times)  
- Formalized structure using an ERD  

### Graph Modeling (Neo4j)
- Modeled stations as nodes  
- Modeled connections as weighted relationships  
- Built and queried the graph using Cypher  
- Applied shortest-path algorithms directly within the graph database  

### Algorithms
- Dijkstra’s algorithm  
- A* search  
- Network centrality metrics to identify high-importance hubs  

---

## Infrastructure

- Docker containerized environment for reproducibility  
- Deployed and executed on AWS EC2  
- Neo4j graph database for storage and path computation  
- Dependency management via `pyproject.toml` and lockfile  

This architecture ensured consistent environments across collaborators and scalable graph computations in the cloud.

---

## Results

- Built a fully merged, queryable transit graph in Neo4j  
- Demonstrated routing differences under multiple weighting schemes  
- Identified high-centrality transit hubs  
- Delivered a reproducible, cloud-deployable graph analytics pipeline  

---

## Tools & Technologies

**Language:** Python, SQL, Cypher  
**Database:** Postgres, Neo4j  
**Libraries:** pandas, numpy  
**Concepts:** Graph theory, shortest-path algorithms, entity resolution, schema design  
**Infrastructure:** Docker, AWS EC2  
**Query Language:** Cypher  

---

## Next Steps

- Add real-time schedule-based routing  
- Integrate visualization dashboard  
- Scale to additional transit networks  







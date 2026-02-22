# Day-57-100-Days-challenge-in-cybersecurity-
### Day 57: SQL Mindset Shift - Subqueries & Correlated Logic

**Date:** February 22, 2026
**Topic:** Advanced SQL Logic for Security Assessments

#### 📌 Overview
Today's focus was transitioning from linear, straightforward queries to nested, relational logic. This "mindset shift" is crucial for understanding how complex systems interact and how data can be manipulated or protected at scale.

#### 🛠️ Technical Concepts Learned
* **Subqueries (with `IN`):** Learned to use a nested query to return a list of values for the outer query to filter against. This is particularly useful for identifying users within specific roles or permissions.
* **Correlated Subqueries:** Explored queries that refer to the outer query, executing once for every row. This dynamic dependency is key for row-by-row comparisons.
* **Security Context:**
    * **Attacker Perspective:** Subqueries are the foundation of **Advanced/Blind SQL Injection**. Attackers use them to ask the server "Yes/No" questions to map out data when direct output is suppressed.
    * **Defender Perspective:** Used for deep data analysis in **SIEM/Logging** to correlate events (e.g., matching a specific IP across different log sources to find anomalies).

#### 🗝️ Key Quote
> "Until now, my queries were straightforward, but today I learned how powerful it is to let one query depend on another."

#### 📊 Progress Tracker
- [x] Day 57 Complete
- [ ] 43 Days Remaining


# Foxcore Retail Database Design and Implementation

## Project Overview

This project presents a comprehensive relational database solution for Foxcore Retail, a growing startup in Ontario that sells novelty products like bubble guns and Arctic cooling towels at music festivals, trade shows, and similar events.

The project focuses on designing, building, and implementing a scalable database system to streamline business operations, enhance data accuracy, and provide actionable insights for strategic decision-making as Foxcore expands its operations.

---

## Problem Statement

Foxcore’s operations were initially tracked manually and via Excel spreadsheets, leading to:

* Data inaccuracies and redundancy
* Difficulty tracking sales, commissions, and inventory
* Lack of real-time visibility for events and employee performance
* Limited ability to generate actionable reports for strategy and planning

---

## Objectives

* Eliminate data redundancy and inconsistencies
* Enable real-time tracking of sales, commissions, and event performance
* Support scalable growth with multi-event and multi-venue operations
* Provide centralized access to business data with role-based security
* Enhance inventory management and operational planning
* Improve efficiency and decision-making processes

---

## Methodology

The project followed a structured database design methodology in 8 steps:

1. Conceptual Design

   * Identify core entities such as Venue, Event, Booth, Product, Inventory, Salesperson, Salary, Shift, Sale, Commission, EventPerformance
   * Map relationships, attributes, and primary keys
   * Validate the design with real business scenarios

2. Logical Database Design

   * Convert ER models into relational tables
   * Normalize tables to the third normal form (3NF)

3. Physical Database Design

   * Implement relational schema in SQL
   * Design views for computed fields like total revenue and commissions

4. File Organization and Indexing

   * Index commonly queried fields for high performance

5. User Views

   * Create custom views for managers, salespersons, and administrators

6. Security Mechanisms

   * Implement role-based access control for different user roles

7. Controlled Redundancy

   * Introduce selective redundancy for high-traffic queries

8. Monitoring and Tuning

   * Ensure scalability and optimization for future data growth

---

## Key Business Entities

Venue – Stores location details of events
Event – Records information about each festival or trade show
Booth – Tracks booth allocations within events
Product – Contains product details, categories, and pricing
Inventory – Monitors stock levels and restock dates
Salesperson – Maintains employee information
Salary – Tracks payroll and salary adjustments
Shift – Manages employee assignments for booths and events
Sale – Logs transaction details, including quantity and revenue
Commission – Calculates commission earnings per sale
EventPerformance – Stores event summaries, feedback, and revenue

---

## Database Architecture Highlights

* One-to-many relationships such as one event with multiple booths or one salesperson with multiple shifts
* Many-to-many relationships such as products being sold across multiple booths and events
* Real-time inventory management
* Role-based access control:

  * Salespersons can view their own shifts and sales
  * Managers can view performance and commission data
  * Admins have full control for configurations and backups

---

## Implementation

The database implementation includes 12 interlinked tables for entities and relationships with primary and foreign key constraints for data integrity.

Sample SQL queries include:

* Total sales and commission by salesperson per event
* Inventory level tracking with reorder suggestions
* Event-wise revenue and customer attendance reports
* Monthly commission summaries
* Shift schedules and top-performing products per booth

---

## Outcomes

* Real-time visibility of sales and commissions
* Streamlined inventory management
* Efficient commission and payroll calculations
* Automated reporting and analytics
* Scalable system ready to handle business growth and expansion

---

## Future Enhancements

* Integration with business intelligence dashboards for advanced analytics
* Incorporation of machine learning for demand forecasting
* Cloud migration for remote access and multi-user scalability


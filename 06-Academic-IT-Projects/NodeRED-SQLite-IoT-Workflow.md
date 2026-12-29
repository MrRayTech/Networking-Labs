# IT 423 — Node-RED and SQLite IoT Data Workflow

**Project type:** Academic information technology project  
**Environment:** Node-RED, SQLite, JSON and entity-relationship modeling  
**Status:** Coursework configuration and design completed

## Objective

Design a data model for an educational IoT application and configure a workflow that processes JSON into a relational database.

## Data workflow

```mermaid
flowchart LR
  J["JSON input"] --> N["Node-RED flow"]
  N --> S["SQLite database"]
```

## Data model entities

| Entity | Purpose |
| --- | --- |
| Instructor | Instructor records |
| IoT_Device | Device records |
| Learner | Learner records |
| Class_Session | Session records |
| Classroom | Classroom records |
| Enrollment | Enrollment records |
| Assignment | Assignment records |
| Submission | Submission records |

This is an entity inventory, not a claim about exact primary keys or relationship cardinalities.

## Work performed

- Developed an entity-relationship diagram for the educational IoT system.
- Configured a Node-RED flow to process JSON into SQLite.
- Documented the major entities involved in the application.

## Verification and limitations

The prior coursework record confirms configuration of the JSON-to-SQLite workflow. Original SQL statements, sample database records, screenshots and detailed test logs are not available in this record.

## Skills demonstrated

JSON data handling, Node-RED workflow configuration, relational database concepts, SQLite and technical documentation.

## Evidence and scope

Academic cybersecurity coursework, not professional IT employment. The configuration and outcome are documented from prior project records; the original files and sanitized screenshots are not attached.

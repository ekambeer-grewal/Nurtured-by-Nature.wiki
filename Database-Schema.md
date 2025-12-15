# Purpose

This document details the structure of the Firestore database used in the application, including collections, documents, field definitions, and data relationships.

---

# Database Diagram

The following diagram illustrates the collections and their relationships in the Firestore database:
```mermaid
erDiagram
    USERS {
        string uid PK "Unique user ID (Firebase Auth)"
        string email "User email address"
        string display_name "User's display name"
        string photo_url "Profile image URL"
        datetime created_time "Account creation timestamp"
        string phone_number "User phone number"
        string city "User's default city"
        integer logInCount "Total login count"
        integer experienceScore "User experience rating"
        integer recommendScore "Likelihood to recommend"
        integer wellnessScore "Wellness/health score"
        boolean nps_done "NPS survey completion status"
        boolean isWeatherSever "Severe weather alert preference"
        datetime lastLogin "Most recent login timestamp"
        integer streakCount "Login/consecutive usage streak"
        list userCheckInResponse "Check-in responses"
    }

    UserTasks {
        string documentId PK "Auto-generated Firestore ID"
        reference userId FK "References USERS.uid"
        string task1 "First wellness task"
        string task2 "Second wellness task"
        string task3 "Third wellness task"
        boolean isComplete1 "Task 1 completion status"
        boolean isComplete2 "Task 2 completion status"
        boolean isComplete3 "Task 3 completion status"
        datetime dateCreated "Task creation date"
    }

    SeverConditionTask {
        string documentId PK "Auto-generated Firestore ID"
        reference userId FK "References USERS.uid"
        string task "Weather-related task"
        boolean isComplete "Task completion status"
        datetime dateCreated "Task creation date"
    }

    USERS ||--o{ UserTasks : "has many"
    USERS ||--o{ SeverConditionTask : "has many"

```

---

# Collections and Documents

## 1. USERS Collection

**Purpose:**  
Stores all user profile information and authentication data.

**Document Structure:**  
Each document represents a single user account.

**Document ID:**  
Uses the Firebase Authentication `uid` as the document ID for direct user reference.

### Key Relationships

- One-to-many relationship with **UserTasks** subcollection  
- One-to-many relationship with **SeverConditionTask** subcollection  
- Linked to Firebase Authentication system via `uid` field  

---

## 2. UserTasks Subcollection

**Purpose:**  
Stores user-specific wellness tasks and their completion status.

**Location:**  
`USERS/{uid}/UserTasks/`

**Document Structure:**  
Each document represents a set of tasks for a specific date or period.

### Key Characteristics

- Automatically associated with parent user via document path  
- Supports daily task tracking with completion status  
- Enables streak calculation and wellness scoring  

---

## 3. SeverConditionTask Subcollection

**Purpose:**  
Stores weather-related tasks triggered by severe conditions.

**Location:**  
`USERS/{uid}/SeverConditionTask/`

**Document Structure:**  
Each document represents a single weather-triggered task.

### Key Characteristics

- Conditionally created based on weather severity  
- Linked to user preferences via `isWeatherSever` flag  
- Supports task completion tracking for weather events  

---

# Fields and Data Types

## USERS Collection — Document Fields

| Field Name | Data Type | Description | Constraints | Example |
|-----------|----------|-------------|------------|---------|
| uid | String | Firebase Authentication user ID | Primary Key, Required, Unique | `"XqL3pR9sT2uV7wZ"` |
| email | String | User's email address | Required, Unique, Email format | `"user@example.com"` |
| display_name | String | User's display name | Optional | `"John Doe"` |
| photo_url | String | URL to profile image | Optional | `"https://storage.googleapis.com/..."` |
| created_time | DateTime | Account creation timestamp | Auto-generated | `2024-01-15T10:30:00Z` |
| phone_number | String | User's phone number | Optional | `"+1234567890"` |
| city | String | User's default city for weather | Required | `"New York"` |
| logInCount | Integer | Total number of logins | Default: 0 | `42` |
| experienceScore | Integer | User experience rating (1–10) | Range: 1–10 | `8` |
| recommendScore | Integer | Likelihood to recommend (1–10) | Range: 1–10 | `9` |
| wellnessScore | Integer | Wellness/health score (1–100) | Range: 1–100 | `75` |
| nps_done | Boolean | NPS survey completion status | Default: false | `true` |
| isWeatherSever | Boolean | Severe weather alert preference | Default: false | `true` |
| lastLogin | DateTime | Most recent login timestamp | Updated on login | `2024-03-20T09:15:00Z` |
| streakCount | Integer | Consecutive login streak | Default: 0 | `7` |
| userCheckInResponse | List<String> | User check-in responses | Optional | `["Good", "Exercised"]` |

---

## UserTasks Subcollection — Document Fields

| Field Name | Data Type | Description | Default Value | Example |
|----------|----------|-------------|---------------|---------|
| task1 | String | First wellness task | `""` | `"Drink 8 glasses of water"` |
| task2 | String | Second wellness task | `""` | `"30 minutes of exercise"` |
| task3 | String | Third wellness task | `""` | `"Meditate for 10 minutes"` |
| isComplete1 | Boolean | Task 1 completion status | `false` | `true` |
| isComplete2 | Boolean | Task 2 completion status | `false` | `false` |
| isComplete3 | Boolean | Task 3 completion status | `false` | `true` |
| dateCreated | DateTime | Task creation date | Current timestamp | `2024-03-20T00:00:00Z` |

---

## SeverConditionTask Subcollection — Document Fields

| Field Name | Data Type | Description | Default Value | Example |
|----------|----------|-------------|---------------|---------|
| task | String | Weather-related task | `""` | `"Prepare for snowstorm"` |
| isComplete | Boolean | Task completion status | `false` | `false` |
| dateCreated | DateTime | Task creation date | Current timestamp | `2024-03-20T10:00:00Z` |

---

# JSON Schema

## USERS Collection Schema

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "title": "User",
  "description": "User profile and authentication data",
  "type": "object",
  "properties": {
    "uid": { "type": "string" },
    "email": { "type": "string", "format": "email" },
    "display_name": { "type": "string" },
    "photo_url": { "type": "string", "format": "uri" },
    "created_time": { "type": "string", "format": "date-time" },
    "phone_number": { "type": "string" },
    "city": { "type": "string" },
    "logInCount": { "type": "integer", "minimum": 0 },
    "experienceScore": { "type": "integer", "minimum": 1, "maximum": 10 },
    "recommendScore": { "type": "integer", "minimum": 1, "maximum": 10 },
    "wellnessScore": { "type": "integer", "minimum": 1, "maximum": 100 },
    "nps_done": { "type": "boolean" },
    "isWeatherSever": { "type": "boolean" },
    "lastLogin": { "type": "string", "format": "date-time" },
    "streakCount": { "type": "integer", "minimum": 0 },
    "userCheckInResponse": {
      "type": "array",
      "items": { "type": "string" }
    }
  },
  "required": ["uid", "email", "city", "created_time"],
  "additionalProperties": false
}

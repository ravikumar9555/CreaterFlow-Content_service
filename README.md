# CreatorFlow Content Service

Content workflow management service.

---

## Overview

Handles task creation and workflow management.

---

## Features

- Create Task
- View Tasks
- Delete Task
- Workflow Tracking

---

## Workflow

```
Created

↓

Assigned

↓

Editing

↓

Review

↓

Published
```

---

## Database

```
creatorflow_task
```

---

## APIs

### Get Tasks

```
GET /api/tasks
```

### Create Task

```
POST /api/tasks
```

### Delete Task

```
DELETE /api/tasks/{id}
```

---

## Authorization

| Role | Access |
|------|---------|
| Admin | Full |
| Creator | Create/View |
| Viewer | View |

---

## Port

```
8083
```

---

## Run

```bash
mvn spring-boot:run
```

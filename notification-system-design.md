# Notification System Design
# Notification System Design

# Stage 1

## REST APIs

### Get Notifications

GET /api/notifications

Response:

```json
{
  "notifications": [
    {
      "id": "1",
      "title": "TCS Hiring",
      "type": "Placement",
      "message": "TCS hiring drive started",
      "isRead": false,
      "createdAt": "2026-06-23T10:00:00Z"
    }
  ]
}
```

### Create Notification

POST /api/notifications

Request:

```json
{
  "title": "TCS Hiring",
  "type": "Placement",
  "message": "TCS hiring drive started"
}
```

### Mark Notification as Read

PATCH /api/notifications/{id}/read

### Delete Notification

DELETE /api/notifications/{id}

## Real-Time Notifications

Use WebSocket or Socket.IO.

When a notification is created, the server emits an event to all connected students and the frontend displays the notification instantly without page refresh.

# Stage 2

## Database Choice

MongoDB

Reasons:

- Flexible schema
- High write throughput
- Easy horizontal scaling
- JSON document structure

Schema:

```json
{
  "_id": "ObjectId",
  "studentId": 1042,
  "title": "TCS Hiring",
  "type": "Placement",
  "message": "Hiring drive started",
  "isRead": false,
  "createdAt": "2026-06-23T10:00:00Z"
}
```

# Stage 3

## Query Optimization

Problem:

The query performs a full table scan and becomes slow as records increase.

Solution:

```sql
CREATE INDEX idx_notifications
ON notifications(studentID, isRead, createdAt DESC);
```

Placement query:

```sql
SELECT *
FROM notifications
WHERE type='Placement';
```

# Stage 4

## Caching Strategy

Use Redis Cache.

Flow:

Client
↓
Redis
↓
Database

Benefits:

- Faster response
- Reduced database load
- Better scalability

Tradeoffs:

- Additional memory usage
- Cache invalidation complexity

# Stage 5

## Scalability

Use RabbitMQ or Kafka.

Producer:

```python
for student in students:
    queue.publish(student)
```

Worker:

```python
while True:
    student = queue.consume()

    send_email(student)
    save_to_db(student)
    push_notification(student)
```

Benefits:

- Parallel processing
- Scalability
- Reliability

# Stage 6

## Priority Queue Solution

```java
import java.util.*;

class Notification {
    String type;
    String message;
    int priority;

    Notification(String type, String message, int priority) {
        this.type = type;
        this.message = message;
        this.priority = priority;
    }
}

public class Main {
    public static void main(String[] args) {

        PriorityQueue<Notification> pq =
                new PriorityQueue<>((a, b) -> b.priority - a.priority);

        pq.add(new Notification("Placement", "TCS Hiring", 10));
        pq.add(new Notification("Result", "Mid Exam Result", 8));
        pq.add(new Notification("Event", "Tech Fest", 5));

        while (!pq.isEmpty()) {
            Notification n = pq.poll();
            System.out.println(n.type + " : " + n.message);
        }
    }
}
```
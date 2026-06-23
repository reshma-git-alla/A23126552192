# Notification System Design

# Stage 1

## REST API Design

### Get Notifications

**Endpoint**

```http
GET /api/notifications
```

**Headers**

```http
Content-Type: application/json
```

**Response**

```json
{
  "notifications": [
    {
      "id": "1",
      "studentId": 1042,
      "title": "TCS Hiring",
      "type": "Placement",
      "message": "TCS hiring drive started",
      "isRead": false,
      "createdAt": "2026-06-23T10:00:00Z"
    }
  ]
}
```

---

### Create Notification

**Endpoint**

```http
POST /api/notifications
```

**Request**

```json
{
  "title": "TCS Hiring",
  "type": "Placement",
  "message": "TCS hiring drive started"
}
```

**Response**

```json
{
  "success": true,
  "message": "Notification created successfully"
}
```

---

### Mark Notification as Read

**Endpoint**

```http
PATCH /api/notifications/{id}/read
```

**Response**

```json
{
  "success": true,
  "message": "Notification marked as read"
}
```

---

### Delete Notification

**Endpoint**

```http
DELETE /api/notifications/{id}
```

**Response**

```json
{
  "success": true,
  "message": "Notification deleted successfully"
}
```

---

### Error Response

```json
{
  "success": false,
  "message": "Notification not found"
}
```

## Real-Time Notifications

Use **WebSocket / Socket.IO**.

Flow:

1. Admin creates notification.
2. Notification stored in database.
3. Server emits event using Socket.IO.
4. Connected students instantly receive notification.
5. Frontend updates without page refresh.

Benefits:

* Real-time delivery
* Better user experience
* Reduced polling requests

# Stage 2

## Database Choice

### MongoDB

Reasons:

* Flexible schema
* JSON document storage
* High write throughput
* Easy horizontal scaling
* Suitable for notification systems

### Notification Schema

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

## Scaling Strategy

As notification volume increases:

* Shard data using studentId
* Create indexes on studentId and isRead
* Use read replicas
* Archive old notifications

Benefits:

* Faster reads
* Better scalability
* Reduced database load

# Stage 3

## Query Optimization

### Existing Query

```sql
SELECT *
FROM notifications
WHERE studentID = 1042
AND isRead = false
ORDER BY createdAt ASC;
```

### Problem

As the table grows to millions of rows, the database may perform a full table scan before filtering records.

This causes:

* Slow response time
* High CPU usage
* Increased database load

### Solution

Create a composite index:

```sql
CREATE INDEX idx_notifications
ON notifications(studentID, isRead, createdAt);
```

### Benefits

* Faster filtering by studentID
* Faster lookup of unread notifications
* Faster sorting by createdAt

### Placement Notifications Query

```sql
SELECT *
FROM notifications
WHERE type = 'Placement';
```

# Stage 4

## Caching Strategy

### Use Redis Cache

Flow:

```text
Client
   ↓
Redis Cache
   ↓
Database
```

### Cache Key

```text
notifications:{studentId}
```

### Benefits

* Faster response time
* Reduced database load
* Improved scalability

### Tradeoffs

* Additional memory usage
* Cache invalidation complexity

# Stage 5

## Scalability Solution

### Problem

Sending email, saving notifications, and pushing notifications sequentially for 50,000 students is slow and unreliable.

### Solution

Use Kafka or RabbitMQ.

### Producer

```python
for student in students:
    queue.publish(student)
```

### Worker

```python
while True:
    student = queue.consume()

    send_email(student)
    save_to_db(student)
    push_notification(student)
```

### Benefits

* Parallel processing
* Retry mechanism
* Fault tolerance
* Scalability
* Reliability

# Stage 6

## Priority Queue Solution

Priority is determined by:

* Unread status
* Notification type
* Recency

Example priorities:

* Placement = 10
* Result = 8
* Event = 5

### Java Implementation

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

### Output

```text
Placement : TCS Hiring
Result : Mid Exam Result
Event : Tech Fest
```

# 🗄️ Database Design

The **Mindjunkies** platform uses a well-structured relational database schema powered by **PostgreSQL**. It ensures data integrity, performance, and supports features like full-text search, user authentication, and complex relationships between educational content.

---

## 🛠️ Database Engine

| Engine       | Configuration        |
|--------------|----------------------|
| PostgreSQL   | Managed DO instance  |
| ORM Layer    | Django ORM           |
| Search Index | Elasticsearch        |
| Cache Layer  | Redis (in-memory)    |

---

## 📐 ERD Structure Overview

**Key Entities**:

- **User** — Custom `User` model supports teachers and students
- **Profile** — Extends user details (bio, image, etc.)
- **Course** — Core unit containing modules, ratings, and enrollments
- **Module** — Represents a section of a course (chapters)
- **Lecture** — Child of module, includes video/pdf attachments
- **Enrollment** — Many-to-many bridge between `User` and `Course`
- **Transaction** — Captures payment info and relates to Balance
- **Rating** — Allows enrolled students to rate courses
- **LiveClass** — Jitsi-powered virtual classes with JWT auth
- **Forum** — Supports course-specific Q&A, replies, likes

---

## 🔄 Relationships

| Relationship            | Type                      |
|-------------------------|---------------------------|
| User ↔ Profile           | One-to-One                |
| User ↔ Enrollment        | Many-to-Many via Enrollment |
| Course ↔ Module          | One-to-Many               |
| Module ↔ Lecture         | One-to-Many               |
| Lecture ↔ LectureVideo   | One-to-One or Many-to-One |
| Lecture ↔ LecturePDF     | One-to-One or Many-to-One |
| User ↔ Transaction       | One-to-Many               |
| User ↔ Rating            | One-to-Many               |
| Course ↔ Rating          | One-to-Many               |
| Course ↔ Forum           | One-to-Many               |

---

## 📦 Normalization & Integrity

- ✅ Fully normalized schema (up to 3NF)
- ✅ Foreign key constraints maintain referential integrity
- ✅ Unique constraints on `User`, `Course.slug`, and `Transaction.tran_id`
- ✅ Cascade rules on delete/update prevent orphaned records

---

## 🔍 Search & Indexing

- 🧠 Elasticsearch is used for indexed course title/description search
- 🔄 Sync happens via `search_index` management command
- Indexes:
  - `CourseDocument`
  - `LectureDocument`

---

## 📊 Performance Optimizations

- ✅ Selective `prefetch_related` and `select_related` usage
- ✅ Indexing on `slug`, `created_at`, `foreign keys`
- ✅ Caching frequent lookups (e.g., categories, popular courses) via Redis


> This database design enables Mindjunkies to be both powerful and adaptable — handling everything from course management to real-time classes and analytics.

---

<img src="https://github.com/user-attachments/assets/e1c05278-c59b-456a-ad5e-c5dc703a3fc8" alt="database-design" width="1200"/>

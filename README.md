# 🏢 Java Web Dormitory Management System · 学生寝室管理系统

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](./LICENSE)
[![Java](https://img.shields.io/badge/Java-JDK%208%2B-ED8B00.svg)](#tech-stack)
[![MySQL](https://img.shields.io/badge/MySQL-8.0-4479A1.svg)](#quick-start)
[![Maven](https://img.shields.io/badge/Build-Maven%20WAR-C71A36.svg)](#quick-start)

> **A zero-framework layered MVC Java Web (Servlet 4.0 + JSP/JSTL + JDBC + MySQL 8.0) university dormitory management system** featuring transactional bed allocation with row-level locking, end-to-end maintenance work-order tracking, hygiene inspection analytics, salted SHA-256 authentication, image captcha, and role-based access control.
>
> 面向高校宿舍管理场景的纯 MVC 分层 Java Web 信息系统（零框架，原生 Servlet 4.0 + JSP + JSTL + JDBC + MySQL 8.0），完整实现床位事务分配与双行锁防超配、报修状态机流转、卫生检查评分排名与角色权限隔离。

---

## ✨ Key Capabilities · 核心功能

### 🔑 Admin / Dormitory Manager (`ADMIN`)
- **Analytics Dashboard**: Building/room/bed counts, occupancy rate, unassigned student count, repair status distribution, and Top-5 hygiene score rankings.
- **Building & Room CRUD**: Multi-criteria filtering + pagination, referential protection before deletion, automatic capacity/occupancy status sync.
- **Student Profiles & Check-in/Check-out**: Transactional room assignment with automatic lowest-available bed selection, gender & capacity validation, **dual row-level locks (`SELECT ... FOR UPDATE`)**, and historical stay logging.
- **Repair & Hygiene Workflows**: 4-state maintenance lifecycle (`PENDING → IN_PROGRESS → COMPLETED / REJECTED`) with handler notes; daily per-room unique hygiene check records.

### 🎓 Student Portal (`STUDENT`)
- **My Dormitory**: View assigned building, room, bed number, roommates, latest 5 hygiene scores, and recent repair tickets.
- **Repair Requests**: Submit fault reports (auto-bound to current room), filter by status, inspect handler feedback, or withdraw pending tickets.
- **Stay History & Self-Registration**: Browse current/past check-in records; register student accounts with image captcha and salted SHA-256 password hashing.

---

## 🏗️ Architecture · 项目结构

```text
javaweb-dorm-management/
├── database/
│   └── schema.sql               # MySQL 8.0 DDL (CHECK constraints, utf8mb4) + demo seed data
├── src/main/
│   ├── java/com/dorm/
│   │   ├── entity/              # Domain models (Building, Room, Student, Checkin, Repair, Hygiene, User)
│   │   ├── dao/                 # Parameterized JDBC data access objects
│   │   ├── service/             # Transactional business logic & validation
│   │   ├── servlet/             # MVC controllers + captcha & dashboard endpoints
│   │   ├── filter/              # UTF-8 encoding & role-based AuthFilter
│   │   ├── listener/            # Active online session counter
│   │   └── util/                # DBUtil, PasswordUtil (salted SHA-256), PageBean, WebUtil
│   ├── resources/
│   │   └── db.properties        # JDBC connection template
│   └── webapp/                  # JSP views, CSS & WEB-INF configuration
└── pom.xml                      # Maven WAR build (supports JDK 8 and JDK 9+ via jdk9plus profile)
```

---

## 🚀 Quick Start · 快速部署

1. **Initialize MySQL 8.0 database**:
   ```bash
   mysql -u root -p < database/schema.sql
   ```
2. **Configure JDBC credentials**:
   Edit `src/main/resources/db.properties` with your local MySQL username/password.
3. **Build & deploy to Apache Tomcat 9.x**:
   ```bash
   mvn clean package -DskipTests
   ```
   Copy `target/dorm-management.war` to Tomcat's `webapps/` directory and visit `http://localhost:8080/dorm-management/`.

### Demo Accounts (测试账号)
- Admin: `admin` / `123456`
- Student: `stu001` / `123456`

---

## 📄 License · 开源协议

Released under the [MIT License](./LICENSE).

# Student Submission - Final Project

## Student Information
- **Name**: َArootin
- **Student ID**: -
- **Email**: arootinaziz@gmail.com
- **Submission Date**: 2026-11-27

## Project 1: Django Task Manager
- **Repository**: https://github.com/arootin-code/Django_Task_Manager
- **Tag**: v1.0-final
- **Base Project**: django-celery-async-architecture-demo

### 4 New Features
1. **Task CRUD with per-user isolation** - Model `Task`, DRF ViewSet, `get_queryset` filtering
2. **JWT Authentication** - SimpleJWT (login/refresh), `IsAuthenticated`
3. **Async Email Notifications** - Celery tasks for complete/fail with retry + backoff
4. **24-Hour Reminder via Celery Beat** - Scheduled task with `reminder_sent` flag

### Architecture
Django + DRF + Celery + Redis + PostgreSQL + Nginx + Gunicorn + Docker

---

## Project 2: Traveling
- **Repository**: https://github.com/arootin-code/traveling
- **Tag**: v1.1-final
- **Base Project**: traveling (my own first project)

### 4 New Features
1. **Tour Booking with Capacity Management** - `Tour`/`Booking` models, `select_for_update`, `transaction.atomic`
2. **Reviews and Ratings** - `Review` model, `unique_together`, `Avg` aggregate
3. **Search, Filter, Pagination** - django-filter, SearchFilter, OrderingFilter, PageNumberPagination
4. **REST API with JWT Authentication** - DRF ViewSets, SimpleJWT, per-user isolation

### Architecture
Django + DRF + PostgreSQL + JWT + Nginx + Gunicorn + Docker

---

## AI Usage Disclosure
Both projects used Claude (AI assistant) for code drafting, test suggestions, and README review. All AI-generated code was read, understood, tested (via `python manage.py test`), and adapted. The author is responsible for every line of code submitted.
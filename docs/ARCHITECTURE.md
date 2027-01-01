-# Placement Job Portal — Technical Specification & Architecture

## 1. Overview
The Placement Job Portal is a web-based platform that connects job seekers with employers.

- **Candidate:** Searches for opportunities, builds a profile, and applies for jobs.
- **Employer:** Creates a company profile, posts opportunities, and manages applications.
- **Admin:** Moderates users, companies, and opportunities, and oversees platform integrity.

**Technology Stack:** Laravel 11, MySQL, Blade / Livewire, Tailwind CSS
**Branch:** `feat/w2-architecture-erd`
## 2. System Context

User (Browser) -> Routes -> Middleware (Auth + Role) -> Controller -> Service Layer -> Eloquent Models -> MySQL Database

A request flows from the browser through routing and authorization middleware, is handled by a controller, processed by a service layer, persisted via Eloquent models, and rendered back as a Blade view.

## 3. Requirement Analysis — 12 Modules & User Stories

### 3.1 Module 1: Authentication & Authorization [MANDATORY]
- As a User, I want to register, log in, and log out so that I can access my account securely.
- As a User, I want to be assigned a role (Candidate / Employer / Admin) so that I only see authorized features.
- Acceptance: Passwords are hashed, emails are unique, and unauthenticated users cannot access protected routes.

### 3.2 Module 2: Candidate Profile [MANDATORY]
- As a Candidate, I want to create and update my profile with education, experience, skills, and CV.
- Acceptance: Apply action is enabled only when the profile is complete.

### 3.3 Module 3: Company Profile [MANDATORY]
- As an Employer, I want to create a company profile with name, logo, website, and description.
- Acceptance: A company can post jobs only after Admin approval.

### 3.4 Module 4: Opportunity Posting [MANDATORY]
- As an Employer, I want to post an opportunity with title, description, salary, location, deadline, and required skills.
- Acceptance: Only verified Employers can create opportunities.

### 3.5 Module 5: Job Discovery & Search [MANDATORY]
- As a Candidate, I want to search and filter opportunities by title, location, and skill.
- Acceptance: Search results return quickly using indexed columns.

### 3.6 Module 6: Skill Matching [STRETCH]
- As a Candidate, I want to see opportunities that match my skills with a match percentage.
- Acceptance: Match score is displayed (e.g., 80% match).

### 3.7 Module 7: Application Submission [MANDATORY]
- As a Candidate, I want to apply for an opportunity.
- Acceptance: A candidate can apply to the same opportunity only once (duplicate prevention).

### 3.8 Module 8: Application Status Tracking [MANDATORY]
- As a Candidate, I want to track my application status (Applied / Shortlisted / Rejected / Hired).
- As an Employer, I want to update the status of an application.
### 3.9 Module 9: Notifications [STRETCH]
- As a User, I want to receive a notification or email when my application status changes.

### 3.10 Module 10: Admin Moderation [MANDATORY]
- As an Admin, I want to approve, reject, or block companies, opportunities, and users.

### 3.11 Module 11: Saved Jobs / Bookmarks [STRETCH]
- As a Candidate, I want to save an opportunity to apply later.

### 3.12 Module 12: Reports & Dashboard [STRETCH]
- As an Admin, I want to view total users, opportunities, and applications on a dashboard.
## 4. Database Design (ERD) — 3NF

### 4.1 Design Principles
- All tables are in Third Normal Form (3NF). No repeating groups, no partial dependency, no transitive dependency.
- Every table has `id`, `created_at`, `updated_at`.
- Foreign keys use `ON DELETE CASCADE` where the child record has no meaning without the parent.
- Soft deletes are used for `users`, `companies`, and `opportunities`.

### 4.2 Entity Relationship Diagram

users (1) --- (1) candidate_profiles
users (1) --- (1) companies
companies (1) --- (N) opportunities
opportunities (N) --- (N) skills  via opportunity_skill
users (1) --- (N) applications
opportunities (1) --- (N) applications
users (1) --- (N) notifications
users (N) --- (N) opportunities via saved_jobs
users (1) --- (N) experiences
users (1) --- (N) educations
users (N) --- (N) skills via candidate_skill
### 4.3 Tables

#### Table 1: users
| Column | Type | Constraints |
| --- | --- | --- |
| id | BIGINT | PK, Auto Increment |
| name | VARCHAR(255) | NOT NULL |
| email | VARCHAR(255) | UNIQUE, NOT NULL |
| password | VARCHAR(255) | NOT NULL, Hashed |
| role | ENUM(candidate, employer, admin) | NOT NULL, Default candidate |
| status | ENUM(active, blocked) | Default active |
| email_verified_at | TIMESTAMP | NULLABLE |

#### Table 2: candidate_profiles
| Column | Type | Constraints |
| --- | --- | --- |
| id | BIGINT | PK |
| user_id | BIGINT | FK -> users.id, UNIQUE |
| headline | VARCHAR(255) | NULLABLE |
| bio | TEXT | NULLABLE |
| cv_path | VARCHAR(255) | NULLABLE |
| location | VARCHAR(100) | NULLABLE, Indexed |

#### Table 3: companies
| Column | Type | Constraints |
| --- | --- | --- |
| id | BIGINT | PK |
| user_id | BIGINT | FK -> users.id, UNIQUE |
| name | VARCHAR(255) | NOT NULL, Indexed |
| website | VARCHAR(255) | NULLABLE |
| description | TEXT | NULLABLE |
| logo_path | VARCHAR(255) | NULLABLE |
| status | ENUM(pending, approved, rejected) | Default pending |

#### Table 4: opportunities
| Column | Type | Constraints |
| --- | --- | --- |
| id | BIGINT | PK |
| company_id | BIGINT | FK -> companies.id |
| title | VARCHAR(255) | NOT NULL, Indexed |
| description | TEXT | NOT NULL |
| location | VARCHAR(100) | Indexed |
| salary_min | INT | NULLABLE |
| salary_max | INT | NULLABLE |
| deadline | DATE | NOT NULL |
| status | ENUM(draft, published, closed) | Default draft |
#### Table 5: skills
| Column | Type | Constraints |
| --- | --- | --- |
| id | BIGINT | PK |
| name | VARCHAR(100) | UNIQUE, NOT NULL, Indexed |

#### Table 6: applications
| Column | Type | Constraints |
| --- | --- | --- |
| id | BIGINT | PK |
| user_id | BIGINT | FK -> users.id |
| opportunity_id | BIGINT | FK -> opportunities.id |
| cover_letter | TEXT | NULLABLE |
| status | ENUM(applied, shortlisted, rejected, hired) | Default applied |
| UNIQUE(user_id, opportunity_id) | — | Prevents duplicate application |

#### Table 7: notifications
| Column | Type | Constraints |
| --- | --- | --- |
| id | BIGINT | PK |
| user_id | BIGINT | FK -> users.id |
| title | VARCHAR(255) | NOT NULL |
| message | TEXT | NOT NULL |
| is_read | BOOLEAN | Default false |

#### Table 8: saved_jobs
| Column | Type | Constraints |
| --- | --- | --- |
| id | BIGINT | PK |
| user_id | BIGINT | FK -> users.id |
| opportunity_id | BIGINT | FK -> opportunities.id |
| UNIQUE(user_id, opportunity_id) | — | Prevents duplicate save |
#### Table 9: experiences
| Column | Type | Constraints |
| --- | --- | --- |
| id | BIGINT | PK |
| user_id | BIGINT | FK -> users.id |
| company_name | VARCHAR(255) | NOT NULL |
| role | VARCHAR(255) | NOT NULL |
| start_date | DATE | NOT NULL |
| end_date | DATE | NULLABLE |

#### Table 10: educations
| Column | Type | Constraints |
| --- | --- | --- |
| id | BIGINT | PK |
| user_id | BIGINT | FK -> users.id |
| institution | VARCHAR(255) | NOT NULL |
| degree | VARCHAR(255) | NOT NULL |
| graduation_year | INT | NULLABLE |

#### Table 11: Pivot Tables
- `opportunity_skill`: opportunity_id (FK), skill_id (FK), UNIQUE(opportunity_id, skill_id)
- `candidate_skill`: user_id (FK), skill_id (FK), UNIQUE(user_id, skill_id)

### 4.4 Indexing Strategy
- `opportunities(title, location)` — composite index for search.
- `applications(user_id, opportunity_id)` — unique composite index to prevent duplicates.
- `skills(name)` — indexed for fast lookup.
- `companies(name)` — indexed for Admin search.
## 5. RBAC Matrix (Role-Based Access Control)

| Action | Candidate | Employer | Admin |
| --- | --- | --- | --- |
| View Opportunities | Yes | Yes | Yes |
| Create Opportunity | No | Yes | Yes |
| Edit / Delete Own Opportunity | No | Yes | Yes |
| Apply to Opportunity | Yes | No | No |
| Update Application Status | No | Yes (Own Jobs Only) | Yes |
| Approve Company | No | No | Yes |
| Block User | No | No | Yes |
| View Dashboard Reports | No | No | Yes |

Authorization is enforced in 3 layers: Route Middleware, Policies (e.g. OpportunityPolicy), and Blade `@can` checks.

## 6. Security & Validation

- **Authentication:** Laravel Breeze / Fortify, hashed passwords with Bcrypt, session regeneration on login.
- **CSRF:** `@csrf` token on all forms.
- **SQL Injection:** Only Eloquent ORM / Query Builder with bound parameters, no raw queries.
- **XSS:** Blade auto-escaping `{{ }}` for all user output.
- **Mass Assignment:** `$fillable` whitelist on all models.
- **File Upload:** CV / Logo — mime validation (pdf, jpg, png), max 2MB, stored in `storage/app/private`, served via signed URL.
- **Rate Limiting:** Login throttling — 5 attempts per minute per IP.
- **Validation:** Form Request classes for every create / update action.
## 7. Duplicate Application Prevention

Duplicate applications are prevented at 3 levels:
1. **Database Level:** UNIQUE(user_id, opportunity_id) on `applications` table — final guarantee.
2. **Service Level:** ApplicationService checks existing application inside a DB transaction before insert.
3. **UI Level:** Apply button is hidden / disabled if user has already applied.

## 8. Six-Week Implementation Plan

| Week | Focus | Deliverable |
| --- | --- | --- |
| Week 1 | Setup | Laravel setup, GitHub, CI — Done |
| Week 2 | Architecture | This document: ERD + Spec — In Progress |
| Week 3 | Core | Auth, Profiles, Company, Opportunity Posting |
| Week 4 | Applications | Apply, Status Tracking, RBAC, Search + Indexing |
| Week 5 | Engagement | Notifications, Saved Jobs, Skill Matching, Dashboard |
| Week 6 | Hardening | Security Audit, Testing, Deployment, Final Demo |

## 9. Acceptance Criteria Checklist

- [ ] 11 tables implemented in 3NF with foreign keys.
- [ ] UNIQUE(user_id, opportunity_id) prevents duplicate applications.
- [ ] Indexes on opportunities(title, location) and skills(name).
- [ ] RBAC enforced via Middleware + Policies.
- [ ] All forms use CSRF + Form Request validation.
- [ ] Passwords hashed, file uploads validated.

## 10. Conclusion

This specification defines a secure, normalized, and role-based Job Portal. Implementation will follow this document strictly, with no schema changes without an updated migration and an update to this file.
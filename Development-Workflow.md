This page defines the development standards, Git workflow, naming conventions, and pull request practices followed throughout the E-Library System project.

## 1. Branching Strategy

We follow a feature-branch workflow using GitHub.

### Branch Naming Conventions:

| Type | Format | Example |
|------|--------|----------|
| Feature | feature/<short-description> | feature/book-borrow |
| Refactor | refactor/<component> | refactor<book-service-cleanup |
| Documentation | docs/<area> | docs/api-error-format |

### Branch Structure:

| Branch Name | Use |
|------------|------|
| main | Production ready code only |
| develop | Integration branch for completed features |
| feature/* | Individual features |

### Rules:

1. No direct commits to main  
2. No direct commits to develop  
3. All changes must go through Pull Requests  
4. At least 1 peer review required before merge  

---

## 2. Commit Message Standards

We follow a Conventional Commit style for clarity and automation compatibility.

### Commit Format:

```
<type>(scope): short summary
[optional longer description]
[optional footer]
```

### Allowed Commit Types:

| Type | Purpose |
|------|----------|
| feat | New feature |
| fix | Bug fix |
| refactor | Code restructure |
| docs | Documentation only |
| test | Adding or updating tests |
| build | Dependency or config changes |

### Good Commit Examples

**Feature:**

```
feat(borrowing): implement borrow book endpoint
```

**Bug Fix:**

```
fix(auth): handle expired JWT tokens in interceptor
```

**Refactor**

```
refactor(book-service): extract availability logic into helper method
```

**Documentation**

```
docs(api): add error response format documentation
```

---

## 3. Pull Request (PR) Guidelines

Every feature branch must be merged via Pull Request.

### PR Title Format:

```
[Feature] Borrow Book API
[Fix] Login Token Expiry Handling
[Refactor] Book Service Layer Cleanup
```

### PR Description Template:

Each PR must include:

#### 1. Summary  
Short description of what was implemented.

**Example:**

Adds borrowing functionality including validation of availability and due date calculation.

#### 2. Changes Made

- Created BorrowController  
- Added BorrowService logic  
- Implemented DTO validation  
- Added unit tests  

#### 3. Why This Change?  
Explain the reason and link to requirement or issue.

#### 4. Screenshots (Frontend changes only)  
Include screenshots where relevant.

#### 5. Checklist

- Code compiles  
- Tests pass  
- No console errors  
- Follows naming conventions  
- Reviewed by at least one team member  

---

## 4. Naming Conventions

Consistent and standard naming conventions are critical.

### Backend (Spring Boot):

#### 1. Classes  
PascalCase  
e.g. BookController, BorrowService, UserRepository.

#### 2. Methods  
camelCase  
e.g. borrowBook(), returnBook(), calculateDueDate().

#### 3. Variables  
camelCase  
e.g. borrowRequestDto, dueDate, userId.

#### 4. Constants  
UPPER_CASE  
e.g. MAX_BORROW_DAYS, DEFAULT_FINE_RATE.

#### 5. DTO Naming  
e.g. BookRequestDto, BookResponseDto, BorrowRequestDto, BorrowResponseDto.

#### 6. REST Endpoint Naming  
Use plural nouns:  
e.g. GET /api/books, POST /api/borrowings, PUT /api/borrowings/{id}/return

---

### Frontend (React)

#### 1. Components  
PascalCase  
e.g. BookList.jsx, BorrowModal.jsx, ProtectedRoute.jsx

#### 2. Hooks  
camelCase with "use"  
e.g. useAuth(), useBorrowBook()

#### 3. Redux Slices  
e.g. authSlice.js, bookSlice.js, borrowSlice.js

#### 4. Async Thunks  
e.g. fetchBooks, borrowBook, returnBook

---

## 5. Folder Structure Conventions

### 1. Backend

```
controller/
service/
repository/
dto/
model/
exception/
config/
```

### 2. Frontend

```
components/
pages/
features/
services/
hooks/
utils/
store/
```

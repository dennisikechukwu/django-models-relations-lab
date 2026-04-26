# Bookstore Django Learning Guide (Models & Relationships)

This project is a great progression-based practice app for understanding Django models, migrations, and relationships.

---

## 1) Project Goal (What this app teaches)

Your app teaches how to move from:
- a simple single model (`Book`)  
into
- richer data modeling with multiple relation types:
  - `ForeignKey` (Many-to-One)
  - `OneToOneField` (One-to-One)
  - `ManyToManyField` (Many-to-Many)

It also demonstrates:
- validators
- slug generation
- reverse URL lookup (`get_absolute_url`)
- queryset aggregation (`Avg`)
- admin customization

---

## 2) Current Data Model (Final State)

### `Country`
- Fields:
  - `name` (`CharField`, max 80)
  - `code` (`CharField`, max 3)
- Used for: where books are published.

### `Address`
- Fields:
  - `street` (`CharField`, max 80)
  - `postal_code` (`CharField`, max 5)
  - `city` (`CharField`, max 50)
- `__str__` returns: `street, postal_code, city`
- `Meta.verbose_name_plural = "Address Entries"`

### `Author`
- Fields:
  - `first_name` (`CharField`, max 100)
  - `last_name` (`CharField`, max 100)
  - `address` (`OneToOneField` to `Address`, nullable, `on_delete=models.CASCADE`)
- Methods:
  - `full_name()`
  - `__str__()` returns full name

### `Book`
- Fields:
  - `title` (`CharField`, max 50)
  - `rating` (`IntegerField`, validators min 1, max 5)
  - `author` (`ForeignKey` to `Author`, nullable, `on_delete=models.CASCADE`, `related_name="books"`)
  - `is_bestselling` (`BooleanField`, default `False`)
  - `slug` (`SlugField`, unique, db indexed, blank allowed but not null)
  - `published_countries` (`ManyToManyField` to `Country`)
- Methods:
  - `get_absolute_url()` -> uses URL name `book-detail` with slug
  - overridden `save()` -> auto-generates slug from title with `slugify()`
  - `__str__()` returns `title (rating)`

---

## 3) Relationship Types in This Project

### A) Many-to-One: `Book -> Author` (`ForeignKey`)
- Many books can belong to one author.
- Each book has at most one author.
- Reverse access via `related_name="books"`:
  - `author.books.all()`

### B) One-to-One: `Author -> Address` (`OneToOneField`)
- One author has one address.
- One address belongs to one author.
- Acts like unique ownership of address per author.

### C) Many-to-Many: `Book <-> Country` (`ManyToManyField`)
- One book can be published in many countries.
- One country can contain many published books.
- Django creates an intermediate join table automatically.

---

## 4) Request Flow (How data reaches pages)

### URL routing
- Project routes `""` to app URLs.
- App URL patterns:
  - `""` -> `index` view
  - `"<slug:slug>/"` -> `book_detail` view (`name="book-detail"`)

### Views
- `index`:
  - gets all books ordered by title descending
  - computes count
  - computes average rating using `aggregate(Avg("rating"))`
  - renders `book_outlet/index.html`

- `book_detail`:
  - fetches one book by slug
  - renders `book_outlet/book_detail.html`

### Templates
- `base.html`: base layout
- `index.html`:
  - loops all books
  - uses `book.get_absolute_url` for links
  - displays total books and average rating
- `book_detail.html`:
  - displays title, author, rating
  - conditional text based on bestseller boolean

---

## 5) Migration Timeline (Very important for learning)

Your migration history clearly shows model evolution:

1. `0001_initial`:
   - created `Book(title, rating)`

2. `0002_...`:
   - added `author` (initially plain `CharField`)
   - added `is_bestselling`
   - added rating validators

3. `0003_book_slug`:
   - added `slug`

4. `0004_alter_book_slug`:
   - made `slug` unique

5. `0005_...`:
   - created `Author` model
   - changed `Book.author` from text field to `ForeignKey(Author)`

6. `0006_alter_book_author`:
   - added `related_name="books"`

7. `0007_address`:
   - created `Address` model

8. `0008_author_address`:
   - added `Author.address` one-to-one relation

9. `0009_...`:
   - created `Country` model
   - added `Book.published_countries` many-to-many relation
   - set `Address` plural display option

This is exactly how real projects evolve: start simple, then normalize data into related models.

---

## 6) Admin Setup (What is customized)

`BookAdmin`:
- `prepopulated_fields = {"slug": ("title",)}`
- `list_filter = ("author", "rating")`
- `list_display = ("title", "author")`

Registered models:
- `Book`
- `Author`
- `Address`

Note: `Country` is currently not registered in admin.

---

## 7) Practical Query Examples (for revision)

```python
# Get all books with their authors
Book.objects.select_related("author").all()

# Get an author and all their books
author = Author.objects.get(id=1)
author.books.all()

# Get bestselling books
Book.objects.filter(is_bestselling=True)

# Get books published in a specific country code
Book.objects.filter(published_countries__code="USA")

# Get average rating
from django.db.models import Avg
Book.objects.aggregate(Avg("rating"))
```

---

## 8) Important Learning Notes

- `on_delete=models.CASCADE` means deleting parent can delete related child rows.
- `null=True` allows empty values at DB level.
- `blank=True` allows empty values in forms/admin validation.
- A unique slug must stay unique; two books with same title can cause slug collision.
- Overriding `save()` is useful for automatic field population.

---

## 9) Suggested improvements (optional, future practice)

- Register `Country` in admin.
- Handle slug collisions more safely (e.g., append `-1`, `-2`, ...).
- Use `get_object_or_404()` in `book_detail` instead of `.get()`.
- Add model-level ordering in `Meta` if desired.
- Add tests for model methods and relation behavior.

---

## 10) Recommended GitHub Repository Name

Best single name for this project:

**`django-models-relations-lab`**

Other good options:
- `bookstore-modeling-practice`
- `django-bookstore-relations`
- `django-orm-learning-project`
- `book-outlet-django-learning`

If you want a portfolio-friendly name, use:

**`django-models-relations-lab`**

It is clear, searchable, and tells future-you exactly what this repo is for.

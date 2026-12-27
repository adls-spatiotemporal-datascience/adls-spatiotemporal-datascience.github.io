# ADLS Spatiotemporal Data Science

Quarto website for the Spatiotemporal Data Science course.

## Course Metadata

- **Programme:** Bachelor in Applied Digital Life Sciences (ADLS), 6th semester
- **Schedule:** Tuesday mornings, 09:50–11:35
- **Student group:** Same cohort as GISc and Geodatabases (GIScGDB)
- **Prerequisites:** GISc and Geodatabases (all students); Image Processing for Remote Sensing (all but one)

### Semester Notes

| Semester | Students | Notes |
|----------|----------|-------|
| FS26     | 10 (?)   | 9/10 visited GiScGDB and RS                                      |
| FS27     | 6        | All visited GIScGDB; all but one visited Image Processing for RS |

## Project structure

The project is a single Quarto **website** (`project.type: website` in `_quarto.yml`).

- `index.qmd`, `syllabus.qmd`, `submission.qmd`, `slides.qmd` — regular HTML pages (navbar)
- Lecture `.qmd` files — rendered as RevealJS slides (the project default)
- Task/description `.qmd` files — rendered as HTML pages (`format: html` in front matter)

## Git Workflow

This repository uses **tags** to mark the state of the course materials at the end of each semester.

### Semester Tags

| Tag   | Semester               |
|-------|------------------------|
| FS25  | Frühlingssemester 2025 |
| FS26  | Frühlingssemester 2026 |

### Working with Tags

```bash
# View all semester versions
git tag

# Check out a specific semester
git checkout FS25

# Compare changes between semesters
git diff FS25..FS26

# Create a new semester tag (at end of semester)
git tag -a FS26 -m "Frühlingssemester 2026"
git push origin FS26
```

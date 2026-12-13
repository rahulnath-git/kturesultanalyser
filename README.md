# KTU Result Analyser

KTU Result Analyser is a lightweight web application for parsing KTU result PDFs, storing result batches in SQLite, and generating GPA and subject analytics through a plain HTML, CSS, and JavaScript interface.

## Project structure

```text
app/
├── app.py                  # HTTP server and API routes
├── analytics.py            # GPA and reporting logic
├── database.py             # SQLite schema and persistence helpers
├── result_parser.py        # KTU PDF parser
├── requirements.txt
├── static/
│   ├── app.js
│   ├── index.html
│   ├── styles.css
│   └── assets/
├── sample_data/
│   └── ktu-sample-results.pdf
├── tests/
│   ├── test_analytics.py
│   └── test_parser.py
└── docs/
    └── architecture.md
```

## Notes and assumptions

- The parser is designed for text-based KTU result PDFs similar to the supplied sample.
- Image-only scanned PDFs are not supported.
- Course credits are editable because the PDF does not include credit values.
- GPA is calculated using the configured grade points and the stored course credits.
- Grades not present in the configured grade map are treated as zero points and flagged in the dashboard.

## Default grade scale

The seeded grade scale is:

| Grade | Points | Pass |
| --- | ---: | :---: |
| S | 10.0 | Yes |
| A+ | 9.0 | Yes |
| A | 8.5 | Yes |
| B+ | 8.0 | Yes |
| B | 7.0 | Yes |
| C+ | 6.5 | Yes |
| C | 6.0 | Yes |
| D | 5.5 | Yes |
| P | 5.0 | Yes |
| F | 0.0 | No |
| FE | 0.0 | No |
| Absent | 0.0 | No |

## API overview

- `GET /api/dashboard`: returns grade config and stored batches
- `POST /api/batches`: stores a new parsed PDF batch
- `GET /api/batches/{id}`: returns analytics for a selected batch
- `PUT /api/grade-config`: updates the grade-to-point mapping
- `PUT /api/batches/{id}/courses`: updates course credits
- `DELETE /api/batches/{id}`: removes a stored batch

## Sample data

The supplied sample PDF is copied into `sample_data/ktu-sample-results.pdf` so you can test the parser quickly after setup.

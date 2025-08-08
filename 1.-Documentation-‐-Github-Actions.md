# Actions

This project uses GitHub Actions to automate report generation upon commit and a detected change is seen within the `report/**` path:

```
report/
├─ 1_report_body/
|  ├─ *.md
├─ 2_findings/
|  ├─ *.md
├─ 3_suggestions/
|  ├─ *.md
├─ 4_appendices/
|  ├─ *.md
├─ Screenshots/
├─ frontmatter.json
```

For specific examples used within ReportForge please go to:

# Commit Trigger

<strong>Action Run Condition</strong>

```YML
if: |
  contains(github.event.head_commit.message, 'QA - Technical') ||
  contains(github.event.head_commit.message, 'QA - Grammar') ||
  contains(github.event.head_commit.message, 'QA - Final')
```

The defined run conditional ensures that the workflow is triggered only when a specific trigger phrases is present within the commit message. Namely, `QA - Technical`, `QA - Grammar`, or `QA - Final`. If none of these keywords are included, the action will be skipped. Avoiding unnecessary workflow runs for non QA related commits.

# Commit Path

<strong>Action Push Condition</strong>

~~~YML
on:
  push:
    branches:
      - main 
    paths:
      - report/**
~~~

The defined push condition ensures that the workflow is triggered only when changes are made within the `report/**` directory that are pushed to the reports main branch. Avoiding unnecessary workflow runs for unrelated changes elsewhere in the repository. 
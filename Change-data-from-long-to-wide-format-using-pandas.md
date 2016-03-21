I use http://www.tablesgenerator.com to convert csv to markdown table.

**Excel Tip**: I want to select row 4 to the end of the file, select row 4 and use SHIFT+COMMAND+DOWN_ARROW

Data from database queries are often in the long format as follows:

| user_id | controller           | num |
|---------|----------------------|-----|
| 1       | courses              | 118 |
| 1       | groups               | 58  |
| 1       | assignments          | 55  |
| 1       | discussion_topics    | 47  |
| 1       | folders              | 36  |
| 1       | assignment_groups    | 30  |
| 1       | announcements        | 25  |
| 1       | submissions_api      | 24  |
| 1       | file_previews        | 23  |
| 1       | discussion_topics_ap | 18  |
| 1       | files                | 16  |
| 1       | submissions          | 16  |
| 1       | context_module_items | 14  |
| 1       | gradebooks           | 8   |
| 1       | context              | 5   |
| 1       | conferences          | 1   |
| 2       | courses              | 99  |
| 2       | groups               | 63  |
| 2       | assignments          | 43  |
| 2       | folders              | 22  |
| 2       | submissions_api      | 17  |
| 2       | discussion_topics    | 17  |
| 2       | context_module_items | 14  |
| 2       | assignment_groups    | 14  |
| 2       | submissions          | 13  |
| 2       | files                | 12  |
| 2       | context              | 10  |
| 2       | discussion_topics_ap | 10  |
| 2       | gradebooks           | 7   |
| 2       | file_previews        | 5   |
| 2       | announcements        | 5   |
| 2       | conferences          | 2   |
| 3       | courses              | 220 |
| 3       | folders              | 54  |
| 3       | assignments          | 29  |
| 3       | file_previews        | 26  |
| 3       | groups               | 22  |
| 3       | files                | 21  |
| 3       | submissions_api      | 15  |
| 3       | assignment_groups    | 14  |
| 3       | context_module_items | 13  |
| 3       | submissions          | 10  |
| 3       | assignments_api      | 7   |
| 3       | gradebooks           | 7   |
| 3       | discussion_topics    | 5   |
| 3       | tabs                 | 5   |
| 3       | announcements        | 4   |
| 3       | discussion_topics_ap | 4   |
| 3       | context              | 3   |

We often need the corresponding wide format, which looks like the following:

| user_id | analytics | analytics_api | announcements | assignment_groups | assignments | assignments_api | collaborations | conferences | content_exports_api | context | context_module_items | context_modules_api | courses | custom_gradebook_col | discussion_topics | discussion_topics_ap | enrollments_api | external_feeds | external_tools | favorites | file_previews | files | folders | gradebooks | group_categories | groups | sections | submissions | submissions_api | tabs |
|---------|-----------|---------------|---------------|-------------------|-------------|-----------------|----------------|-------------|---------------------|---------|----------------------|---------------------|---------|----------------------|-------------------|----------------------|-----------------|----------------|----------------|-----------|---------------|-------|---------|------------|------------------|--------|----------|-------------|-----------------|------|
| 1       | 0         | 0             | 25            | 30                | 55          | 0               | 0              | 1           | 0                   | 5       | 14                   | 0                   | 118     | 0                    | 47                | 18                   | 0               | 0              | 0              | 0         | 23            | 16    | 36      | 8          | 0                | 58     | 0        | 16          | 24              | 0    |
| 2       | 0         | 0             | 5             | 14                | 43          | 0               | 0              | 2           | 0                   | 10      | 14                   | 0                   | 99      | 0                    | 17                | 10                   | 0               | 0              | 0              | 0         | 5             | 12    | 22      | 7          | 0                | 63     | 0        | 13          | 17              | 0    |
| 3       | 0         | 0             | 4             | 14                | 29          | 7               | 0              | 0           | 0                   | 3       | 13                   | 0                   | 220     | 0                    | 5                 | 4                    | 0               | 0              | 0              | 0         | 26            | 21    | 54      | 7          | 0                | 22     | 0        | 10          | 15              | 5    |

The following is the pandas code to do this:

```
import pandas as pd

# read from css
activities_long = pd.read_csv('activities_long.csv')

# change from long to wide
activities_wide = activities_long.pivot('user_id', 'controller', 'num')

# check dataframe using head, tail, info and describe
activities_wide.info()
activities_wide.head()

# fill NaN with 0
activities_wide = activities_wide.fillna(0)

# save to csv
activities_wide.to_csv('activities_wide.csv')

```
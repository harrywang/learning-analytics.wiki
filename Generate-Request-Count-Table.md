Get user request counts:

```
SELECT user_id, web_application_controller as controller, count(id) as counts
FROM canvas_data.requests_15f_misy261_012
WHERE user_id is not null and web_application_controller is not null
group by user_id, controller
order by user_id, counts desc;
```

Result:

| user_id             | controller           | counts |
|---------------------|----------------------|--------|
| -570913271290513774 | courses              | 371    |
| -570913271290513774 | assignments          | 111    |
| -570913271290513774 | discussion_topics    | 107    |
| -570913271290513774 | folders              | 92     |
| -570913271290513774 | groups               | 83     |
| -570913271290513774 | assignment_groups    | 58     |
| -570913271290513774 | submissions_api      | 54     |
| -570913271290513774 | announcements        | 53     |
| -570913271290513774 | file_previews        | 51     |
| -570913271290513774 | context_module_items | 43     |
| -570913271290513774 | submissions          | 42     |
| -570913271290513774 | files                | 38     |
| -570913271290513774 | discussion_topics_ap | 37     |
| -570913271290513774 | gradebooks           | 26     |
| -570913271290513774 | context              | 11     |
| -570913271290513774 | conferences          | 1      |
| -568340381521892174 | courses              | 267    |
| -568340381521892174 | groups               | 99     |
| -568340381521892174 | assignments          | 87     |
| -568340381521892174 | folders              | 71     |
| -568340381521892174 | submissions          | 58     |
| -568340381521892174 | submissions_api      | 36     |
| -568340381521892174 | assignment_groups    | 34     |
| -568340381521892174 | files                | 30     |
| -568340381521892174 | context_module_items | 30     |
| -568340381521892174 | discussion_topics    | 26     |
| -568340381521892174 | gradebooks           | 23     |
| -568340381521892174 | discussion_topics_ap | 16     |
| -568340381521892174 | context              | 15     |
| -568340381521892174 | file_previews        | 14     |
| -568340381521892174 | announcements        | 10     |
| -568340381521892174 | conferences          | 2      |
| -556039668802756753 | courses              | 478    |
| -556039668802756753 | folders              | 121    |
| -556039668802756753 | groups               | 85     |
| -556039668802756753 | file_previews        | 68     |
| -556039668802756753 | assignments          | 59     |
| -556039668802756753 | files                | 44     |
| -556039668802756753 | submissions_api      | 33     |
| -556039668802756753 | assignment_groups    | 33     |
| -556039668802756753 | submissions          | 29     |
| -556039668802756753 | discussion_topics    | 26     |
| -556039668802756753 | context_module_items | 23     |
| -556039668802756753 | discussion_topics_ap | 22     |
| -556039668802756753 | announcements        | 16     |
| -556039668802756753 | tabs                 | 15     |
| -556039668802756753 | assignments_api      | 15     |
| -556039668802756753 | gradebooks           | 12     |
| -556039668802756753 | context              | 9      |
| -556039668802756753 | collaborations       | 1      |


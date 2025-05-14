```mermaid
gantt
    dateFormat  YYYY-MM-DD
    title       Deimos-Pink Project Schedule

    section Milestone
    Milestone :ms1, 2025-05-14, 2d

    section Development
    Sensor Node :nd1, 2025-05-16, 7d
    Host Node   :nd1, 2025-05-16, 7d

    section Integration & Dashboard
    Integration & Testing      :it1, after nd1, 7d
    Dashboard Development      :db1, after nd1, 7d
```
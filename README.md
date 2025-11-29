gantt
    title Roadmap Mbak Ratna POS (14 Weeks)
    dateFormat  YYYY-MM-DD
    axisFormat  %W
    excludes weekends

    section 1. Initiation
    Planning           :a1, 2024-01-01, 3d
    Stakeholders       :a2, after a1, 2d
    Team Setup         :a3, after a1, 4d

    section 2. Analysis
    Biz Analysis       :b1, after a3, 3d
    Observation        :b2, after a3, 4d
    Req Docs           :b3, after b2, 3d

    section 3. Design
    UI/UX Design       :c1, after b3, 10d
    DB Schema          :c2, after b3, 7d
    Sys Arch           :c3, after c2, 5d

    section 4. Dev
    BE Cloud & API     :d1, after c2, 14d
    FE Kasir POS       :d2, after c1, 14d
    FE Kitchen         :d3, after d2, 10d
    FE Customer        :d4, after d2, 7d
    Integration        :d5, after d3, 7d

    section 5. Test
    Unit Test          :e1, after d4, 5d
    Integ Test         :e2, after d5, 5d
    UAT                :e3, after e2, 5d

    section 6. Deploy
    Cloud Setup        :f1, after e3, 3d
    Go Live            :milestone, after f1, 1d

    section 7. Post-Launch
    Training           :g1, after f1, 3d
    Maint & Docs       :g2, after g1, 5d

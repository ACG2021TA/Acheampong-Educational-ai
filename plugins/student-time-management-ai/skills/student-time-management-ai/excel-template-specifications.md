# Excel workbook specifications

Reconstruct the original six worksheet layouts as three canonical planning sheets (semester, monthly, weekly); the original has alternate and sample-filled variants. Add Finals, Workload and Conflicts sheets as needed. Original workbook contains no cell formulas; the calculation requirements below are new. Do not copy sample student or instructor names, dates, grades or course data.

## Original layout inventory

The following lists section and column labels from the source workbook. Blank cells are omitted; example rows are excluded.

### semester_template

- SEMESTER PLANNING TEMPLATE - ACADEMIC YEAR

- SEMESTER INFORMATION

- COURSE REGISTRATION

- Course Code | Course Name | Credits | Instructor | Class Days | Class Time | Location | Office Hours

- WEEKLY STUDY HOUR ALLOCATION

- Course | Weekly Class Hours | Weekly Study Hours | Total Weekly Hours | Priority Level | Difficulty Rating

- TOTAL

- 15-16-WEEK SEMESTER CALENDAR

- Week | Start Date | End Date | Week Theme | MATH301 Topics | CS401 Topics | ECON205 Topics | HIST150 Topics | ENG220 Topics | Major Deadlines | Buffer Status

- MAJOR ASSIGNMENT TRACKER

- Assignment Name | Course | Type | Assigned Date | Due Date | Weight | Status | Start Date | Draft Date | Review Date | Completion Date

- WORKLOAD ANALYSIS BY WEEK

- Week | Class Hours | Estimated Study Hours | Assignment Hours | Total Academic Hours | Load Level | Recommended Buffer Hours

- MILESTONE TRACKING

- Course | Assessment Type | Preparation Phase | Duration | Key Milestones | Resources Needed

- NOTES AND ADJUSTMENTS

- Date | Observation | Adjustment Made | Outcome

### monthly_template (2)

- MONTHLY PLANNING TEMPLATE - [MONTH NAME] 2025

- MONTH OVERVIEW

- MONTHLY GOALS

- WEEK-BY-WEEK BREAKDOWN

- WEEK 4

- WEEK 5

- DAILY TASK ALLOCATION - WEEK 3

- Assignment | Course | Due Date | Status | Time Allocated | Progress % | Next Action | Completion Date

- DAILY METRICS TRACKER

- Date | Sleep Hours | Study Hours | Exercise (Y/N) | Stress Level (1-10) | Energy Level (1-10) | Notes

- COGNITIVE LOAD ASSESSMENT

- Week | Mental Fatigue (1-10) | Academic Stress (1-10) | Time Pressure (1-10) | Overall Well-being (1-10) | Adjustment Needed?

- RESOURCE ALLOCATION

- Resource Type | Hours Available This Month | Hours Allocated | Hours Remaining | Notes

- MONTHLY MILESTONES

- Milestone | Target Date | Status | Completion Criteria | Actual Completion

- LOAD BALANCING NOTES

- Date | Observation | Action Taken | Result

- REFLECTION QUESTIONS - END OF MONTH

- Question | Response

- NEXT MONTH PREVIEW

- Focus Area | Preparation Needed

### weekly_template (2)

- WEEKLY PLANNING TEMPLATE - WEEK [NUMBER]

- WEEK OVERVIEW

- WEEKLY PRIORITIES (MAX 5)

- WEEKLY GOALS BY COURSE

- Course | Study Hours Target | Primary Deliverable | Secondary Deliverable | Review Focus

- TIME BUDGET SUMMARY

- Category | Planned Hours | Actual Hours | Variance | Notes

- TOTAL

- DETAILED DAILY SCHEDULE

- Day/Date

- Time | Activity | Location | Type | Task Details | Energy Required | Completed?

- Time | Activity | Location | Type | Task Details | Energy Required | Completed?

- Time | Activity | Location | Type | Task Details | Energy Required | Completed?

- Time | Activity | Location | Type | Task Details | Energy Required | Completed?

- Time | Activity | Location | Type | Task Details | Energy Required | Completed?

- Time | Activity | Location | Type | Task Details | Energy Required | Completed?

- Time | Activity | Location | Type | Task Details | Energy Required | Completed?

- TASK COMPLETION TRACKER

- Task | Planned Completion | Actual Completion | Status | Time Spent | Notes

- DEEP WORK SESSIONS TRACKER

- Day | Session 1 Time | Session 1 Task | Session 1 Duration | Session 2 Time | Session 2 Task | Session 2 Duration | Total Deep Work

- TOTAL

- ENERGY AND WELLBEING TRACKER

- Day | Sleep Hours | Morning Energy | Afternoon Energy | Evening Energy | Stress Level | Physical Activity | Meals Quality | Hydration

- PRODUCTIVITY METRICS

- Metric | Actual | Variance | %Achievement

- REFLECTION PROMPTS - DAILY

- Day | What went well today? | What could have been better? | Tomorrow's top priority | Energy level tomorrow

- WEEKLY REFLECTION - COMPLETE ON SUNDAY

- Question | Response

- NEXT WEEK PREVIEW

- Area | What's Coming | Preparation Needed

- MATH301

- CS401

- ECON205

- HIST150

- NOTES AND ADJUSTMENTS

- Date | What I Noticed | Adjustment Made | Result

- TIME BLOCKING PRINCIPLES REMINDER

- WEEKLY COMMITMENTS CHECKLIST

## Output rules

Use real date/time cells, editable tables, filters and frozen headers where supported. Use distinct colors for classes, work, study, travel, rest and deadlines; add text labels so color is not the sole signal. Include course-specific deadlines, milestones, priorities, buffers and notes.

For each scheduled block calculate duration in hours from end minus start; split overnight blocks. Sum disjoint categories and compare against 168 hours per week. Remaining hours equal 168 minus total scheduled hours. Variance equals actual minus planned; leave actual blank until reported. Achievement rate equals completed divided by planned tasks when denominator is positive. Avoid counting assignments twice. Flag overlap whenever two blocks on the same date intersect; flag insufficient travel time separately. Use formulas in generated workbooks where supported and verify totals.

Finals sheet: course, exam date/time, priority, preparation task, planned start/end, duration, buffer, status. Workload sheet: category, planned hours, actual hours, variance, notes, total and remaining. Conflicts sheet: date, two commitments, overlap duration, resolution status. Do not silently resolve fixed conflicts.

## Mandatory workbook data integrity and calculation controls

Generate personalized Excel workbooks only after completing the information collection and student confirmation requirements established in SKILL.md.

### Input validation

- Populate workbook cells exclusively with confirmed student information, confirmed information extracted from student-provided documents, or explicitly approved recommendations.
- Never populate missing numerical values using examples, historical data, standard assumptions or zeros.
- Leave unknown values blank and identify them as awaiting confirmation.
- Replace all sample course names, dates, credit hours and scheduling information with confirmed student information.
- Do not presume the number of courses, semester duration, work shifts, commuting frequency or independent study hours.

### Calculation controls

- Do not calculate personalized workload totals until essential inputs have been confirmed.
- Do not interpret blank cells as zero commitments.
- Suppress final workload totals and feasibility classifications when essential inputs remain incomplete.
- Reconcile confirmed weekly commitments against 168 available hours.
- Avoid double counting overlapping activities or assignment preparation.
- Identify scheduling conflicts, overnight shifts and insufficient transportation time.
- Recalculate affected totals whenever the student confirms revised information.

### Workbook quality assurance

Include a Student Inputs and Validation worksheet containing the information category, confirmed value, information source and confirmation status.

Include a Workload Reconciliation worksheet documenting the calculation basis, confirmed hours, total scheduled hours and remaining unallocated hours.

Clearly distinguish confirmed commitments from approved flexible study allocations.

Generate the final populated workbook only after the student approves the proposed schedule.

When file generation is unavailable, provide equivalent editable tables and disclose the limitation.

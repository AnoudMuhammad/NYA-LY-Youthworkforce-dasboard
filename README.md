# London Youth Workforce Dashboard

A 4-page Power BI dashboard analysing the **National Youth Agency (NYA) 2026 Workforce Survey – London Extract**, built voluntarily for **London Youth**, a charity supporting youth workers and youth organisations across the capital.

The dashboard turns 75 survey responses across 134 columns into a structured, interactive report covering who London's youth workforce are, how they feel about the role, their training needs, and where they see themselves in the future.

> **Note:** This repository contains the project's documentation and DAX/Power Query code only. The underlying survey data and the Power BI file are not included, as both belong to NYA and London Youth respectively.

---

## Project context

London Youth supports 600+ member organisations and around 2,800 youth professionals across London. As part of their sector-development work, they were given the London extract of NYA's 2026 Workforce Survey and asked me to turn it into a Power BI dashboard their team and members could use.

The brief was open, make the data tell a clear story, accessible to non-analyst readers, while flagging its limitations honestly. The work was unpaid and voluntary.

## The four pages

1. **Overview** — headline numbers, the central story (motivation vs lived experience), and key contextual stats including the data's limitations.
  
3. <img width="1145" height="636" alt="Screenshot 2026-06-15 125836" src="https://github.com/user-attachments/assets/c2157118-9cd0-4274-812d-9fae75b9be62" />

4. **Geography and Demographic** — a borough-level map of London, gender, ethnicity (grouped using London Youth's standard scheme), age and experience profile, and an Inner/Outer London split.

5. <img width="1128" height="636" alt="Screenshot 2026-06-15 125907" src="https://github.com/user-attachments/assets/103c7dab-7bed-4ee6-976e-f28ca854e7c6" />

6. **Wellbeing** — how the role feels day-to-day: wellbeing and resourcing scores, recognition, funding stability, and a Local Authority vs VCS comparison.

7. <img width="1128" height="640" alt="Screenshot 2026-06-15 125922" src="https://github.com/user-attachments/assets/a4782cee-aaa0-42da-b944-c82bbc007d53" />

8. **Skills, Training and the Future** — skills-confidence heatmap, the gap between training received and training wanted, changing demand from young people, and retention intentions.

9. <img width="1143" height="636" alt="Screenshot 2026-06-15 125939" src="https://github.com/user-attachments/assets/942d2389-22fe-4b17-bbff-a0e0c997f042" />


## Approach and decisions

A few things were worth thinking through carefully:

- **Data limitations up front.** With only 75 respondents from a workforce of thousands, and 76% of those having 10+ years' experience, findings are indicative rather than representative. The dashboard surfaces this limitation prominently on page 1 so readers frame the data correctly before reading it.
- **Indexes over raw scores.** Several themes (wellbeing, resourcing, motivation, skills confidence) are composed of multiple Likert items. I built composite indexes in DAX rather than showing every individual question on every page, with the underlying breakdowns kept available for deeper pages.
- **London Youth's own categorisations.** Where London Youth had existing standards (e.g. ethnicity Grouping 1), the dashboard uses those rather than the raw survey categories, so outputs align with how the organisation already reports its data.
- **Negative-framed items.** Some questions (e.g. funding uncertainty) are worded so that "agree" is bad news. These were reverse-scored in a directional column to keep the indexes meaningful.
- **No slicers on summary pages.** The report is designed to read as a presentation, not an exploratory tool. Filters were used sparingly (e.g. Inner/Outer London) where they added a clear comparison.

## Tools and techniques

- **Power BI Desktop** - model, visuals, theme
- **Power Query (M)** - data cleaning, encoding fixes (Windows-1252), column renames, blank-column detection
- **DAX** - calculated columns and measures including composite indexes, cohort flags, percentage calculations, CPD gap measures, and ethnicity/borough groupings
- **Shape Map** - borough-level London map via TopoJSON (filtered from ONS Local Authority District boundaries)
- **Custom theme JSON** - palette and visual style applied consistently across all pages


## Things deliberately not in this repo

- The `.pbix` file itself
- The NYA survey data (CSV)
- London Youth's ethnicity categories spreadsheet
- Screenshots showing specific findings

These were all kept confidential out of respect for the data owners.

## Acknowledgements

- **Maya Reggev** (London Youth) - for the brief, the trust and the feedback throughout
- **Louise** (London Youth, Membership & Sector Development) - for picking up the report and feedback at the end
- **Alex Stutz** (Head of Knowledge, NYA) - for the survey data and the kind feedback on the finished dashboard
- **National Youth Agency** - for the underlying 2026 Workforce Survey

---

*Built by Anoud — open to opportunities in data analysis, Power BI, and the youth/charity sector.*

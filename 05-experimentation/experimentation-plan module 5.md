# A/B Experiment Brief, StreamLine (B2C)

## Parameters
| Parameter | Decision |
|---|---|
| Feature under test | One hand-picked rail on the homepage |
| Persona | The Wanderer (our M2 Overwhelmed Scroller) |
| Expected outcome | Spotlight surfaces curated, relevant titles in early sessions. I expect Wanderers to move from browsing without playing to starting and finishing titles, which should lift Month 1 retention, reduce churn and move their LTV toward Casual Browser levels ($11.40). |
| Primary success metric | Month 1 retention of Spotlight-exposed Wanderers, compared with a non-exposed holdout. Proposed target: +10 points. The Full Library Nov cohort is at 63%, and the Spotlight cohorts reached 74 to 79%. |
| Baseline rate | 63% Month 1 retention (Full Library Nov cohort, no Spotlight) |
| Guardrail metric | Power User sessions per week (currently 4.8) and their low churn. The 22% of users with the highest LTV must not be pushed into a curated experience that makes their library harder to use. As a second guardrail, average session length must not fall below 24 minutes. |
| Guardrail boundary | Power User sessions must not drop below 4.5 per week (currently 4.8), and no Power User may be shown the rail (exposure leak check = 0) |
| Second guardrail | Exposed Wanderers' average session length must not fall below 24 minutes (the current platform average) or more than 10% below the holdout |
| Minimum Detectable Effect | +8 |
| Sample size per arm | 542 |
| Traffic split | 50/50 |
| Test duration | 3 weeks enrolment + 30-day follow-up per user, about 51 days (inside the eight-week decision window). Extend enrolment until 542 Wanderers per arm are reached. |
| Significance threshold | p < 0.05 (95%), two-sided |

## Control vs. Variant
- **Control (A):** Wanderers open the homepage and see the standard experience: Continue Watching and the full library grid, with no Spotlight surface and no curation. This is the M2 moment of misery: a Wanderer scrolls for about twenty minutes, finds nothing they want and closes the app without playing anything (UXR-01). M3 data confirms it: content searched then played fell from 41% to 34%, and Month 1 retention for this unchanged experience is 63% (Full Library Nov cohort).
- **Variant (B):** Wanderers in the exposed group see one Spotlight rail of 10 to 15 hand-picked titles above the fold on the homepage, titled "Spotlight: start here". The titles come from a config file and the list is fixed for the whole test. Unavailable titles are removed, and the whole rail is hidden if fewer than 5 valid titles remain. Tapping a tile opens the title detail screen, and Play starts playback and adds the title to Continue Watching. Everything else on the homepage is unchanged. The Hidden Gem badge is not shown in either arm.
- **Held constant (isolation check):** Same app version and release. Same catalogue and region availability. Same recommendation engine and library ranking. Same Continue Watching row, full library grid, tile components and detail screen. Same notifications and onboarding. No Hidden Gem badge (A3), AI reasons (A2), mood filter (A4) or digest email (A6) in either arm. Holdout and control Wanderers see no existing Spotlight surface for the whole test (current Spotlight reach is 18%). The Wanderer and Power User segments are defined before assignment, and the title list is not rotated during the test. The Power User homepage is identical in both arms, because Power Users are excluded from the rail. Holdout Wanderers get the standard homepage and the same event logging.

## Hypothesis
> I believe that One hand-picked rail on the homepage for The Wanderer (our M2 Overwhelmed Scroller) will result in Spotlight surfaces curated, relevant titles in early sessions. I expect Wanderers to move from browsing without playing to starting and finishing titles, which should lift Month 1 retention, reduce churn and move their LTV toward Casual Browser levels ($11.40)., as measured by a +8 change in Month 1 retention of Spotlight-exposed Wanderers, compared with a non-exposed holdout. Proposed target: +10 points. The Full Library Nov cohort is at 63%, and the Spotlight cohorts reached 74 to 79%. within 3 weeks enrolment + 30-day follow-up per user, about 51 days (inside the eight-week decision window). Extend enrolment until 542 Wanderers per arm are reached.. We will protect Power User sessions per week (currently 4.8) and their low churn. The 22% of users with the highest LTV must not be pushed into a curated experience that makes their library harder to use. As a second guardrail, average session length must not fall below 24 minutes. throughout the test.

## Shipping criteria
> We will **ship** if Month 1 retention of Spotlight-exposed Wanderers, compared with a non-exposed holdout. Proposed target: +10 points. The Full Library Nov cohort is at 63%, and the Spotlight cohorts reached 74 to 79%. improves by ≥ +8 at p < 0.05 (95%), two-sided and Power User sessions per week (currently 4.8) and their low churn. The 22% of users with the highest LTV must not be pushed into a curated experience that makes their library harder to use. As a second guardrail, average session length must not fall below 24 minutes. does not reach Power User sessions must not drop below 4.5 per week (currently 4.8), and no Power User may be shown the rail (exposure leak check = 0) after 3 weeks enrolment + 30-day follow-up per user, about 51 days (inside the eight-week decision window). Extend enrolment until 542 Wanderers per arm are reached..
> We will **iterate** if direction is positive but lift is below the MDE.
> We will **kill** if the primary metric shows no improvement or moves negatively.
> The read date is fixed at the end of 3 weeks enrolment + 30-day follow-up per user, about 51 days (inside the eight-week decision window). Extend enrolment until 542 Wanderers per arm are reached., no results reviewed before this date.

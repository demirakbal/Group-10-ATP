# Human Skill Development Through Task-Specific AI Delegation

**When does AI help people learn, and when does it take away the practice they need?**

This [NetLogo model](atp_code_g10.nlogox) follows 100 simulated people through 700 tasks each. On every task, each person decides how much work to delegate to AI. A choice that improves today's result can leave someone less prepared for tomorrow's task.

Group 10 · Agent Technology Practical · University of Groningen · 2026–2027

[Read the final report (PDF, 25 pages)](atp_report_g10.pdf)

## Try it in two runs

1. Download [atp_code_g10.nlogox](atp_code_g10.nlogox) and open it in **NetLogo 7.0.4**, the version used for the project.
2. Start with the saved settings below. Click **Setup**, then **Go**. The simulation stops at round 700.
3. Watch **Skill by initial tertile** and **Recent delegation by tertile (100 rounds)**. Note which group starts delegating more work and whether its skill keeps rising.
4. Set `lambda-peer` to **0**, leave the other sliders unchanged, and click **Setup** and **Go** again. Compare the three groups.

Each square represents one person. Dark navy means no delegation, blue means 50%, and white means full delegation. The signed number is the change in skill since setup. A light square with a negative number means that person is delegating heavily and has lost skill.

| Slider | Default | What it controls |
| --- | ---: | --- |
| `ai-capability` | 70 | The capability of the AI available to everyone |
| `lambda-peer` | 0.04 | How much weight people give to their eight neighbours’ previous delegation choices |
| `mu-skill` | 50 | The centre of the starting skill distribution |
| `mu-diff` | 55 | The centre of the task difficulty distribution |

Keep the sliders fixed during each run. **Setup** preserves their values and draws a new random seed, so two runs give a useful demonstration. Use the repeated experiments below to compare conditions.

## How a task changes skill

People start by delegating half of each task. They occupy a 10 × 10 grid that wraps at the edges. At setup, the model ranks people by starting skill and divides them into three groups. Membership stays fixed so the plots follow the same people as their skill changes.

Each round has three steps.

1. **Choose a share.** Each person estimates whether they or the AI will produce a better result. Trust affects perceived AI capability. From the second round onward, neighbours can influence the choice. Delegation can move by at most one percentage point per round.
2. **Calculate the outcome.** Each person compares actual quality with expected quality and adjusts trust. Independent practice builds skill. Partial AI assistance can support learning while the person still does some work. Above 50% delegation, a skill loss term also applies.
3. **Update everyone together.** The model applies all new skill, trust and delegation values at once. Nobody can see a neighbour's new decision before making their own.

The 50% threshold is a modelling assumption. Crossing it introduces a cost, but a person can still gain skill if learning outweighs that cost.

## What we found

The effect of peer influence changed direction as AI capability increased. With starting skill centred at 50, giving neighbours a 4% weight shifted mean skill change from **−13.63 to +16.75 points** at AI capability 70, a difference of 30.38 points. At capability 80, the same peer weight reduced mean skill change by **10.73 points**. Both comparisons use zero peer influence as the baseline.

The second experiment shows how differently the three groups finished at AI capability 70.

| Starting skill group | Mean final skill without peer influence | Mean final skill with 4% peer weight |
| --- | ---: | ---: |
| Low | 5.69 | 62.58 |
| Middle | 35.30 | 74.62 |
| High | 71.55 | 85.95 |

These are mean skill **levels** on a 0–100 scale after 700 rounds, averaged over 12 runs per condition. In the low group, mean delegation on the last task was 94.36% without peer influence and 56.91% with it. Watching the early rounds alone could be misleading because skill initially rose even in groups that later lost much of it.

We summarised these results from sections 5.1, 5.4 and 5.5 of our final report. The agents optimise immediate task quality and have no explicit goal of protecting future skill. The results describe this simulation. They cannot establish how real students will learn or prescribe a safe percentage of AI use.

## Run the experiments

Open **Tools → BehaviorSpace** in NetLogo. Choose one of the two experiments embedded in the model, select **Run**, and save the table output as a CSV. Both experiments use 100 people, 700 rounds and a task difficulty centre of 55.

| Experiment | What varies | Runs | Measurements |
| --- | --- | ---: | --- |
| `main-experiment` | Starting skill centre and AI capability each range from 0 to 100 in steps of 10. Peer weight is 0 or 0.04. | 242 conditions × 20 = **4,840** | Final skill change and cumulative mean delegation |
| `skill-delegation-trajectories` | Starting skill centre is 50. AI capability is 20, 50, 70 or 90. Peer weight is 0 or 0.04. | 8 conditions × 12 = **96** | Skill and most recent delegation at setup and after every round |

To check the table above, run `skill-delegation-trajectories`, filter for `ai-capability = 70` and step 700, then average the three `group-mean-skill` columns separately for each peer weight. Group IDs 0, 1 and 2 correspond to low, middle and high starting skill.

Both experiments record `run-seed`. Keep it with the exported results. Delegation values in the export are fractions from 0 to 1. Multiply by 100 for percentages. Each run is one independent repetition, so the 701 observations within a trajectory belong together. New seeds can give different averages.

The repository contains the model, interface and experiment definitions in one file. The [final report](atp_report_g10.pdf) includes the methods, figures and limitations. The original run exports are outside the repository.

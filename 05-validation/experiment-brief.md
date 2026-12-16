# The Validation · FinWise

> Module 5 · Run Advanced Experiments Beyond A/B Testing. The experiment brief that tests the bet.

## Method

**Method:** A/B Test

**Why:** I'm leveraging a standard A/B as I'm comparing two separate onboarding flows and want to see the associated change on activation with it. If need be, we could do a holdout testing to test behaviors long-term. keep about 10% of trials on the old flow for 90 days afterward to read the retention impact

_____

## Hypothesis + primary metric

If we replace today's onboarding with the four-screen flow that goes from sign-up to the user's own 30-day cash forecast, ending with "Send me this every Monday." for all new trial sign-ups, randomized 50/50 at sign-up. Existing trials and paid customers are excluded., we expect to see more new trials see their forecast in the first session and come back to it within 7 days..

**Primary metric:** % of new trials that see their forecast in their first session and return to it within 7 days /// onboarding completion rate / Time to first value

**Success threshold:** We'd want the trial completion to move relatively by 20%

_____

## Guardrail + read date

- **Guardrail:** Trial sign-up completion must not fall by more than 5%
- **Read date:** Around 60 days

_____

## Next moves

- **If it clears your threshold:** Roll it out
- **If it doesn't:** Pause, look at the funnel and see where the leakages are. Did any bugs happen, is the feature working properly for the experiment group vs control group. Understand why and should we create new enhancements and changes that further prove out the hypothesis or do we roll back

_____

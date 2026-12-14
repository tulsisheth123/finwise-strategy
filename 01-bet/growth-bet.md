

# The Bet · FinWise

> Module 1 · Design the Loop That Grows the Product. The growth hypothesis and where you're betting, plus the growth loop you'd test first.

## Growth hypothesis

FinWise has an activation problem. Trial users aren't converting fast enough. That shows up twice: 98% of trials never convert, and 60% of the customers who do pay leave within a year. The 2% conversion rate is a symptom, and pouring more traffic in just sends more people through the same leaky path.

- **IF:** we redesign the first session of the reverse trial so new users connect or import their financial data and see one useful insight (such as a cash-flow forecast) before they leave
- **THEN:** the share of users who reach that insight within 7 days will increase by 20–30%, and trial-to-paid conversion will rise from about 2% to 2.5–3%
- **BECAUSE:** users who experience core value early are more likely to pay, and more likely to stay once they do
- **MEASURED WITH:** an A/B test on new trials for 6–8 weeks. The primary metric is reaching that insight within 7 days, a leading indicator chosen because volume is too low to test on paid conversion quickly. Secondary: trial-to-paid, tracked over a longer window. Guardrails: trial start rate and 90-day paid retention

_Working notes: Evidence: Only 2% of trials convert. In a reverse trial, users get the full product for free, so not paying means most never saw enough value.
60% of paid customers churn within a year. Even people who convert often don't get lasting value.
More acquisition spend no longer drives growth. The bottleneck is after sign-up, not before it. Pattern that surprised me: There is a huge dropoff from visit to trial. It's not just trial to paid being an issue. People who are coming to the site are not converting. More customers churned than converted in every one of the 13 months: 317 churned against 128 paid. In April 2024, churn was 3.5 times new paid customers. If that's accurate, the paying customer base is shrinking even while trials hold steady. Biggest drop-off: Activation. Against the data: Confirmed. What the data told me: The 2% is real, but it's fixed: between 1.87% and 2.08% in every month, whatever the trial volume. Over the same period, trial users' Modeling usage rose from 11% to 58%, Import usage moved between 30% and 45%, and session patterns changed a lot. Conversion barely moved. So the engagement metrics FinWise tracks today aren't linked to conversion, at least in monthly totals. Pushing more feature usage isn't the answer by itself. We need to find which early action actually predicts paying, and churn being higher than new paid every month means retention may be as urgent as conversion._

_____

## The bet

Activation inside the reverse trial. First, find the early action that predicts paying and staying. Then redesign the first session to get users there. Better activation should improve both trial-to-paid conversion and early retention.

**Not doing:** No increase in paid acquisition and no top-of-funnel experiments. Visit volume has no meaningful link to trial volume, and adding spend has already stopped working. No pricing or discount changes yet either: discounting a product users haven't found valuable lowers revenue without fixing the problem. 

The tradeoff: We accept flat trial volume and slower visible growth for about a quarter, and we put a dedicated retention program on hold, watching it only as a guardrail. The risk: if churn really is higher than new paid customers, waiting on retention lets the customer base keep shrinking. I'd revisit within 30 days once the churn definition is confirmed.

_____

## Growth loop

**Loop type:** Content-Driven

I'm experimenting with a content-driven loop because paid acquisition has stopped scaling, and content builds up over time without a cost per click. FinWise's activated users generate financial data that can become anonymized benchmarks (cash runway, margins, payment terms by industry) that no competitor can copy. A calculator built on that content also lets visitors try FinWise with their own numbers before signing up, so activation starts on the content page.

_____
<img width="2720" height="1600" alt="finwise_content_growth_loop" src="https://github.com/user-attachments/assets/69760816-6251-4792-baca-652687908ef8" />


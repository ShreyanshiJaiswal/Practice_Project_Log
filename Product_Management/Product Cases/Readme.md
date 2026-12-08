
# Product Sense Practice

I started practising product sense because I realised that simply reading product management concepts was not helping me understand how to apply them. I wanted to move beyond theory and learn how to approach real product problems.

I started solving product cases with Claude AI. I would attempt a question, explain my thinking, receive feedback, understand where my reasoning was weak, and then improve my approach. This helped me learn concepts while applying them instead of just memorising definitions.

I also deliberately moved across different product management areas and industries. The questions covered customer understanding, business objectives, stakeholder management, engineering collaboration, APIs, system design, data engineering, analytics, and UI/UX.

This repository contains 58 product sense questions divided across different industry domains. Each question includes the problem statement and my approach to solving it.

## How I Approach Product Cases

Over time, I started following a five-step framework to structure my thinking.

1. **What is happening?**  
   Understand the problem and identify the facts given in the question without jumping to conclusions.

2. **Why is it happening?**  
   Explore possible reasons from the customer's, product's, business's, system's and alternatives' perspectives.

3. **What do we track?**  
   Identify the metric that tells us whether the problem is getting better or worse.

4. **How do we prove it?**  
   Understand what data is available for each observation and choose the appropriate method to validate the hypothesis.

5. **What do we decide?**  
   Make a decision by considering the expected impact, cost, risks and trade-offs.

**Note:** The first 21 questions were solved before I settled on this five-step framework. Some steps are therefore not covered in those solutions.

---

## Fintech

### 1. GPay: Scratch Cards

**The question:** After you send money on GPay, a scratch card pops up with a random reward.

**Step 1: What is happening?**  
A scratch card appears after payments, and the reward is different each time.

**Step 2: Why is it happening?**  
Not knowing what you will get pulls people in more than a fixed reward. This is called a variable reward. GPay earns a small fee on every transaction, so it wants people to pay more often.

**Step 3: What do we track?**  
Transaction frequency (how often a person pays).

**Step 4: How do we prove it?**  
Not covered in this one.

**Step 5: What do we decide?**  
Not covered in this one.

**Why we did it this way**
- We started from what the user feels, then moved to how GPay makes money.
- We named the pattern (variable reward) so we can spot it in other apps.
- We picked the metric that matches the business: GPay earns per transaction, so frequency matters.

### 2. Loan App: EMI Reminder Timing

**The question:** A lending app always sends the EMI reminder 2 days before the due date.

**Step 1: What is happening?**  
The reminder goes out 2 days before the due date, not earlier or on the day.

**Step 2: Why is it happening?**  
2 days gives people time to arrange the money and it is still fresh in their mind. Too early and it gets buried, too late and there is no time to act.

**Step 3: What do we track?**  
On-time payment rate (the share of customers who pay by the due date).

**Step 4: How do we prove it?**  
A/B/n test, because we compare more than two reminder timings (say 1, 2, 3, 5 and 7 days) plus a group with no reminder. Groups of equal size. Null hypothesis: all timings work the same. Significance level 5%. Run chi-square (each customer is paid on time yes or no). If p is below 0.05 we reject the null. A confidence interval shows the size of the gap.

**Step 5: What do we decide?**  
Pick the timing with the best on-time rate, but only if the difference is real and not luck.

**Why we did it this way**
- Reminder timing is a guess until we test it, so we tested several options at once.
- On-time payment is a yes or no per customer, which is why we used chi-square.
- Equal group sizes keep the comparison fair.

### 3. Bank App: Large Transfer Flag

**The question:** A banking app flags a large transfer to a new payee.

**Step 1: What is happening?**  
A big transfer to someone the customer has never paid before gets flagged.

**Step 2: Why is it happening?**  
Fraudsters often start with a big amount to a new payee, while real customers pay the same people again and again.

**Step 3: What do we track?**  
Each customer's normal transfer size: the mean and the standard deviation of their past transfers.

**Step 4: How do we prove it?**  
Z-score = (new amount minus mean) divided by standard deviation. A z-score beyond 2 or 3 means an outlier. This is outlier detection, not a hypothesis test.

**Step 5: What do we decide?**  
Not covered in this one.

**Why we did it this way**
- Using each customer's own history is fairer than one limit for everyone.
- It put mean, standard deviation and z-score to real use.
- We kept it separate from hypothesis testing, which answers a different question.

### 4. Insurance: Early Claims Get Extra Checks

**The question:** A claim made soon after buying a policy gets extra scrutiny.

**Step 1: What is happening?**  
Claims filed soon after the policy starts get a closer look.

**Step 2: Why is it happening?**  
A quick claim can mean the damage existed before the policy and was hidden. That is a classic insurance fraud pattern.

**Step 3: What do we track?**  
Fraud-confirmed rate for early claims compared with late claims.

**Step 4: How do we prove it?**  
Observational study, because we cannot ethically force fraud for an experiment. Null hypothesis: timing makes no difference. Chi-square (fraud or not is yes or no) at 5%. If p is below 0.05 we reject the null.

**Step 5: What do we decide?**  
Not covered in this one.

**Why we did it this way**
- When an experiment would be unfair or harmful, we study what already happened.
- Fraud or not is a yes or no, so chi-square.
- We practised the reject rule: p low, null must go.

### 5. PhonePe: Referral vs Paid Ads

**The question:** PhonePe gives both people ₹50 for a referral, and also runs paid ads.

**Step 1: What is happening?**  
Two ways to win new users: referrals (cashback to both) and paid ads.

**Step 2: Why is it happening?**  
A referred person arrives with a friend's trust, while an ad user has no context. Referrals usually have a lower cost to acquire a customer (CAC).

**Step 3: What do we track?**  
Customer lifetime value (LTV), compared with CAC.

**Step 4: How do we prove it?**  
Compare average LTV of referred users and ad users with a t-test, because we compare the averages of two groups. Significance level 5%, and a confidence interval for the size of the gap.

**Step 5: What do we decide?**  
Not covered in this one.

**Why we did it this way**
- Cheap customers are not useful unless they also stay and spend, so we looked at LTV.
- LTV is a number (an average), so a t-test instead of chi-square.
- We learned to match the test to the kind of data.

### 6. UPI: Payments Failing at the Authentication Step

**The question:** People start UPI payments but many do not complete at the PIN or OTP step.

**Step 1: What is happening?**  
Payments are started but fail or are abandoned at the bank authentication step, and users retry.

**Step 2: Why is it happening?**  
A wrong PIN or a bank mismatch, a slow bank server that delivers the OTP late, and too many attempts that lock the account.

**Step 3: What do we track?**  
Funnel analysis, with the drop-off rate at the authentication step.

**Step 4: How do we prove it?**  
Compare the time the OTP was requested with the time it arrived to get the delay. We cannot choose to delay OTPs, so it is an observational study. Delay in seconds is a number and success or failure is yes or no, so logistic regression, read as an odds ratio.

**Step 5: What do we decide?**  
Not covered in this one.

**Why we did it this way**
- We looked at the whole journey as a funnel to find where people leave.
- We used timestamps we already have to test whether delay is the cause.
- A number predicting a yes or no points to logistic regression.

### 7. BNPL: Rising Defaults

**The question:** Defaults are creeping up, but tightening approvals would shrink growth.

**Step 1: What is happening?**  
Default rates are rising, and investors watch growth this quarter.

**Step 2: Why is it happening?**  
Rising defaults send a signal to other users that defaulting is fine, which hurts trust. We should not treat all users the same.

**Step 3: What do we track?**  
A risk score built from credit history, CIBIL score, past repayments, spending pattern, income and order size.

**Step 4: How do we prove it?**  
Risk score (a number) against default (yes or no): logistic regression.

**Step 5: What do we decide?**  
Do not tighten for everyone. Find the risky segments, approve low-risk users freely and look harder at high-risk ones.

**Why we did it this way**
- It was an owner question, so we weighed growth against risk.
- Targeting risky segments protects growth better than a blanket rule.
- Score against default is a number predicting a yes or no.

### 8. Savings App: Round-up Feature

**The question:** Most people turn on round-ups on day one, but over half turn it off by week three.

**Step 1: What is happening?**  
Over half of users switch off the round-up by week 3, quietly. Session recordings show people open the summary screen and leave.

**Step 2: Why is it happening?**  
Small amounts feel pointless, and the screen shows only numbers with no breakdown and no reason to stay.

**Step 3: What do we track?**  
Not covered in this one.

**Step 4: How do we prove it?**  
Not covered in this one.

**Step 5: What do we decide?**  
Show how each purchase adds to savings, add streak-style progress, and show a projection labelled "estimated" based on the user's own spending, not a flat promise. A wrong promise breaks trust.

**Why we did it this way**
- We started with the user's feeling, then fixed the screen.
- Personal numbers are fairer than one number for everyone.
- The word "estimated" protects trust and keeps us honest.

### 9. KYC: Third-party API Slowing Signups

**The question:** Signup fails with a 15 to 20 second loader and then "Verification failed".

**Step 1: What is happening?**  
Signups fail more often. Users submit the form, wait 15 to 20 seconds and then see an error.

**Step 2: Why is it happening?**  
We suspect the third-party KYC service, not our own app, but we need proof.

**Step 3: What do we track?**  
API response time and the status codes of that single call.

**Step 4: How do we prove it?**  
Not covered in this one.

**Step 5: What do we decide?**  
First prove it with the API logs. 500 errors or timeouts mean their side, 400 errors mean our side. Then decide: wait, find another provider, offer a choice or build our own.

**Why we did it this way**
- We looked for proof in the data before blaming anyone.
- Status codes tell us whose side the problem is on.
- Response time shows a slow service even when it does not fully fail.

### 10. Wallet: Two Dashboards, Two MAU Numbers

**The question:** Product shows 1.2 million monthly active users and finance shows 900,000.

**Step 1: What is happening?**  
Two honest dashboards show different MAU for the same month.

**Step 2: Why is it happening?**  
They use different definitions. Product counts anyone who opened the app. Finance counts anyone who made a transaction.

**Step 3: What do we track?**  
MAU is anyone who opened the app that month. Finance's number is renamed monthly transacting users (successful transactions, distinct users).

**Step 4: How do we prove it?**  
Not needed, because this was a definition problem.

**Step 5: What do we decide?**  
Define each metric once in one shared model (a semantic model with DAX measures) and have both dashboards read from it. This is a single source of truth.

**Why we did it this way**
- Two numbers that disagree usually mean two definitions.
- Giving each metric its own name stops the confusion.
- One shared place for the definition stops the numbers drifting apart.

### 11. Nightly Job: Missing Evening Transactions

**The question:** The finance dashboard misses the last 2 to 3 hours of yesterday's transactions every morning.

**Step 1: What is happening?**  
Numbers look low in the morning and jump by afternoon.

**Step 2: Why is it happening?**  
The nightly job runs at 9 PM, before the day is over. Whatever arrives later waits for the next run.

**Step 3: What do we track?**  
Not covered in this one.

**Step 4: How do we prove it?**  
Not covered in this one.

**Step 5: What do we decide?**  
Run the job after the day's data has finished and re-check yesterday for late arrivals. Hourly runs give fresher data but cost more and are more complex. Real-time push is the costliest, so it depends on how fresh the finance team needs it.

**Why we did it this way**
- We worked out why numbers jump later by following the data trip.
- Freshness and cost always pull against each other.
- We matched the fix to what the business really needs.

### 12. Chatbot: Satisfaction Dipped

**The question:** CSAT fell from 4.3 to 4.1 after the support chatbot launched.

**Step 1: What is happening?**  
Average satisfaction rating (CSAT) slipped a little after the chatbot launched. Support blames the bot, the bot team says it is normal movement.

**Step 2: Why is it happening?**  
The bot may handle the wrong questions, customers may find it hard to explain things to it, or the mix of questions may have changed.

**Step 3: What do we track?**  
CSAT, the average rating out of 5.

**Step 4: How do we prove it?**  
We compare two averages, so a t-test. Random assignment (A/B) between the old and the improved bot at the same time. A p-value of 0.40 means we cannot claim the drop is real.

**Step 5: What do we decide?**  
Improve the bot instead of pulling it, and test the old and improved bot at the same time.

**Why we did it this way**
- Neither side was proven right, so we looked for what to check.
- Ratings are numbers, so we compared averages with a t-test.
- Random assignment removes the festive-season and mix-of-questions effects.

### 13. Pay Rent with a Credit Card

**The question:** 40,000 users tried a rent payment feature with a 1% fee, but most used it once or twice.

**Step 1: What is happening?**  
Many tried it but few came back, and ARPU barely moved.

**Step 2: Why is it happening?**  
The 1% fee feels like a loss, there is no reward for paying it, people go back to apps they trust, and 40,000 only counts people who tried it once.

**Step 3: What do we track?**  
Repeat rate among the users who tried the feature.

**Step 4: How do we prove it?**  
A/B test: reward versus no reward. Each user either repeated or not, so chi-square.

**Step 5: What do we decide?**  
Keep the reward only if a repeat user's LTV is higher than the reward costs. Use caps or tiers to protect margin.

**Why we did it this way**
- Repeat use matters more than the first try.
- Counting only the people who tried the feature gives a cleaner number than ARPU.
- LTV against reward cost is the owner's rule for any incentive.

### 14. UPI: Double Charge on Weak Network

**The question:** On a weak network users tap Pay again and money is deducted twice.

**Step 1: What is happening?**  
Users in weak-network areas see "Something went wrong", tap Pay again, and some are charged twice. The refund takes 2 to 3 days.

**Step 2: Why is it happening?**  
A timeout means the phone does not know the result. "Something went wrong" reads like "failed", so the user pays again, and the system treats the second tap as a new payment.

**Step 3: What do we track?**  
Duplicate payment rate, and refund wait time.

**Step 4: How do we prove it?**  
Before versus after the fix. It is observational (we cannot keep the old behaviour on purpose). Each payment is duplicated yes or no, so chi-square.

**Step 5: What do we decide?**  
Fix the screen message first ("Checking your payment, do not pay again"), then add an idempotency key so a retry cannot charge twice, then speed up refunds.

**Why we did it this way**
- A timeout does not mean failure, only that we do not know.
- An idempotency key is created once per payment, so a retry carries the same key.
- The cheapest fix (the message) goes first.

### 15. Loan App: EMI Paid but Still Showing Due

**The question:** Users pay their EMI but the app still shows due and some get late fees.

**Step 1: What is happening?**  
Money was debited, but the app showed "EMI due" for hours, and a few users got late fee notices.

**Step 2: Why is it happening?**  
The payment gateway tells the app by a webhook (the gateway calls the app). That call did not get through (the app was slow, down or timed out), and the gateway retries only after a gap.

**Step 3: What do we track?**  
Payment-to-confirmation delay, and the wrong late-fee rate.

**Step 4: How do we prove it?**  
Before versus after on the wrong late-fee rate. It is a percentage, so chi-square.

**Step 5: What do we decide?**  
Do not fine anyone until the app has checked the gateway directly, and add a regular check (reconciliation) as a backup for missed webhooks.

**Why we did it this way**
- We learned which side calls which side in a webhook.
- The real harm was the wrong fee, so we measured that.
- A backup check handles the cases where a message is lost.

### 16. Banking App: Salary Day Slowdown

**The question:** Lakhs of users check their balance on salary day and the app slows down.

**Step 1: What is happening?**  
On salary day the app gets slow because so many people open it at the same moment.

**Step 2: Why is it happening?**  
Too many requests at once for the servers, with nothing to spread the load. Caching the live balance would show old numbers.

**Step 3: What do we track?**  
Latency (how long a reply takes) and throughput (requests handled per second).

**Step 4: How do we prove it?**  
Salary day before versus after the fix, comparing the average reply time (t-test).

**Step 5: What do we decide?**  
Add a load balancer and rent extra servers only for the busy days (cloud computing, autoscaling). Cache FAQs but not the live balance.

**Why we did it this way**
- A cache is for things that rarely change, not a balance people act on.
- Renting capacity avoids paying for servers that sit idle most of the month.
- Speed against accuracy: the live balance has to be right.

### 17. Banking App: Someone Guessing PINs

**The question:** A script tries thousands of 4-digit PINs on one account.

**Step 1: What is happening?**  
A script tries thousands of PINs in a few minutes.

**Step 2: Why is it happening?**  
There is no cap on how many attempts are allowed.

**Step 3: What do we track?**  
Failed attempts per account per minute (or the share of accounts attacked).

**Step 4: How do we prove it?**  
Before versus after the cap. It is observational. The average failed attempts is a t-test, and the share of accounts attacked is chi-square.

**Step 5: What do we decide?**  
Cap attempts per account and per device (rate limiting), and give genuine users who get locked out an OTP route.

**Why we did it this way**
- A cap stops guessing, but it also locks out forgetful users, so we added a way back in.
- A script can spread guesses over many accounts, so we cap per device too.
- We learned the name: rate limiting.

### 18. SIP: Debits on the 1st of the Month

**The question:** Lakhs of SIP debits trigger on the 1st and the app slows down.

**Step 1: What is happening?**  
SIP debits trigger together. Some are late, and low-balance users see only "SIP failed".

**Step 2: Why is it happening?**  
Too much load at one moment, and a vague message that makes users blame the app.

**Step 3: What do we track?**  
Delayed-debit rate and average delay in minutes, plus SIP churn and the recovery rate (failed SIPs that restart).

**Step 4: How do we prove it?**  
Chi-square for the delayed-debit rate, t-test for the average delay.

**Step 5: What do we decide?**  
Spread the debits across the day (a queue), tell users in advance, remind them before the date to keep a balance, and nudge failed SIPs to restart.

**Why we did it this way**
- A queue turns a spike into a steady flow.
- Two different problems (delay and low balance) get two different messages.
- Users keep control: we nudge, we do not force.

### 19. Card App: Slow Transaction History

**The question:** Heavy users wait 8 to 10 seconds, but the average load time looks fine.

**Step 1: What is happening?**  
Users with thousands of transactions stare at a blank screen, while light users load instantly.

**Step 2: Why is it happening?**  
The app loads the whole history at once, and the average load time hides the heavy users.

**Step 3: What do we track?**  
p95 and average load time split by number of transactions, plus the drop-off rate on that screen.

**Step 4: How do we prove it?**  
t-test for the average load time, chi-square for the drop-off rate, and a direct comparison for p95.

**Step 5: What do we decide?**  
Use pagination (a small page first, more as the user scrolls) and add search and date filters.

**Why we did it this way**
- Averages can hide a bad experience for a smaller group.
- p95 shows how slow the slowest 5% have it.
- Filters help people find old transactions without scrolling.

### 20. Neobank: Signup Bonus Campaign

**The question:** A ₹500 signup bonus doubled signups but active users did not grow.

**Step 1: What is happening?**  
Signups doubled, but three months later active users barely grew and ARPU fell.

**Step 2: Why is it happening?**  
The bonus attracted people with no reason to stay, and ARPU divides revenue by a bigger group.

**Step 3: What do we track?**  
Cohort retention (October against earlier cohorts), CAC including the bonus, and LTV.

**Step 4: How do we prove it?**  
Observational study (the campaign already happened). Is each user still active at 90 days, yes or no: chi-square.

**Step 5: What do we decide?**  
Pay the bonus only after a real action, like a first transaction, and run referrals the same way.

**Why we did it this way**
- We compared groups that joined at the same age to be fair.
- A cheap signup that never uses the product is not a customer.
- An incentive after an action attracts users, not just signups.

### 21. Card Rewards: Spend Shown Too Low

**The question:** The app shows lower spend than customers made, and some missed a reward tier.

**Step 1: What is happening?**  
No errors anywhere, but spend looks low and a few customers missed a tier by a little.

**Step 2: Why is it happening?**  
Late-arriving transactions that missed the nightly run, and a cleaning step that wrongly removed real transactions.

**Step 3: What do we track?**  
Nightly reconciliation (payments system total against warehouse total) and the mismatch rate.

**Step 4: How do we prove it?**  
Compare nightly mismatch rates before and after the fix with a t-test, and compare per transaction (missing yes or no) with chi-square.

**Step 5: What do we decide?**  
Backfill the missing data, move to ELT and keep the raw data so rules can be fixed and re-run, limit who can see raw data, and make it right for every affected customer.

**Why we did it this way**
- With no error, the only way to catch it is to compare two totals.
- ELT keeps the original data, which ETL does not.
- Customers get the reward they earned first, and a small gesture after.

### 22. Insurance: Claim Stuck on "Under Review"

**The question:** Claims show "Under review" for 10 to 15 days, past the 7-day promise.

**Step 1: What is happening?**  
Some claims were really settled in 3 days but the screen never updated, and others were stuck on a missing document.

**Step 2: Why is it happening?**  
The screen is out of sync with the claims system, many statuses collapse into one label, and customers are never told what is missing.

**Step 3: What do we track?**  
SLA breach rate and the status update delay.

**Step 4: How do we prove it?**  
Chi-square for the breach rate, t-test for the average delay, before versus after.

**Step 5: What do we decide?**  
Alert customers about missing documents first, fix the sync, then show detailed statuses. Use push notifications.

**Why we did it this way**
- People cannot fix what they cannot see.
- A cache would show old statuses, so it is a bad idea here.
- The missing-document alert is cheap and fixes the most painful case.

### 23. Collections: Recovery Drops After 30 DPD

**The question:** Recovery falls sharply after 30 days past due, and over-calling brings bad reviews.

**Step 1: What is happening?**  
The team wants to reach out earlier, but customers complain about too many calls.

**Step 2: Why is it happening?**  
There are three kinds of customers (forgetful, cannot pay, will not pay) and they all get the same treatment.

**Step 3: What do we track?**  
Recovery rate, contacts per customer with the complaint rate, and cost to collect.

**Step 4: How do we prove it?**  
Test inside one segment, assigning at random, so good payers are not compared with bad ones. Chi-square for the share who paid, t-test for the average number of calls.

**Step 5: What do we decide?**  
Put the savings where effort changes the outcome, roll out in phases, and re-score customers every month.

**Why we did it this way**
- Comparing good payers with fewer calls to others would be unfair (selection bias).
- Random assignment inside one segment is fair and clean.
- Customers change, so the score has to be refreshed.

### 24. Video KYC: Face Match Threshold

**The question:** A selfie passes at a score of 80 or more, and genuine users fail in dim light.

**Step 1: What is happening?**  
Genuine users fail the selfie step and give up, while Risk worries that a lower bar lets fake identities in.

**Step 2: Why is it happening?**  
Bad light, a weak camera or an old ID photo lowers the score, and a plain "failed" gives no way to fix it.

**Step 3: What do we track?**  
Step pass rate and drop-off rate (product), false accept rate and false reject rate (risk).

**Step 4: How do we prove it?**  
A/B test with the threshold fixed at 80, comparing the share who pass (chi-square).

**Step 5: What do we decide?**  
Check photo quality before the selfie, give specific messages, create a grey zone of 70 to 79 with a capped retry, and use manual review for what stays unclear.

**Why we did it this way**
- Both teams were partly right, so we looked for a design that serves both.
- The test was fair because the threshold did not change.
- A retry cap stops people from trying until a fake passes.

### 25. Card Disputes: False Disputes

**The question:** An 8-field dispute form loses people halfway, and many disputes are for purchases the customer made.

**Step 1: What is happening?**  
Users abandon the form, and a large share of submitted disputes turn out to be genuine purchases.

**Step 2: Why is it happening?**  
Friction from a long form, unfamiliar merchant names, forgotten purchases, and charges from a family member or a subscription.

**Step 3: What do we track?**  
Drop-off rate and false dispute rate.

**Step 4: How do we prove it?**  
A/B test. Both measures are yes or no per row, so chi-square for both.

**Step 5: What do we decide?**  
Show a "Do you recognise this?" screen for unsure customers, and block the card at once if the customer says it is fraud.

**Why we did it this way**
- The "unsure" and "it's fraud" customers need different paths.
- Each row is a yes or no, so the test is chi-square.
- A fraud victim should never face extra steps.

### 26. Merchant Payouts: Bank C Failures

**The question:** Settlement success fell from 99.3% to 98.7%, mostly at one bank.

**Step 1: What is happening?**  
Payouts to merchants failing more often, and merchants calling about money not received. The drop sits almost entirely in Bank C (99.3% to 94.0%).

**Step 2: Why is it happening?**  
Bank C being slow or limiting requests, or a changed token (the digital proof that it is us calling). Wrong account details do not fit a sudden one-week jump at one bank.

**Step 3: What do we track?**  
Settlement success rate and on-time settlement rate, by bank.

**Step 4: How do we prove it?**  
Observational study (we cannot choose which payouts fail). Success or failure is yes or no, so chi-square.

**Step 5: What do we decide?**  
Apologise to the affected merchants, retry the failed payouts through another route, and set a daily alert on each bank's success rate.

**Why we did it this way**
- We found the problem by splitting the numbers by bank.
- We grouped failure reasons to tell the causes apart.
- A daily by-bank alert finds the next one before merchants call.

### 27. Fraud Rule: Blocking Genuine Customers

**The question:** A rule blocks online payments above ₹20,000 from a new device, and 97% of the blocked were genuine.

**Step 1: What is happening?**  
Of 50,000 blocked transactions only about 3% were real fraud. The other 97% were genuine customers.

**Step 2: Why is it happening?**  
The rule looks only at amount and device, ignores the customer's usual spending, and can only block.

**Step 3: What do we track?**  
False positive rate (genuine blocked), miss rate (fraud let through), and precision (how often a block is right).

**Step 4: How do we prove it?**  
A/B test on a small slice. Blocked a genuine customer, yes or no: chi-square.

**Step 5: What do we decide?**  
Use step-up authentication in tiers: allow what looks normal, ask for an OTP or face check on the unusual, and block only the very risky.

**Why we did it this way**
- Blocking a genuine customer is a Type I error (a false alarm), and letting fraud through is a Type II error.
- Every extra step loses some customers, so friction goes only where the risk is.
- A small slice first keeps the test safe.

### 28. BNPL: Choosing the Score Cut-off

**The question:** Product wants a lower credit-score cut-off and Risk wants to keep it at 700.

**Step 1: What is happening?**  
Default rates were 12%, 6%, 3% and 1.2% in the four score bands, falling as the score rises.

**Step 2: Why is it happening?**  
A credit score summarises past repayment behaviour, which predicts future repayment.

**Step 3: What do we track?**  
Expected profit per loan for each band, plus the default rate.

**Step 4: How do we prove it?**  
Observational study. Each loan either defaulted or not: chi-square.

**Step 5: What do we decide?**  
Lower the cut-off to 650, roll out in stages with smaller limits first, watch the default rate monthly, and re-run the numbers as new data comes in.

**Why we did it this way**
- Counting people instead of adding percentages kept the maths honest.
- Money earned minus money lost, per 100 loans, tells us if a band is worth it.
- A staged rollout protects us if the loss per default turns out higher.

### 29. AML: Too Many Alerts

**The question:** A rule flags any account with more than ₹5 lakh deposited in a day, and the review team cannot keep up.

**Step 1: What is happening?**  
12,000 alerts in a month, 5,280 reviewed (8 analysts x 30 a day x 22 days), so 6,720 waiting, and only 2% really suspicious.

**Step 2: Why is it happening?**  
A flat rule flags genuine businesses in the same way as suspicious accounts.

**Step 3: What do we track?**  
False alert rate, precision, backlog and time to review.

**Step 4: How do we prove it?**  
Observational study (we should not leave suspicious cases on the old rule). Chi-square for suspicious or not, t-test for the average hours to review.

**Step 5: What do we decide?**  
Judge each customer against their own and similar customers' patterns, keep a few fixed rules as a safety net, and plan for new accounts and for criminals who act normal first.

**Why we did it this way**
- Doing the maths on capacity showed the backlog was built in.
- Raising the bar only hides the problem.
- New customers have no history, so we compare them to similar ones.

### 30. Investing App: First-investment Screen

**The question:** About half the users who link a bank account never make a first investment.

**Step 1: What is happening?**  
After KYC and bank linking users land on a list of over 1,200 funds with no explanation, and half never invest.

**Step 2: Why is it happening?**  
Too many choices, no explanation, no guidance on which fund suits them, and a trust problem.

**Step 3: What do we track?**  
Step conversion rate, with time on screen and actions taken as support.

**Step 4: How do we prove it?**  
A/B test. Each user invests or not: chi-square.

**Step 5: What do we decide?**  
Ask the user's goal first, show a short list of suggested funds with risk labels and plain explanations, keep search and filters for those who know what they want, and use similar users to suggest for a new user.

**Why we did it this way**
- The user's mind on the screen was the real problem, so we designed for it.
- Filters help people who know what they want, but not first-timers.
- A new user has no history, so we use similar customers.

### 31. Wallet: Balance Wrong for 10 to 30 Seconds

**The question:** After moving balance and history to a copy of the database, users see old balances.

**Step 1: What is happening?**  
A user pays, but the balance shows the old amount for 10 to 30 seconds, and some pay twice.

**Step 2: Why is it happening?**  
The balance screen reads from a replica (a read-only copy). It has not received the new number yet: replication lag.

**Step 3: What do we track?**  
Replication lag (average and p95), complaint rate and duplicate payment rate.

**Step 4: How do we prove it?**  
Observational study. Duplicate payment, yes or no: chi-square.

**Step 5: What do we decide?**  
Show a clear message, and read just the balance from the main database while the heavy history list stays on the replica.

**Why we did it this way**
- The replica answers quickly, but with old data.
- Not everything on a screen needs the same freshness.
- A message calms users while the number catches up.

### 32. Insurance App: Claims API Change

**The question:** A blank claims screen appears after the insurer switches off the old API version.

**Step 1: What is happening?**  
After the insurer switched off version 1, a third of users saw a blank or "Status unavailable" screen.

**Step 2: Why is it happening?**  
Old app versions still call v1 and expect the old field name. The team assumed users would update on their own.

**Step 3: What do we track?**  
Update adoption rate, v1 traffic, and complaint rate.

**Step 4: How do we prove it?**  
A/B test of two reminders (banner against full screen) on whether the user updates within 7 days: chi-square.

**Step 5: What do we decide?**  
Remind users early, show a clear message in the old app, and use a forced update only as a last resort.

**Why we did it this way**
- We looked at the user side, not only the code.
- v1 traffic tells us when switching off is safe.
- A clear message beats a blank screen.

### 33. Card Offers: Three Groups

**The question:** 15,000 cards are split into cashback, dining points and no change, and the dining group spends the most.

**Step 1: What is happening?**  
Group A is ₹700 above the control group and Group B is ₹1,600 above.

**Step 2: Why is it happening?**  
The gap could be luck, customers might have moved dining spend onto this card, and the cost of each offer was not counted.

**Step 3: What do we track?**  
ROI of each offer, plus average spend per card.

**Step 4: How do we prove it?**  
Three groups, averages, and random assignment: A/B/C with ANOVA, then pairwise comparisons.

**Step 5: What do we decide?**  
Do not roll out on one month. Run it longer, expand in stages with a control group, and judge by ROI.

**Why we did it this way**
- With three groups we use ANOVA, not a t-test.
- The first month of an offer can look better than it will later (novelty effect).
- More spend is only good if it earns more than the reward costs.

### 34. UPI: Collect Request Scam

**The question:** Fraudsters send a "refund" collect request and users approve it with their PIN.

**Step 1: What is happening?**  
Victims think they are receiving money, enter their PIN and pay.

**Step 2: Why is it happening?**  
A big green Approve button, the word "refund", a small grey amount, and users not knowing you never need a PIN to receive money.

**Step 3: What do we track?**  
Fraud rate per 1,000 collect requests, fraud loss, and median time to approve.

**Step 4: How do we prove it?**  
Observational before-and-after. Approved and later reported as fraud, yes or no: chi-square.

**Step 5: What do we decide?**  
Make the screen clear ("You will PAY"), warn more for unknown senders only, and add a one-tap report button.

**Why we did it this way**
- The screen made the wrong things big and easy.
- Extra warnings go only where the risk is, so honest requests stay smooth.
- A before-and-after is fair here, because we cannot keep the old screen on purpose.

### 35. Wallet: Balance and History Disagree

**The question:** A wallet's balance is not the same as the total of its history, mostly after refunds.

**Step 1: What is happening?**  
A few thousand wallets show a balance that does not match their history.

**Step 2: Why is it happening?**  
A refund needs two changes (history and balance). One saved and the other did not.

**Step 3: What do we track?**  
Mismatch rate per 1,000 wallets and the median mismatch amount.

**Step 4: How do we prove it?**  
Observational study. A wallet is mismatched or not: chi-square.

**Step 5: What do we decide?**  
Make the two changes one all-or-nothing step, make the balance the sum of ledger lines, correct the wrong wallets with a clear message, and add a daily check.

**Why we did it this way**
- A half-done update can be silent, with no error to see.
- In a ledger the balance is built from the history, so they cannot disagree.
- A daily reconciliation catches it before customers do.

---

## E-commerce and Retail

### 1. Myntra: Lag When Switching Address

**The question:** The Myntra product page sometimes lags when you switch the delivery address.

**Step 1: What is happening?**  
The lag happens only sometimes, when switching the address, close to checkout.

**Step 2: Why is it happening?**  
Each address change makes the app check the new pincode in real time (delivery days, couriers, express or not). This is called a serviceability check.

**Step 3: What do we track?**  
Conversion rate, and trust in the app.

**Step 4: How do we prove it?**  
Not covered in this one.

**Step 5: What do we decide?**  
Not covered. We noted that a lag near checkout is costly, because the user is almost done buying.

**Why we did it this way**
- We started from what the user saw instead of guessing.
- We asked what the app has to work out again when the address changes.
- We linked a small delay to drop-off (latency-induced abandonment).

### 2. Flipkart: Image Search and Brand Search

**The question:** Image search for a t-shirt returned magnifying glasses and books, and typing the brand name did not help.

**Step 1: What is happening?**  
Two failures in a row, and the user left for Google.

**Step 2: Why is it happening?**  
Image search probably sent the placeholder text "visual search" as the query instead of the image. Typing "Max" matched the word and not the brand (query disambiguation).

**Step 3: What do we track?**  
Not covered in this one.

**Step 4: How do we prove it?**  
Not covered in this one.

**Step 5: What do we decide?**  
Fix text search first. More people type than use image search, so it reaches more users (effort against reach, the idea behind RICE).

**Why we did it this way**
- We found two separate bugs, not one.
- We named a root cause for each.
- We corrected our own prioritisation when pushed: easy to fix is not the same as high impact.

### 3. Amazon: 4-star Filter on by Default

**The question:** Amazon pre-selects the "4 stars and above" filter in search results.

**Step 1: What is happening?**  
A rating filter is already on before the user taps anything.

**Step 2: Why is it happening?**  
Lower-rated products are returned more often, and each return costs Amazon money (pickup, handling, refund). A default filter is a way of reducing returns.

**Step 3: What do we track?**  
Return rate (the share of orders returned).

**Step 4: How do we prove it?**  
A/B test: filter on by default against off, and compare the return rates.

**Step 5: What do we decide?**  
Not covered in this one.

**Why we did it this way**
- We thought about Amazon's side, not just the customer's.
- We turned a design choice into a number we can compare.
- A/B testing proves the filter causes the change.

### 4. D2C Skincare: Checkout Redesign or Festive Sale

**The question:** A shorter checkout takes 2 weeks and would delay the festive sale.

**Step 1: What is happening?**  
The checkout has 6 fields. Cutting it to 3 takes 2 weeks of engineering and delays the sale by the same time.

**Step 2: Why is it happening?**  
It is a tradeoff: festive revenue now against checkout friction later. The 3-field checkout uses a pincode lookup (an API), and a wrong auto-fill in a remote area can cost real money in shipping.

**Step 3: What do we track?**  
Not covered in this one.

**Step 4: How do we prove it?**  
Not covered in this one.

**Step 5: What do we decide?**  
Launch the sale on time with the current checkout, build the shorter one alongside or after, let customers edit auto-filled fields, and load test before the sale because festive traffic comes in spikes.

**Why we did it this way**
- "It's hard to decide" is a fine answer if both sides are reasoned.
- We separated what is revenue-critical from what can wait.
- We covered edge cases and load, which are the things that break at scale.

### 5. Marketplace: Speed of Ticket Resolution

**The question:** Customers whose tickets are solved in 24 hours behave differently from those who wait 3 days.

**Step 1: What is happening?**  
Fast and slow resolution seem to lead to different repeat purchase behaviour.

**Step 2: Why is it happening?**  
Fast resolution builds trust. Slow resolution feels like a waste of time, and the customer buys the same thing on another platform.

**Step 3: What do we track?**  
Repeat purchases in the next 90 days, or days until the next purchase.

**Step 4: How do we prove it?**  
Resolution time is a number and repeat purchases is a number: linear regression.

**Step 5: What do we decide?**  
Not covered in this one.

**Why we did it this way**
- Both measures are numbers, so we looked at a number against a number.
- Regression tells us how much repeat purchases change per extra day.
- We separated resolution from speed of resolution.

### 6. Flash Sale: Crash and Overselling

**The question:** 50,000 users try to buy 500 units in 10 seconds.

**Step 1: What is happening?**  
The app crashes at 12:00 PM, and more than 500 units get sold and are cancelled later.

**Step 2: Why is it happening?**  
The first problem is a thundering herd, many users at the same instant. The second is a race condition: the stock check and the stock reduction are separate steps, so many requests see "available".

**Step 3: What do we track?**  
Not covered in this one.

**Step 4: How do we prove it?**  
Not covered in this one.

**Step 5: What do we decide?**  
Make "check stock and reduce it" one locked step (atomic), and prepare the system for the spike.

**Why we did it this way**
- We separated two problems that looked like one.
- We used the key-and-door idea: two people cannot both get the last key.
- We named both ideas so we can recognise them again.

---

## Big Tech, Social Media and Streaming

### 1. Instagram: Edit Suggestions on Posting

**The question:** Instagram suggests edits and filters when you post a photo.

**Step 1: What is happening?**  
Edit suggestions show up at the moment of posting.

**Step 2: Why is it happening?**  
Instagram learns your taste, and a better-looking post gets more likes and comments. That makes you post again and keeps other people scrolling.

**Step 3: What do we track?**  
Engagement (the engagement loop).

**Step 4: How do we prove it?**  
Not covered in this one.

**Step 5: What do we decide?**  
Not covered in this one.

**Why we did it this way**
- We followed one small feature through to the whole platform.
- The same step helped the poster and everyone else.
- We named the engagement loop.

### 2. Netflix: Autoplay Next Episode

**The question:** The next episode starts by itself a few seconds after one ends.

**Step 1: What is happening?**  
Autoplay starts the next episode without any tap.

**Step 2: Why is it happening?**  
Minutes watched predicts whether someone keeps paying, and autoplay increases minutes.

**Step 3: What do we track?**  
Engagement trend month over month. A decline matters more than a low total.

**Step 4: How do we prove it?**  
Not covered in this one.

**Step 5: What do we decide?**  
Not covered in this one.

**Why we did it this way**
- We connected a feature to its real purpose (keeping subscribers).
- The direction of change is a stronger signal than one number.
- We borrowed the idea of dormancy from fintech.

### 3. Spotify: Ads Get More Frequent as You Listen

**The question:** Ads appear more often the longer you listen in one sitting.

**Step 1: What is happening?**  
Ads become more frequent after 20 to 25 minutes of listening.

**Step 2: Why is it happening?**  
Interrupting when people are most into the music hurts most, so Premium feels like relief.

**Step 3: What do we track?**  
Conversion rate from free to Premium.

**Step 4: How do we prove it?**  
A/B test: ramping frequency against flat frequency. Upgrade is yes or no, so chi-square at 5%. A p-value below 0.05 means ramping really drives upgrades. A confidence interval shows how big the lift is.

**Step 5: What do we decide?**  
Not covered in this one.

**Why we did it this way**
- We built the metric and the test ourselves, step by step.
- A yes or no per user is chi-square.
- We practised the reject rule.

### 4. Instagram: Reels from Strangers

**The question:** Instagram shows Reels from accounts you do not follow.

**Step 1: What is happening?**  
Your feed fills with Reels from people you don't follow.

**Step 2: Why is it happening?**  
Content that is already proven popular predicts attention better than a follow does, and it feeds the engagement loop.

**Step 3: What do we track?**  
Retention rate (do users come back).

**Step 4: How do we prove it?**  
A/B test: a feed full of stranger Reels against a follow-based feed. Retained or not is yes or no: chi-square.

**Step 5: What do we decide?**  
Not covered in this one.

**Why we did it this way**
- Retention rate is different from DAU/MAU and conversion rate.
- A/B is fair here, unlike fraud or cancellations.
- We got the reject rule right again.

### 5. YouTube: Creators Turning Ads Off

**The question:** Mid-size creators are turning off ads even though ads are their main income.

**Step 1: What is happening?**  
Creators with 100K to 500K subscribers increasingly disable ads.

**Step 2: Why is it happening?**  
Too many ads hurt watch time and retention, which hurts recommendations, so they trade ad income for reach.

**Step 3: What do we track?**  
The share of creators with ads off, by tier.

**Step 4: How do we prove it?**  
Tier (a category) against ads off (yes or no): chi-square. Subscriber count (a number) against ads off (yes or no): logistic regression.

**Step 5: What do we decide?**  
Not covered in this one.

**Why we did it this way**
- The kind of input decides the test.
- We looked at it as a trade between income now and reach later.
- We practised telling chi-square and logistic regression apart.

### 6. Google Maps: Crowd Levels

**The question:** Google wants to show how busy restaurants and shops are.

**Step 1: What is happening?**  
A new "usually busy" indicator is planned.

**Step 2: Why is it happening?**  
The data comes from anonymised phone locations. Only people with location turned on are counted, so the sample is biased.

**Step 3: What do we track?**  
Not covered in this one.

**Step 4: How do we prove it?**  
Not covered in this one.

**Step 5: What do we decide?**  
A wrong "not busy" hurts Google (trust), the restaurant (overcrowding) and the customer (a long wait).

**Why we did it this way**
- We asked where the data comes from before trusting it.
- We spotted sampling bias.
- We looked at who is hurt by a wrong signal.

### 7. Spotify Wrapped: Launch Day

**The question:** Tens of millions of people open Wrapped within hours.

**Step 1: What is happening?**  
A huge spike of users all wanting a summary of their year.

**Step 2: Why is it happening?**  
Compute each summary in advance (a batch job) instead of at the moment of tapping. This avoids a thundering herd and lets us test before launch. The risks are wrong joins and duplicate plays.

**Step 3: What do we track?**  
Not a metric question. We used checks instead.

**Step 4: How do we prove it?**  
Hand-check a few users against the raw logs, and use a sanity check: total minutes can never be more than the minutes in a year.

**Step 5: What do we decide?**  
Not covered in this one.

**Why we did it this way**
- Precomputing turns a rush into scheduled work.
- A duplicate key in a table can double the numbers after a join.
- A sanity check catches bugs that average numbers hide.

### 8. WhatsApp: Message to an Offline Friend

**The question:** You message a friend whose phone is off and you see one tick.

**Step 1: What is happening?**  
One grey tick for an hour, then two ticks.

**Step 2: Why is it happening?**  
The message waits on WhatsApp's server. When the phone reconnects, the server pushes it, and the ticks update.

**Step 3: What do we track?**  
Not covered in this one.

**Step 4: How do we prove it?**  
Not covered in this one.

**Step 5: What do we decide?**  
Not covered in this one.

**Why we did it this way**
- Push means the server tells the phone, instead of the phone asking.
- We followed the message step by step.
- One tick and two ticks tell us where the message is.

---

## Food Delivery

### 1. Swiggy: Free Delivery Nudge

**The question:** At checkout, Swiggy says to add a little more for free delivery and suggests items.

**Step 1: What is happening?**  
A nudge appears near the end of the order, when the cart is almost done.

**Step 2: Why is it happening?**  
Checkout is when Swiggy has your order data, so suggestions fit. "Free delivery" turns a fee into a saving. People feel a fee more than they feel a discount (loss aversion).

**Step 3: What do we track?**  
Average order value (AOV).

**Step 4: How do we prove it?**  
Not covered in this one.

**Step 5: What do we decide?**  
Not covered in this one.

**Why we did it this way**
- We separated timing from psychology.
- We named loss aversion.
- We picked the metric that matches the goal.

### 2. Zomato: Restaurant Ads

**The question:** Some restaurants appear at the top of search with an "Ad" tag.

**Step 1: What is happening?**  
Paid placement is shown at the top.

**Step 2: Why is it happening?**  
New or low-rated restaurants cannot win on reviews yet, so paying for visibility is their only way to be discovered.

**Step 3: What do we track?**  
CTR first, then conversion rate and CAC, to see whether the ad is worth it.

**Step 4: How do we prove it?**  
Not covered in this one.

**Step 5: What do we decide?**  
Not covered in this one.

**Why we did it this way**
- We looked from the restaurant's side, not Zomato's.
- CTR alone is not enough, since clicks must turn into orders.
- CAC tells us if the ad is worth the money.

### 3. Restaurant Dashboard: Stale Order Count

**The question:** The "today's orders" count on the restaurant dashboard updates after several minutes.

**Step 1: What is happening?**  
A restaurant sees an old order count even though the app works fine.

**Step 2: Why is it happening?**  
The dashboard probably asks for updates every few minutes (polling). Owners use the count to staff the kitchen during a rush, so a stale number means they are understaffed.

**Step 3: What do we track?**  
Not covered in this one.

**Step 4: How do we prove it?**  
Not covered in this one.

**Step 5: What do we decide?**  
Push (a live connection) is instant but costs more and is more complex. Polling is simpler. It is a tradeoff between cost and freshness.

**Why we did it this way**
- We found why the delay matters before we found the cause.
- We learned polling against push.
- We saw that the best answer depends on cost.

---

## Travel and Mobility

### 1. Routematic: OTP Shown Where Arrival Time Should Be

**The question:** In the office cab app, the arrival-time slot sometimes shows the OTP.

**Step 1: What is happening?**  
The slot for "arriving in 6 minutes" sometimes shows the OTP digits.

**Step 2: Why is it happening?**  
A variable-binding bug: the arrival time changes every few seconds and the OTP never changes. The display sometimes gets fed the wrong field.

**Step 3: What do we track?**  
Not covered in this one.

**Step 4: How do we prove it?**  
Not covered in this one.

**Step 5: What do we decide?**  
Not covered. We noted the risk is a missed pickup, because you cannot tell how far the cab is, and users fall back on calling the driver.

**Why we did it this way**
- We kept the display bug separate from the data bug.
- We found the impact on a real person.
- A manual workaround tells us users do not trust the screen.

### 2. MakeMyTrip: Urgency Message at Payment

**The question:** "Only 2 seats left" appears just above the Pay Now button.

**Step 1: What is happening?**  
A scarcity message is shown on the payment page.

**Step 2: Why is it happening?**  
At payment, users compare prices on other apps. The message tries to stop that.

**Step 3: What do we track?**  
Checkout conversion rate.

**Step 4: How do we prove it?**  
A/B test: with the message against without it, comparing completion at checkout.

**Step 5: What do we decide?**  
Not covered in this one.

**Why we did it this way**
- We asked what the user does just before paying.
- A conversion rate can be at any step of the funnel.
- A/B test shows if the message causes more purchases.

### 3. Airbnb: Hosts Who Cancel

**The question:** Airbnb hides the listing of a host who cancels on a guest.

**Step 1: What is happening?**  
A cancelling host's listing is hidden, not just fined.

**Step 2: Why is it happening?**  
A cancellation hurts the guest's trust in the whole platform. A fine alone does not protect future guests.

**Step 3: What do we track?**  
Rebooking rate: guests who were cancelled against those who were not.

**Step 4: How do we prove it?**  
Observational study, because we cannot ethically force cancellations. Chi-square on rebooked yes or no, at 5%. If p is below 0.05 we reject the null.

**Step 5: What do we decide?**  
Not covered in this one.

**Why we did it this way**
- We could not run an experiment, so we studied what happened.
- Rebooked or not is yes or no, so chi-square.
- We went through null, alternative, significance level and p-value.

---

## Jobs and Edtech

### 1. Naukri: Update Your Resume Banner

**The question:** Naukri keeps asking you to update your resume.

**Step 1: What is happening?**  
A banner asks users to refresh their profile.

**Step 2: Why is it happening?**  
Recruiters search by keywords, and an old resume misses the new ones, so it never shows up. Updating improves search quality for recruiters, who are the paying side.

**Step 3: What do we track?**  
Shortlist or contact rate (the conversion from search appearance to a recruiter action).

**Step 4: How do we prove it?**  
Compare candidates who updated recently with those who did not.

**Step 5: What do we decide?**  
Not covered in this one.

**Why we did it this way**
- We looked at the paying customer, which is the recruiter.
- We measured outcomes, not just views.
- Conversion rate means the share who move to the next step.

### 2. Duolingo: Streaks

**The question:** Duolingo shows streak counters and sends streak reminders.

**Step 1: What is happening?**  
Streaks and reminders push users to come back daily.

**Step 2: Why is it happening?**  
Visible progress is motivating, and the fear of losing a streak gets people to show up even without strong motivation.

**Step 3: What do we track?**  
DAU/MAU (stickiness).

**Step 4: How do we prove it?**  
A/B test: streak on against streak off, so we can say the streak causes more use. DAU/MAU is a ratio over a whole group, so it does not fit a simple test like chi-square or t-test.

**Step 5: What do we decide?**  
Not covered in this one.

**Why we did it this way**
- We separated correlation from causation.
- Random groups give the cleanest answer about cause.
- Not every KPI fits the standard tests.

### 3. Learning App: Cancellations After the Second Payment

**The question:** Many users cancel the ₹499 subscription right after the second payment.

**Step 1: What is happening?**  
A large chunk cancels at the start of month 2.

**Step 2: Why is it happening?**  
Users are not getting enough value in the first 30 days, so a discount would only delay the cancel.

**Step 3: What do we track?**  
Churn rate, with minutes in the app as an early warning signal.

**Step 4: How do we prove it?**  
A/B test of an improved first 30 days against the current one. Cancelled or not is yes or no: chi-square. A p-value of 0.40 means we cannot claim a difference, so we need more people in the test.

**Step 5: What do we decide?**  
Fix the first 30 days first, and grow the test before deciding.

**Why we did it this way**
- A discount treats the symptom, not the cause.
- A result that is not significant is not proof of no effect, only not enough evidence.
- A bigger sample gives a clearer answer.

---

## Mistakes I Made and What I Learned

These are the mistakes I made while solving the questions and what I understood after working through them. Instead of listing every mistake separately, I have grouped them into the areas where my understanding needed improvement.

### 1. Conceptual Gaps

#### Statistical Reasoning and Hypothesis Testing

**What I misunderstood**

I mixed up when to reject or retain the null hypothesis, confused 0.05 with 50%, misunderstood z-scores, and flipped Type I and Type II errors. I also struggled to understand when a result was statistically significant and when the available evidence was not enough to claim a difference.

**What I learned**

- A p-value below the significance level means we reject the null hypothesis. A high p-value means we do not have enough evidence to claim a difference.
- 0.05 means 5%, not 50%.
- A z-score tells us how many standard deviations a value is away from the mean: (value minus mean) divided by standard deviation.
- Type I error is a false alarm, while Type II error is a missed signal.
- An average difference alone does not prove that the difference is real. We need the appropriate test.

#### Choosing the Right Analytical Method

**What I misunderstood**

I often chose a statistical method based on the question's wording rather than first understanding the type of data available. I mixed up chi-square, t-test, ANOVA, logistic regression and linear regression. I also confused an A/B test with an observational study.

**What I learned**

- First ask what one row of data represents.
- Yes/no or categorical outcomes are analysed as percentages; the questions we practised used chi-square for these comparisons.
- Numeric outcomes are analysed as averages; a t-test was used for two groups and ANOVA for three or more groups.
- A number predicting a yes/no outcome points to logistic regression.
- A number predicting another number points to linear regression.
- An A/B test means assigning people to groups by chance. An observational study looks at what has already happened.

#### Understanding Data and Calculations

**What I misunderstood**

I sometimes added percentages from groups of different sizes, mixed rates with averages, and made basic arithmetic mistakes while calculating. I also struggled to identify what the numbers actually represented before combining them.

**What I learned**

- Convert percentages into actual counts before combining groups, then calculate the overall rate.
- A combined rate should make sense in relation to the rates it comes from.
- Show calculations step by step instead of doing them mentally.
- Round where needed and check whether the final number makes sense.

#### Technical and System Understanding

**What I misunderstood**

I did not have prior foundational knowledge of APIs, system design and data engineering. In some cases, I did not even know that a particular concept existed. For example, I was unfamiliar with concepts such as idempotency keys, webhooks, replication lag and other system-level behaviours.

**What I learned**

I started asking Claude AI to briefly introduce the technical concept relevant to the upcoming case before presenting the question. This helped me understand the basic idea first and then identify where and how it could apply to the problem.

I was not trying to master system design, APIs or data engineering. The goal was to build basic working familiarity across these areas, understand how systems interact, and become more comfortable discussing technical considerations in product cases.

### 2. Problem-Solving and Application Gaps

#### Understanding Metrics and Their Purpose

**What I misunderstood**

I mixed up metric names and their meanings. For example, I confused retention with drop-off, used churn when referring to a different type of harm, mixed up CAC with cost to collect, and used accuracy when I meant precision.

**What I learned**

Before choosing a metric, I need to understand exactly what I want to measure and explain it in simple language. The name should follow the definition, not the other way around.

#### Thinking in Steps Instead of Jumping to Conclusions

**What I misunderstood**

I sometimes jumped from the problem statement directly to a possible cause or solution. I also tried to identify the statistical test without first understanding what one row of data represented.

**What I learned**

I need to follow the problem in order: understand what is happening, explore why, identify what to measure, understand the available data and then choose how to validate the assumption. This prevents me from guessing the answer too early.

#### Considering Risks and Trade-offs

**What I misunderstood**

I often suggested a solution without considering what could go wrong after implementing it. I focused on the benefit of my decision but did not always account for its risks or impact on other stakeholders.

**What I learned**

A good product decision should include the main risk and what we need to monitor. For example, reducing friction for genuine customers should not make fraud easier, and improving system speed should not compromise the accuracy of important information.

#### Reading the Problem and Executing Accurately

**What I misunderstood**

I sometimes misread important details in the question, including numbers, time periods and terms. I also occasionally called a gap real before validating it with the appropriate test.

**What I learned**

I need to read the problem carefully, verify the numbers and facts before using them, and avoid treating an observed difference as a proven result without testing it.

---

## What I Learned Overall

These 58 cases helped me understand that product thinking is not about jumping directly to a feature or solution. It starts with understanding what is happening, why it is happening, what needs to be measured, how the assumption can be validated, and what decision makes sense after considering the risks and trade-offs.

I also realised that knowing a concept and knowing when to apply it are two different skills. Learning about a statistical test, an API or a system concept is only the first step. The real learning happens when I can recognise the situation in which it is relevant and use it to solve a problem.

The biggest improvement for me was developing a more structured way of thinking. I became more comfortable breaking down unfamiliar problems, connecting product decisions with business outcomes, and considering both the customer experience and the systems behind it.


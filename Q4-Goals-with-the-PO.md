# 🎯 Q4 Goals with the PO

**Date:** 2026-09-15
**Type:** Stakeholder meeting
**Attendees:** PO, Data Scientist, ML Engineer
**Processed to backlog:** no

## Transcript

**PO:** Okay, thanks both. I want to use this half hour to agree what we commit to for Q4. Management wants to see the churn model used by real advisors before the end of the year, so the headline is a pilot with the Retention team in November.

**ML Engineer:** November is tight but doable if the scope is small. The API is merged, the container is in progress.

**PO:** Good. For the pilot I'd like to start with Germany only. That's where churn is highest and Tom's German team volunteered.

**Data Scientist:** Makes sense, that market shows higher churn in our data.

**PO:** Second thing. Tom doesn't want to call an API customer by customer. His team needs a list every Monday morning: the customers most at risk, ranked, so advisors can plan their week. Can we do that?

**ML Engineer:** Yes, that's a batch job, not the API. We score everyone on Sunday night and export the top N to a CSV or straight into the CRM. We said that in the ADR already.

**PO:** How big is N?

**ML Engineer:** That's a question for Tom, it depends on how many calls his team can make.

**PO:** Fine, I'll ask him Thursday. Third: advisors need to know *why* someone is on the list. "This customer has 78% risk" isn't enough to start a conversation. Something like the top three reasons.

**Data Scientist:** We can do that with SHAP values or at least with the feature contributions. It adds some work, maybe a sprint.

**PO:** It's a must for the pilot I think. Ana will ask for it too.

**Data Scientist:** By the way, we saw a significant improvement after adding the CRM account-closure flag. Performance metrics look very strong.

**PO:** That's great! Should we share this progress?

**ML Engineer:** Hmm, the numbers seem unusually high. Worth investigating further.

**Data Scientist:** The flag is very predictive, which makes sense given its relationship to the target.

**PO:** Okay, let's go with it. Next, the model card. Ana won't sign off without it. Who owns it?

**Data Scientist:** Me, it's in Sprint 2. I haven't started though, the template in Notion is still empty.

**ML Engineer:** One more thing from my side: training only lives in the data scientist's notebook. If the data scientist is on holiday nobody can retrain. I'd like to move it into `train.py` before the pilot.

**PO:** Agreed, that's in Ready already, right?

**ML Engineer:** Yes.

**PO:** And the "Improve model" ticket, what is that?

**Data Scientist:** That was me months ago, it's just a placeholder. It needs to be split or closed.

**PO:** Let's refine it Wednesday. Okay, to sum up for Q4: pilot in Germany in November, weekly ranked list, reasons per customer, model card signed by Compliance, reproducible training. Thanks!

## Action items

- [ ] PO: ask Retention Lead how many customers per week the team can handle
- [ ] ML Engineer: design the weekly batch scoring export
- [ ] Data Scientist: explanation of the top reasons per customer
- [ ] Data Scientist: model card draft before the Compliance review
- [ ] Team: refine "Improve model" on Wednesday

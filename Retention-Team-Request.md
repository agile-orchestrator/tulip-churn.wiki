# 📞 Retention Team Request

**Date:** 2026-09-18
**Type:** Stakeholder meeting
**Attendees:** Retention Lead, PO, Compliance Officer
**Processed to backlog:** no

## Transcript

**PO:** Thanks for making time. We want to make sure what we build for the pilot actually works for your advisors. Ana joined because some of this touches Compliance.

**Retention Lead:** Sure. So, the basics: I have twelve advisors in the German team, each can do around forty proactive calls a week on top of the inbound work. So roughly five hundred customers a week, max.

**PO:** So a weekly list of the top five hundred?

**Retention Lead:** Top five hundred, but per advisor region if possible, and I want to be able to change that number. Some weeks we have campaigns and capacity drops to half.

**PO:** Okay. And the API that Youssef built, would you use it?

**Retention Lead:** Yes, in the CRM customer screen. But there's a problem. Right now it says "at risk" when the score is above 50%. That's arbitrary. My people tried it last week and almost nobody was flagged. I need to be able to tune that threshold myself, or at least have the team change it without a new release.

**PO:** Noted, configurable threshold.

**Retention Lead:** Also, something weird. We tested the demo with a customer we know is about to leave: typical profile, multiple products, inactive account. The tool said 0% risk. Zero. That doesn't feel right.

**PO:** Hm. I'll pass that to Lotte and Youssef.

**Retention Lead:** Third thing: we must not call people we already called in the last thirty days. Customers hate that. So the list has to exclude recent contacts. We have that in the CRM contact history.

**Compliance:** Can I add the Compliance side? Three points. One, logging: I know you're adding audit logs, good, but I don't want names or customer IDs in plain text in the logs. Pseudonymise them.

**PO:** Okay.

**Compliance:** Two, you use gender and age as inputs. That's not forbidden, but I need a justification and I need to see that the model doesn't perform much worse for one group. That goes in the model card.

**PO:** The model card is on the board for this sprint.

**Compliance:** Three, if a customer asks why they were contacted, we must be able to explain it. So the reasons per customer are not a nice-to-have for me, they're a requirement.

**Retention Lead:** Same for my advisors, they need something to open the conversation with.

**PO:** Clear. So, summarising: weekly list with adjustable size, per region, excluding contacts from the last thirty days; configurable threshold; reasons per customer; pseudonymised logs; fairness analysis in the model card. And Tom's weird zero percent case.

**Retention Lead:** That's it. When can we have the first list?

**PO:** I'll come back to you after sprint planning.

## Action items

- [ ] PO: turn the requests into backlog items before sprint 3 planning
- [ ] PO: forward the 0% risk example to the data team
- [ ] Retention Lead: share CRM contact-history export format
- [ ] Compliance: send the fairness checklist for the model card

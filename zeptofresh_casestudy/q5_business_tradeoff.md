# Q5 - Business Trade-off: Precision vs Recall

**kavya's statement:**
> "If a customer receives delivery in 30+ minutes, churn risk increases significantly. But if we aggressively flag too many orders as late risk, operational costs increase due to unnecessary rider reallocations."

---

**my answer: prioritize Recall, but not blindly**

let me think through what each metric actually means in this context before jumping to an answer.

**what a false negative means here**

a false negative = we predicted the order will be on time, but it was actually late. the consequence is the customer waited 30+ mins, got frustrated, and probably churned. that customer's lifetime value is gone. this is a high cost that keeps repeating.

**what a false positive means here**

a false positive = we predicted late risk but the order was actually fine. the consequence is we reallocated a rider unnecessarily. this costs money operationally but it is a one-time cost per order, not a permanent loss.

**so which is worse**

losing a customer permanently is worse than one unnecessary rider reallocation. this is why recall should be the priority - we want to catch as many genuinely late orders as possible even if it means some false alarms.

but kavya is also right that we cant just flag everything as late risk. if precision is too low the operations team starts ignoring the alerts because they are mostly false alarms, which defeats the whole purpose.

**my recommendation**

target a recall of around 0.80-0.85. this means we catch 80-85% of orders that will actually be late. the false positive rate at this threshold will be manageable.

we should also track the cost per false positive (rider reallocation cost) vs the cost per false negative (estimated customer lifetime value lost) and use that to pick the exact threshold. if customer LTV is Rs. 5000 and a rider reallocation costs Rs. 50, then even a precision of 0.50 might be acceptable from a pure business math perspective.

in short: **recall first, but tune the threshold using business cost estimates**.

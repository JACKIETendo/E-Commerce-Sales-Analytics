#  E-Commerce Sales Analytics Dashboard
### Excel · Pivot Tables · Data Storytelling

<img width="1363" height="767" alt="dashboard no filters" src="https://github.com/user-attachments/assets/a33f555c-b63d-423d-b713-c8b0eaffbfb5" />
<img width="1362" height="767" alt="e-commerce dashboard" src="https://github.com/user-attachments/assets/de1b42ab-171a-49ca-b08f-712e3b76f472" />


---

## Why I Built This

I wanted to go beyond just learning Excel formulas. I wanted to sit with a real dataset, ask real business questions, and see if I could tell a story that would actually mean something to a decision-maker.

So I took 300 e-commerce orders from 2024, rolled up my sleeves, and worked through the entire process cleaning, analysing, visualising, and writing up what I found. The dataset covers $80,524 in revenue across multiple product categories, sales channels, regions, and customer types.

Along the way, I used **Claude AI** as a sounding board in a few specific places, to pressure-test my thinking when I was unsure about a direction.

---

## The Questions I Wanted to Answer

Before I opened a single pivot table, I wrote down six questions I actually cared about. I think this is the most important step most beginners skip and it is the one that made this project feel like analysis rather than just Excel practice.

| # | My Question | What I Found |
|---|---|---|
| 1 | Which months are actually busy and which ones are not? | April ($9,254) and November ($9,123) peaked. June was dead at $197. |
| 2 | Where is the money really coming from which categories? | Electronics. $41,680. More than half of all revenue. |
| 3 | Is there one product carrying the whole thing? | Yes. Mechanical Keyboard alone: $17,849. That is 22% of everything. |
| 4 | Does giving discounts actually lead to bigger purchases? | No, and this surprised me. More on this below. |
| 5 | Are new customers or returning customers more valuable? | Returning customers drove 59.6% of total revenue. |
| 6 | Which sales channel should the business bet on? | Mobile App, $24,543, nearly 30% of the year. |

---

## Dataset

| Property | Detail |
|---|---|
| **Total Orders** | 300 (291 with complete revenue) |
| **Total Revenue** | $80,524.49 |
| **Average Order Value** | $276.72 |
| **Period** | January – December 2024 |

**Columns:** `Order ID` · `Order Date` · `Month` · `Year` · `Product Name` · `Category` · `Unit Price` · `Quantity` · `Discount (%)` · `Discount Amount` · `Revenue` · `Region` · `Sales Channel` · `Payment Method` · `Customer Type` · `Quarter`

---

## Step 1 — Cleaning the Data

Nothing dramatic here, but the cleaning step mattered. Nine rows had blank Quantity fields, which left their Revenue cells empty too. I found them by filtering the Revenue column for blanks and excluded them from my calculations rather than guessing what the values should have been.

I also noticed the unit prices had floating point issues (e.g. `74.989999...` instead of `74.99`) I formatted those for display without touching the underlying values so the formulas stayed accurate.

**Where Claude helped:** I was unsure whether to delete the 9 incomplete rows or keep them with a zero value. I described the situation to Claude and it helped me think through the tradeoff deleting them removes orders from my count, but keeping them with a zero would skew my average order value downward. I decided to exclude them from revenue analysis but keep them in the order count, so both numbers are honest.

---

## Step 2 — Analysis (5 Pivot Tables)

### Revenue by Month
I expected a smooth curve. What I got was two clear spikes, April and November, with a surprisingly weak June sitting between them. That June gap feels like an untapped opportunity for a mid-year promotion.

### Revenue and Quantity by Category
Electronics is the clear winner on revenue. But when I looked at quantity sold, Accessories actually moved more units. That means Electronics wins on value per item, not on volume, which changes how you would think about inventory and marketing for each category.

### Revenue by Sales Channel
Mobile App came out on top and it was not close. $24,543 versus $20,273 for Marketplace in second place. If I were advising this business, the app experience would be the first thing I would audit.

### Revenue by Customer Type
Returning customers: 60% of revenue. New customers: 40%. I had assumed it would be closer to 50/50. The gap tells me this business has strong retention and that acquisition campaigns might be less of a priority than loyalty programmes.

### Discount Impact on Average Order Value
This is the finding I am most proud of because I almost missed it.

I noticed the averages looked odd and spent time digging into them. Here is what I found:

| Discount Level | Average Order Value |
|---|---|
| 0% | $338.20 |
| 5% | $231.05 |
| 10% | $266.57 |
| 15% | $199.73 |
| 20% | $241.37 |

Higher discounts are not generating higher order values they are reducing them. A customer buying with no discount spends 41% more on average than a customer buying with a 15% discount.

**Where Claude helped:** After I found these numbers I was not fully confident in my interpretation. I asked Claude whether there could be a confounding variable I was missing for example, maybe customers using big discounts were just buying cheaper products. Claude confirmed that was a valid concern and suggested I cross-check by looking at average quantity per discount tier too. I did that check, and the pattern held: it was not just cheaper products being discounted, average quantities were similar across tiers. That gave me confidence to stand behind the finding.

---

## Step 3 Dashboard

The Dashboard sheet pulls everything together into one view with:

- KPI cards, Total Revenue, Total Orders, Average Order Value
- Revenue by Category (bar chart)
- Monthly trend (line chart showing the April and November peaks)
- Customer type split (returning vs new)
- Channel performance comparison
- Discount impact chart (the finding I described above)

---

## The 5 Things I Would Tell This Business

After all the analysis, here is what I would actually say to someone running this store:

**1. You are one product away from a crisis.**
Mechanical Keyboard is 22% of your revenue. That is a risk. What happens when a competitor prices it lower, or it goes out of stock? You need to grow your second and third best products intentionally.

**2. Your returning customers are your real business.**
60% of your revenue comes from people who already trust you. That means a loyalty programme, personalised re-engagement emails, or even just a thank-you note would probably return more than another paid acquisition campaign.

**3. Kill the heavy discounts.**
I know discounts feel like a growth lever. The data says they are not at least not here. The customers buying without a discount are your highest-value customers. Protect them from discount culture.

**4. Mobile App is your best store. Treat it that way.**
If the Mobile App experience is not getting regular investment UX improvements, exclusive offers, performance optimisation that is the first thing to change.

**5. Build a Q4 plan in July, not October.**
31.7% of your annual revenue lands in Q4. That is not an accident, but it can easily become one if you are not stocked, staffed, and marketed ahead of time.

---

## Tools Used

| Tool | Purpose |
|---|---|
| Microsoft Excel | Cleaning, Pivot Tables, Dashboard |
| Claude AI |  analytical decisions |

---

## Repository Structure

```
ecommerce-sales-analytics/
│
├── Ecommerce_Sales_Analytics.xlsx    ← Dataset, pivot tables, dashboard
├── dashboard_preview.png             ← Dashboard screenshot
└── README.md                         ← This file
```

---

## How to Use It

1. Download `Ecommerce_Sales_Analytics.xlsx`
2. Open in Excel 2016 or later
3. The three sheets are: **Raw Data** (source), **analysis** (pivot tables), **Dashboard** (visuals)
4. All pivot tables are live filter and explore as you like

---

## About Me

I am a data analytics student building a portfolio that shows how I think, not just what I can do technically. I care about the question behind the chart who is it for, what decision does it inform, and what would you actually do differently because of it?

- **LinkedIn:** www.linkedin.com/in/nakanjako-tendo-jackline-3979452b0
- **Email:** ntendo4343@gmail.com

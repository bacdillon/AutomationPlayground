# COE Co-Pilot

Should you renew your COE, or sell the car and replace it?

| Item | Where |
| --- | --- |
| Web app | [index.html](index.html) |
| Video, 3:11 | Hosted on Vimeo (link on the portfolio card) |
| Requirements and tests | [2-requirements](../2-requirements) and [3-testing](../3-testing) |

**To run it:** open `index.html` in a browser and choose **Real COE rules**. Nothing needs installing. When it is opened as a file, use **Copy quote text**. **Download quote** appears only when the page runs inside Claude.

The sections below follow the video in the same order, with the same figures.

## 1. Introduction

*Video: 0:00*

COE Co-Pilot is a web app that helps car owners in Singapore answer one question: should you renew your COE, or sell the car and replace it? It is a capstone project on the COE renewal journey.

## 2. The problem

*Video: 0:15*

- A COE (Certificate of Entitlement) lasts ten years. After that, you either renew it or give up the car.
- Renewing means paying the PQP (Prevailing Quota Premium), the average COE price over the last three months.
- The loan, interest, insurance, running costs and trade-in value come on top, so the full cost is hard to see.

## 3. The two owners

*Video: 0:37*

| Owner | Type | What matters most |
| --- | --- | --- |
| Wei Jie | Budget-conscious commuter | His monthly payment |
| Serene | Treats her car as an asset | Checking every number herself |

## 4. The app

*Video: 0:50*

Enter the car details on the left, and every figure updates as you move.

The video uses **Real COE rules**, with January 2027 prices. A five-year renewal costs half the PQP. The other setting, **Demo numbers**, reproduces the first demo video.

## 5. Wei Jie's decision

*Video: 1:07*

Click **Wei Jie**, then follow along:

1. He has nine months of COE left. A five-year renewal costs him **$64,575**.
2. Over five years, renewing comes to **$91,637**. Selling and replacing comes to **$104,650**.
3. A warning appears: the Advantage package needs 20% cash, and he is a little short.
4. Raise his downpayment to **$13,000**. The warning clears.
5. He pays **$992 a month**, and renewing saves him **$13,167**.
6. With the Advantage loan and Value insurance, he pays **$1,055 a month** in total.

## 6. Serene's decision

*Video: 2:00*

Click **Serene**, then follow along:

1. She renews for ten years, which costs **$129,150**.
2. She pays **$55,000** in cash, takes a three-year loan, and chooses Premium, the lowest rate.
3. Her total interest is **$5,517**, and renewing saves her **$55,203** over ten years.
4. With Prestige insurance, she pays **$2,291 a month** while the loan runs. Then she can take the quote to her bank.

## 7. How it works

*Video: 2:37*

```text
Cost of renewing = PQP + loan interest + running costs - residual value
Cost of selling  = replacement instalments + running costs - trade-in value
```

Serene's renewal: $129,150 + $5,517 + $42,000 - $4,070 = **$172,597**

| Real | Sample |
| --- | --- |
| January 2027 PQP | Loan rates |
| Half price for a 5-year renewal | Insurance prices and running costs |

This is a prototype, not financial advice.

## 8. Conclusion

*Video: 2:57*

Two owners, two different reasons, and one tool that shows the full cost in one place. The target is a 50% rise in completed COE transactions.

## Video transcript

These words are spoken by the presenter and shown on screen as captions.

**Introduction**

- `0:00` Hello, and welcome to COE Co-Pilot, a capstone project on the COE renewal journey.
- `0:07` It helps car owners in Singapore answer one question: should you renew your COE, or sell the car and replace it?

**The problem**

- `0:16` A COE lasts ten years. After that, you either renew it or give up the car.
- `0:22` Renewing means paying the PQP, which is the average COE price over the last three months.
- `0:29` On top of that come the loan, interest, insurance, running costs and trade-in value. It is hard to see the full cost.

**The two owners**

- `0:37` We designed for two owners. Wei Jie is a budget-conscious commuter, so his monthly payment matters most.
- `0:45` Serene treats her car as an asset, and she wants to check every number herself.

**The app**

- `0:51` This is the app. You enter your car details on the left, and every figure updates as you move.
- `0:57` We are using Real COE rules, with January 2027 prices. A five-year renewal costs half the PQP.

**Wei Jie's decision**

- `1:07` Let's load Wei Jie. He has nine months of COE left, and a five-year renewal costs him $64,575.
- `1:18` Over five years, renewing comes to $91,637. Selling and replacing comes to $104,650.
- `1:30` But there is a warning. The Advantage package needs 20% cash, and he is a little short.
- `1:37` He raises his downpayment to $13,000, and the warning clears.
- `1:42` Now he pays $992 a month, and renewing saves him $13,167.
- `1:51` He keeps the Advantage loan and picks Value insurance. Together, that is $1,055 a month.

**Serene's decision**

- `2:00` Now Serene. She renews for ten years, which costs $129,150.
- `2:08` She pays $55,000 in cash, takes a three-year loan, and chooses Premium, the lowest rate.
- `2:16` Her total interest is $5,517, and renewing saves her $55,203 over ten years.
- `2:27` With Prestige insurance, she pays $2,291 a month while the loan runs. Then she can take the quote to her bank.

**How it works**

- `2:37` The calculation is simple. Add the PQP, the loan interest and the running costs, then subtract the car's residual value.
- `2:47` The PQP prices are real. The loan rates and insurance prices are samples, so this is a prototype, not financial advice.

**Conclusion**

- `2:57` Two owners, two different reasons, and one tool that shows the full cost in one place.
- `3:03` The target is a 50% rise in completed COE transactions. Thank you for watching.

## Sources

- [LTA OneMotoring: COE renewal](https://onemotoring.lta.gov.sg/content/onemotoring/home/owning/coe-renewal.html)
- [LTA OneMotoring: Certificate of Entitlement](https://onemotoring.lta.gov.sg/content/onemotoring/home/buying/upfront-vehicle-costs/certificate-of-entitlement--coe-.html)
- [Motorist: COE results, January 2027 PQP](https://www.motorist.sg/coe-results)

## Change from the capstone version

Saved inputs are now restored after a reload. Before this fix, the page saved the starting values over the saved ones (DEF-01 in the test pack). The only change is one line before the first draw.

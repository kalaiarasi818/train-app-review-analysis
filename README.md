# Train booking app reviews: IRCTC vs ixigo vs ConfirmTkt

An analysis of 2,956 Google Play reviews (Nov 15 to 20, 2026) showing what users of IRCTC, ixigo and ConfirmTkt complain about, with the AI's labels checked against 100 reviews labelled by hand.

![Dashboard](images/dashboard.png)

## Question and short answer

IRCTC's reviews are about four times as negative as ixigo's, and its users complain about getting into the app, while the private apps' users complain about money. In the week of Nov 15 to 20, 2026, 46.7% of IRCTC's reviews were negative, against 17.4% for ConfirmTkt and 10.8% for ixigo.

The project asks what users of three train-booking apps complain about, and whether the official app (IRCTC) responds to them differently from the private ones (ixigo and ConfirmTkt). AI labelled every review, and the AI was then checked against 100 reviews labelled by hand.

## Data

The analysis covers 2,956 public Google Play reviews from India, posted Nov 15 to 20, 2026: IRCTC 1,368, ConfirmTkt 1,070 and ixigo 518. They were collected on Nov 22, 2026 with the google-play-scraper library, as the newest 2,000 reviews for each app.

The three apps cover different spans (IRCTC's 2,000 reviews cover 7 days, ixigo's cover 24), so only the six full days that all three share were kept. This makes the comparison fair, but it also makes the data a one-week snapshot.

Cleaning:

- Reviewer names and photo links were removed, and names inside developer replies were masked.
- 51 replies were dated before their review, probably because users edited old reviews. They were flagged and left out of the reply-speed figures.
- No review appeared twice. Very short and repeated reviews (such as "good") were flagged, not deleted.

## Method

Every review got a sentiment label from a multilingual AI model (XLM-RoBERTa, trained to read Hindi and English), and a theme label from keyword rules. VADER, a simpler English-only tool, served as the baseline.

- **Sentiment:** positive, neutral or negative. A review that reports a problem counts as negative, even in plain words like "not working".
- **Themes:** one main theme per review: app not opening, slow or high load, login or OTP, payment or refund, availability or booking, customer support, price or ads, praise, or other.
- **Why rules for themes:** a zero-shot AI model was tried first. It was right on about half of a 10-review test and too slow on free hardware, so keyword rules replaced it. The Prompt\_log sheet records each step.
- **Tools:** Python in Google Colab for collecting and labelling; Excel for pivot tables, COUNTIFS formulas, the dashboard and the audit sheet.

## Audit: checking the AI by hand

The AI's sentiment labels matched my own labels on 93.9% of 98 reviews, against 83.7% for VADER. I labelled 100 random reviews (34 IRCTC, 33 ConfirmTkt, 33 ixigo) without seeing the AI's answers. One review was unclear and one was left blank, so 98 count.

| Measure | VADER | AI model |
| --- | --- | --- |
| Sentiment accuracy (98 reviews) | 83.7% | 93.9% |
| Real complaints found (30 negative reviews) | 63.3% (19 of 30) | 90.0% (27 of 30) |

Two more results:

- **Baseline:** labelling everything "positive" would score 66.3%, because 65 of the 98 reviews were positive.
- **Themes:** the keyword rules matched my labels on 77.8% of 99 reviews, but only 61.8% on the 34 complaint reviews. The overall figure is flattered by the many praise reviews.

The AI made 6 mistakes. Three were misspellings ("very bed", "supar", "nise aap"). Its accuracy was 87% when its own confidence was below 0.5 and 98% when it was above 0.7. With only 98 reviews, each percentage could be about 5 points off. Neutral (3 reviews) and Hinglish (6 reviews) are too few to judge.

## Findings

IRCTC's complaints are about access and speed, the private apps' complaints are about money, and IRCTC answers far fewer of its users.

| Measure | IRCTC | ConfirmTkt | ixigo |
| --- | --- | --- | --- |
| Reviews analysed | 1,368 | 1,070 | 518 |
| Negative reviews | 46.7% (639) | 17.4% (186) | 10.8% (56) |
| Negative reviews about the app not opening or being slow | 39% | 12% | 0% |
| Negative reviews about payment or refund | 14% | 36% | 39% (22 reviews) |
| Reviews the developer replied to | 15.6% | 98.3% | 99.0% |
| Negative reviews the developer replied to | 23.2% | 98.9% | 98.2% |
| Average time to reply | 7.2 hours | 9 minutes | 6 minutes |

Three further points:

- **The pattern holds on a single day.** On Nov 17 alone, IRCTC was 45.2% negative, against 46.7% for the whole week.
- **Star ratings hide complaints.** The AI tagged 85 five-star reviews as negative. Of 10 I read by hand, 4 were clear complaints, such as "app not open... only white screen is showing".
- **About 27% of IRCTC's negative reviews name no clear theme**, such as "worst app", so the themes explain about three quarters of its complaints.

## Recommendations

Five actions follow from the findings; each is a suggestion to test, not a proven fix.

1. **Track the share of negative reviews each week** (46.7% for IRCTC now) as a headline satisfaction measure, with a target to bring it down.
2. **Put capacity and stability first at peak booking times such as Tatkal**, and show users a clear waiting message instead of a blank screen or "high load".
3. **For the private apps, make refund and protection terms clearer at the moment of payment**, and speed up refunds. Payment or refund is 36% of ConfirmTkt's negative reviews.
4. **Reply to IRCTC's negative reviews with specific help**, and flag urgent complaints (such as "money deducted") for the support team. IRCTC now replies to 23.2% of them.
5. **Watch review text next to star ratings**, and flag negative text whatever the stars say.

## Limits and files

These results describe one week of Google Play reviews and should be read as indicative.

- The data is a snapshot of Nov 15 to 20, 2026, from Google Play only.
- The AI's sentiment was 93.9% accurate on 98 hand-checked reviews, so allow about 5 points either way.
- The keyword themes were only 61.8% accurate on complaint reviews.
- ixigo has just 56 negative reviews, so its theme shares are hints.
- Private apps' replies look automated, and a reply does not prove the problem was solved.

Project files: an Excel workbook (dashboard, recommendations, prompt log, pivot tables and the audit sheet) and the Google Colab notebook for collecting and labelling. The raw review text is not published. Code and explanations were written with help from an AI assistant; every audit label was assigned by hand.


## Files in this repository

- `irctc_dashboard_public.xlsx`: the Excel workbook with the dashboard, recommendations, prompt log, pivot tables, formulas and the audit sheet. It contains no review text and no reviewer names.
- `irctc_review_project.ipynb`: the Google Colab notebook used to collect and label the reviews.
- `images/dashboard.png`: a screenshot of the dashboard.

The reviews were collected from Google Play on Nov 22, 2026, for analysis only. The raw review text is not included.

# Tweeting Tesla: Best Friends or Worst Enemies?  
*By: Anish Prakash, Anidya Singh Bhandari, Tejdeep Iddum, Ajay Raigaga*  
*May 2025*

## The Loudest Brand Voice in Business

Tesla is one of the world’s most recognizable brands—and yet, it operates without a traditional marketing department. Instead, it relies on the voice of one man: Elon Musk.

With over 150 million followers and no filter, Musk’s Twitter feed is often louder than Tesla’s earnings reports. That raised a fundamental question for us:  
**Does Elon Musk’s tweeting behavior measurably influence Tesla’s stock price?**

To find out, we combined financial time series analysis with natural language processing (NLP) to study how often he tweets, what he tweets, and how the market reacts.

We assembled more than 5,900 of Musk’s tweets alongside a year of Tesla’s daily closing prices (July 2022–June 2023).

---

## Tweetstorms and Dips: Our First Signal

![Tweet volume vs. Tesla stock](images/vis1.png)

We began with a simple overlay of tweet frequency (red dashed line) and Tesla’s closing stock price (blue line).  
A visual pattern emerged: **tweet spikes often precede short-term price drops**.

This wasn’t definitive—but it was compelling enough to investigate with data.

---

## Testing the Impact: Can We Reject the Null?

To structure our analysis, we defined:

- **H₀:** Tweet volume has no relationship with Tesla’s stock movement  
- **H₁:** Tweet volume is related to Tesla’s stock movement

We paired Musk’s daily tweet count with Tesla’s closing price and its same-day percentage change.

---

## A Mixed First Result

![Correlation matrix](images/vis2.png)

Tweet volume was moderately negatively correlated with Tesla’s same-day closing price (r = −0.41, p < 0.001). But it had **no significant relationship with same-day percentage changes**: whatever link exists, it doesn’t show up as an immediate daily move. That pushed us to look at longer windows.

---

## Looking Deeper: Lagged Fluctuation

![Lagged fluctuation table](images/vis3.png)

Next, we looked beyond a single day and calculated **lagged fluctuation**: the percentage price change over 1- to 5-trading-day windows.

The 5-day window showed the strongest correlation with tweet volume, so we carried it into a **categorical analysis using tweet bins**.

---

## Binning the Noise

![Tweet bin distribution](images/vis4.png)

To reduce noise and improve interpretability, we grouped tweet volumes into 6 bins (0–10, 11–20 … up to 51–60 tweets/day).  
This gave us cleaner comparisons for later stages—especially content and tone analysis.

---

## Heavy Tweeting, Heavy Drops

![5-day fluctuation bar chart](images/vis5.png)

This chart shows the **average 5-day lagged price fluctuation for each tweet bin**.  
The message is clear:  
- Days with low tweet volume saw **slight gains**  
- Days with 51–60 tweets averaged a **–5.39%** change over the 5-day window

This shift from positive to negative sets the stage for the deeper question:  
**Is it just the volume—or what he says that matters?**

---

## What Is He Saying? Let the Topics Speak

![LDA topic model](images/vis6.png)

We used **Latent Dirichlet Allocation (LDA)** to uncover themes from low- and high-tweet bins.

- **Low-volume days (0–10)** featured technical updates and product chatter (e.g., *Tesla*, *Falcon*, *Starship*)
- **High-volume days (51–60)** turned ideological—mentioning *truth*, *accounts*, and *SBF* (Sam Bankman-Fried)

This dramatic shift in **topic** and **tone** hints at why the market responds so sharply.

---

## From Updates to Outrage

![Tone comparison table](images/vis7.png)

We pulled sample tweets from both ends of the spectrum:

- Low-volume days included SpaceX updates and customer service wins
- High-volume days were filled with polarizing debates, distrust, and crypto controversies

**It’s not just quantity—it’s provocation.**

---

## Politics in the Mix

![Political tweet share](images/vis8.png)

Finally, we measured **political content** using keyword tagging.  
- On low-tweet days, 1.6% of tweets were political  
- On high-tweet days, that rose to 3.0%

A two-proportion z-test found this difference was not statistically significant (p = 0.16), so we treat it as a suggestive pattern rather than a firm result.

---

## Wrapping It Up: This Is Signal, Not Noise

Our findings offer a compelling narrative:

- **Tweet volume tracks lower prices, but not same-day moves**
- **Heavy-tweeting days → larger drops over the 5-day window**
- **High-volume days → a shift toward controversy and platform-governance topics**

We don’t claim causality—but we do find consistent, meaningful relationships between Musk’s tweet behavior and market response.

---

## Our Advice? Better Beats Louder

Musk is Tesla’s most powerful communicator—but our analysis suggests that volume can become a liability.

If Tesla wants to inspire investor confidence, **fewer, sharper, and less polarizing tweets may be the smarter strategy**.

In short:  
**More isn’t better. Better is better.**

---

*See the full code and data on our GitHub repo: [anidya26/TeslaVsTwitter](https://github.com/anidya26/TeslaVsTwitter)*

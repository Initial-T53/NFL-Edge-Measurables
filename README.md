# NFL Edge Measurables

The NFL spends millions of dollars every year measuring prospects down to the eight of an inch, yet the "Bust Rate" for Edge degenders remains high.
This project moves beyond the "eye test" to determine which physical traits, if any, are consistent predictors of elite NFL success.

The goal is to determine if "Prototypical" traits (like 34-inch arm length or 6'5' frame) are truly the highest indicators of success, or if "explosive" traits (like the 10-yard split and 3-cone) carry more weight in the modern, high-speed NFL.

In the modern NFL, a quality edge rusher on a rookie contract is one of the single greatest financial advantage a front office can have.
The top 5 edge payers are being paid on average 40 million. While an edge picked 1st in the draft would earn roughly 10 million a year. (This would increase as years go on but the value is still significantly lower than paying a veteran).
Finding a star outside of the top 5 picks like Maxx Crosby or Danielle Hunter creates a massive surplus value that allows team to build "Super Teams" around their quarterback and extend their Superbowl window.


Pipeline:
1: Exploratory Data Analysis: Look physical trait distributions for the players.
2: Feature Engineer Physical Profile: 
* Stature: Height, Weight, Arm Length, Hand Size
* Explosion: Vertical Jump, and Broad Jump
* Speed/Burst: 40 Yard dash and the 10-Yard split
* Agility: 3-cone and 20-yard shuttle

3: Training: The 2022-2024 NFL Edge Combine
The model is trained on edge players from the 2022-2024 draft classes to identify the common physical denominators of "Studs".

4:  Bust Stress test (Validation):
To ensure the model isn't just falling for "RAS Demons," I test its accuracy against a curated dataset of 10 stars and 10 busts.
* The busts in the lists are specifically chosen because they had elite physical traits but failed to produce.
* If the model can correctly identify these as "Busts" despite their high athleticism, it provides the model is finding the right indicators, not just the fastest players.

5: Predictive Analyst
The final output is a predictive ranking of the 2026 Edge Class, Classifying prospects into:
* High-probability stars: Players whose physical profile matches elite production patterns.
* Athletic Bust Risks: High-Testing players who lack the specific-trait mix associated with NFL success.

Key Objectives:
1: Identify the "Anchor" trait: Does one specific metric (10-yard split) consistently appear in all Elite Profiles?
2: Challenge the status quo: Evaluate if current draft darling like Rueben Bain Jr or Cashius Howell are being unfairly penalized for "sub-par" length when their other explosive traits suggest elite potential?


About the author
As a former defensive lineman and current Master of Data Science, I am bridge-building between "Tape Study" and "Data Study". My background allows me to understand the mechanical necessity of a 3-cone drill while my technical stack allows me to quantify it.

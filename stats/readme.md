Nov 30th, 2026

# Our analogue, statistical, future

This text proposes to solve 2 things that appear unrelated on the surface:
1. write a new thesis for investment;
2. answer if we are destined to ear Rolling Stones covers on restaurants.

## The thesis - software is becoming statistical

I expect familiar features to be replaced by versions that use increasingly advanced statistical models. These will execute operations that can decide better between more choices, using more training. It will cover everything, from the search box to the plus sign in Excel. I call this the statistification of software.

#### Classifying features allong the _Axis of Increasing Statistification_

If software is becoming more statistical, than it means that there are more or less statistical features. Here is a super simple classification in three buckets. The first one uses no statistics at all, just basic algebra. The second bucket is made of classic and modern statistics, that make sense of increasingly large sets of data; Here, stats explain data and highlight patterns that are useful for software: clustered lookalikes can power recommendations, similarity vectors of words can power search ranking, etc. The last bucket is high-order statistical modelling, using LLMs and other advanced AI.

| Low | Medium | High |
| --- | ------ | ---- |
| **Execute task**.                     | **Estimate the best choice**.                                          | **Generate what I need from the relevant parts**. |
| Compile code, Run program, Open file. | Search index, Rank list, Match strings, Cluster data, Forecast values. |  Write essay, draw image, code application.       |

#### Evidence of feature hill climbing

There are lots of examples of features becoming smarter, which means using more advanced methods of stats that crunch more data.

| Example | v1 (Low) | v2 (Medium) | v3 (High) |
| ------- | -------- | ----------- | --------- |
| **Gmail: Reply to an email** | Type a manual reply. | The original Smart Reply picked likely replies from a set prepared in advance. | Contextual Smart Replies drafts a detailed response using the whole thread. |
| **Visual Studio: Code completion** | List the methods valid for this object’s type. | IntelliCode moves the most likely methods to the top using the surrounding code. | GitHub Copilot proposes whole lines or a multiline implementation. |
| **Google Pixel: Get the group photo** | Open the frame I picked. | Top Shot recommends a frame from the sequence. | Best Take combines expressions from different frames into one photo, even when someone blinked in every original. |
| **Search industry** | Original Yahoo Directory by category. Editors chose the links and categories in advance. | Google Search ranks pages using signals including links.| Google Search’s AI Mode combines findings across searches. |

#### Feature Heatmap  

We can also determine how evolved an application is by how much of it is already Generative, ie, of high-order statistics. On the following table, 🟩 represents low stats features, 🟧 mid, and 🟥 means high-stats (Generative) features. 

| Low  | Medium  | High  | 
| --- | ------ | ---- |
| ![UI-low.jpeg](UI-low.jpeg) | ![UI-mid.jpeg](UI-mid.jpeg) | ![UI-high.jpeg](UI-high.jpeg) |
| Apple Numbers has mostly Execution-based features, with new Generative features hidden behind small buttons on the interface. | Google is the ultimate statistical company, and it doesn't disappoint. Most of the interface is dedicated to search and ads, all powered by medium-order stats. | ChatGPT's main section of the interface is dedicated to Generative AI, including (i think) the 3 suggestions on the main panel. However, it still has some more mechanical features like the list of threads sorted by date on the left side, and others that are powered by search or recommendations. |

#### Features that should evolve

| Example | v1 (Low) | v2 (Medium) | v3 (High) |
| --- | --- | --- | --- |
| **Excel — ADD()** | Add the numeric values in two currency-formatted cells. `20 + 20 = 40` is correct, but `$20 + €20 = $40` is not. | Recognize USD and EUR, then select the exchange rate that applies on the report date. | For `$20 + €20` in a USD report, show `$41.83` at an illustrative rate of 1.0915 USD per EUR. Show the calculation and the rate date as inferred by the column or best guess as today. |
| **Meeting minutes · compare drafts** | Highlight the words that changed. | Bring edits that affect a board decision to the top. | Explain that changing “any two directors” to “any director” would allow one director to sign alone under the proposed wording. Show both passages. |
| **Chat history · recover a decision** | Open the conversation I name. | Find the messages about the migration deadline. | Tell me which deadline we agreed, who accepted it, and which earlier date it superseded. Link each part to the message that establishes it. |

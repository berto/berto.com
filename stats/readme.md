Nov 30th, 2026

# Our analog, statistical, future

This text proposes to solve 2 things that appear unrelated on the surface:
1. write a new thesis for investment;
2. answer if we are destined to ear Rolling Stones covers on restaurants.

# Software is becoming statistical (bet on it!)

I expect familiar features to be replaced by versions that use increasingly advanced statistical models. These will execute operations that can decide better between more choices, using more training. It will cover everything, from the search box to the plus sign in Excel. I call this the statistification of software.

### Classifying features allong the _Axis of Increasing Statistification_

If software is becoming more statistical, than it means that there are more or less statistical features. Here is a super simple classification in three buckets. The first one uses no statistics at all, just basic algebra. The second bucket is made of classic and modern statistics, that make sense of increasingly large sets of data; Here, stats explain data and highlight patterns that are useful for software: clustered lookalikes can power recommendations, similarity vectors of words can power search ranking, etc. The last bucket is high-order statistical modelling, using LLMs and other advanced AI.

| Low | Medium | High |
| :-- | :----- | :--- |
| **Execute task**.                     | **Estimate the best choice**.                                          | **Generate what I need from the relevant parts**. |
| Compile code, Run program, Open file. | Search an index of webpages or files, Rank list, Match strings, Cluster data, Forecast values. |  Write essay, draw image, code application.       |

### Evidence of feature hill climbing

There are lots of examples of features becoming smarter, which means using more advanced methods of stats that crunch more data.

| Example | v1 (Low) | v2 (Medium) | v3 (High) |
| ------- | -------- | ----------- | --------- |
| **Gmail: Reply to an email** | Type a manual reply. | The original Smart Reply picked likely replies from a set prepared in advance. | Contextual Smart Replies drafts a detailed response using the whole thread. |
| **Visual Studio: Code completion** | List the methods valid for this object’s type. | IntelliCode moves the most likely methods to the top using the surrounding code. | GitHub Copilot proposes whole lines or a multiline implementation. |
| **Google Pixel: Get the group photo** | Open the frame I picked. | Top Shot recommends a frame from the sequence. | Best Take combines expressions from different frames into one photo, even when someone blinked in every original. |
| **Search industry** | Original Yahoo Directory by category. Editors chose the links and categories in advance. | Google Search ranks pages using signals including links.| Google Search’s AI Mode combines findings across searches. |

The argument I am making is that almost all features can become better with advanced statistics.

### Feature Heatmap  

We can also determine how evolved an application is by how much of it is already Generative, ie, of high-order statistics. On the following table, 🟩 represents low stats features, 🟧 mid, and 🟥 means high-stats (Generative) features. 

| Low  | Medium  | High  | 
| --- | ------ | ---- |
| ![UI-low.jpeg](UI-low.jpeg) | ![UI-mid.jpeg](UI-mid.jpeg) | ![UI-high.jpeg](UI-high.jpeg) |
| Apple Numbers has mostly Execution-based features, with new Generative features hidden behind small buttons on the interface. | Google is the ultimate statistical company, and it doesn't disappoint. Most of the interface is dedicated to search and ads, all powered by medium-order stats. | ChatGPT's main section of the interface is dedicated to Generative AI, including (i think) the 3 suggestions on the main panel. However, it still has some more mechanical features like the list of threads sorted by date on the left side, and others that are powered by search or recommendations. |

### Features that should evolve

To make the case that any feature can evolve, I selected some examples of features that currently have very low stats, they're pure Execution. And what better example than a maths formula. Here are a few examples:

| Example | v1 (Low) | v2 (Medium) | v3 (High) |
| --- | --- | --- | --- |
| **Excel — ADD()** | Add the numeric values in two currency-formatted cells. `20 + 20 = 40` is correct, but `$20 + €20 = $40` is not. | Recognize USD and EUR, then select the exchange rate that applies on the report date. | For `$20 + €20` in a USD report, show `$41.83` at an illustrative rate of 1.0915 USD per EUR. Show the calculation and the rate date as inferred by the column or best guess as today. |
| **Meeting minutes** | Highlight the words that changed. | Bring edits that affect a board decision to the top. | Explain that changing “any two directors” to “any director” would allow one director to sign alone under the proposed wording. Show both passages. |
| **Search** | Open the conversation I name. | Find the messages about a deadline. | Tell me which deadline we agreed, who accepted it, and which earlier date it superseded. Link each part to the message that establishes it. |

Now, I made the case that any feature could be evolved. If ADD() can change, why can't anything else?

### Hybrid features solve current limitations

One key limitation of high-order stats is that some generative features are hard or too expensive to build. 

An example: I would love to train and use an LLM on my whole document base, to power generative features. That would be better, as all your documents would be part of the weights of the deep-neural net, and answers would be smarter. Currently, though, the market doesn't really offer custom training of LLMs for most cases. The solution companies created is to use an LLM with tools, like RAG, where you augment a Generative feature with Search on your docs. In practice, we're bypassing the limitation by creating a hybrid feature that is part High (LLM), part Mid (Search) statistical inference.

Another similar example exists with MPCs. LLM can get context from MCPs and execute actions through MCPs too. An MCP is a low-order feature, a pure execution of an annotated API. Why? Because you can't practically download data from 3rd parties for training. It's not practical or economical to do that. 

It's relevant to highlight that Pure LLMs aren't always better that LLM+RAG/LLM+Tools. At the current stage, RAG and Tools help LLMs know what parts of data are real vs. statistically inferred, and help immensely in compressing models with fewer parameters (3-8B). There is a spot for tools, as there is a place for deterministic computation. Ultimately, though, training all the data in LLMs makes models better are reasoning and brainstorming, which is high-order, and more valuable.

### Investments opportunities 

If this thesis is correct, then I recommend: 

1. **Analyze software by the heat map of generative features**. The less useful generative features a software has, the easier it is to replace it with someting else (generated by AI no less). Corollary: even if a software has a single but superpowerful generative feature, then you don't really need an interface for it and you can use it inside some other tool; long term, that is less valuable than controlling eyeballs. Mapping this out helps you analyze the future-readiness of business.
3. **Build of 1)**. Where features are absent and the heatmap too green, solve for that.
4. **The world needs custom training on data**. If your customers generate data inside your product, you should be offering a generative feature trained with that customers data (and only their data). That wil provide value, and keep customers engaged and loyal. You can build them by Distillation, Pruning, and Fine-Tuning and with other tools.
5. **Local models**. They are a corollary of the previous point. Local models are cheaper to run, and force you to complete on your domain, where you can compete better anyway. Local LLMs also offer customers more control and better cost.


# What this means for the world

I don't think this evolution is limited to plain software. 

Music on Spotify is becoming "generative". And this is not an LLM phenomenon. The copying and editing of songs has happened for a while, with covers, samples and versions growing quite a bit. Humans seem to like new, but familiar tunes. Maybe it's because people don't really want to hear the original, low-fi and mono versions of Beatle songs. And should we need a new recording, or can an AI feature power that remaster? That sample? That cover?

The same goes for Films, and Games. 

And I don't mean that they will all be generated away in a pro studio or some dudes basement and then distributed. Maybe users computers will be generating those versions on the fly. Maybe the NPCs and Bosses of GTA 7 will each of them be an LLM running locally on your device. 

Artists are up in arms about it, and I think we will see where this lands.

### The analog world

What I personally find more interesting is the nature of high-order statistics. 

At some point, LLMs and deep neural networks will become some evolved that they will be like a real brain. In that regard, the more digitally advanced you make a feature, the more Analog it is. That is no surprise, given we are biological machines and yet consider ourselves outside the realm of statistics — we, we have a soul.

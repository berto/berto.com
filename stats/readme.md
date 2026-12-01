# Our statistical future

Nov 30th, 2026

This short text tries to reason about where software is evolving to. By chance, it also answers another important question: are we destined to hear Rolling Stones covers in restaurants?

To make my case, I will start with the simplest example, a spreadsheet function that adds two numbers. 2+2=4, or ADD(2,2)=4. It looks pretty final. But now let's do $20 + 20. Well, you've probably figured that Excel also outputs $40, and I have no problem with that. Now, what should Excel do with $20 + €20? Excel returns $40, which is dumb. A better answer is $41.83, or €38.32, assuming a conversion rate of €1 = $1.0915 for today. In 2026, this very simple operation $20 + €20 returns a wrong answer. It failed to get the right context from the format and the internet. It makes no sense. And from my example, it becomes sort of clear how we would solve this problem better than today.

If we can rebuild the simple ADD function, I expect other familiar software features to have the same opportunity. And I predict that most software will start to be replaced with versions that use statistical models to make more choices on my behalf. I call this the **statistification of software**.

#### Measuring Statistification

First, I will establish a basic classification for features along an **Axis of Statistification**. This axis is defined by what the software decides. At the low end, I specify the operation and the software executes it in a very predictable, deterministic manner. Towards the middle, I leave the software to judge which items fit, which ones belong together, or what’s likely to happen next. At the high end, software not only infers relations between data, but uses that to generate a new answer.

We can name three distinct points on the axis:
- Execution (Low): Compile code, run a program, open a file.
- Estimation (Mid): Rank search results, match similar strings, cluster photos, forecast sales.
- Generative (High): Draft a reply from an email thread, combine several photos, write a full app.

Statistics do useful work at every step from the middle onward. A search engine estimates which pages are relevant. A matching tool works out whether two spellings refer to the same company. A forecast learns from past sales to estimate next month’s demand. At the high end, a model can use patterns learned across many domains to decide which details from a whole email thread belong in a reply and how to say it. The model doing that work can improve as it gets more training data. 

#### Evidence of Statistification

But the Statistification of software hasn't started with Generative AI. It has been happening for a while. When we received one email per day my inbox and there were hundreds of websites, scrolling and opening what we were looking for did the trick. When we started having thousands of emails, and thousands of files, search helped us find what we were looking for. But that still left us to read files and emails and websites and piece the answer together. Today we have billions of data sources, and tools create new documents every minute. Generative models help us compare and combine what’s already there, instantly. Here are some examples on how software increasingly decides how to piece lots of data together for us.

<style>
  .markdown-body table.feature-examples {
    display: table;
    width: 100%;
    table-layout: fixed;
    border-collapse: collapse;
  }

  .markdown-body table.feature-examples tr:nth-child(n) {
    background-color: transparent;
  }

  .markdown-body table.feature-examples th,
  .markdown-body table.feature-examples td {
    padding: 4px 8px;
    text-align: left;
    vertical-align: top;
    overflow-wrap: anywhere;
  }

  @media (max-width: 480px) {
    .markdown-body table.feature-examples th,
    .markdown-body table.feature-examples td {
      padding: 4px;
      font-size: 0.875rem;
      line-height: 1.3;
    }
  }
</style>

<table class="feature-examples">
  <thead>
    <tr>
      <th scope="col">Example</th>
      <th scope="col">Execute</th>
      <th scope="col">Estimate</th>
      <th scope="col">Generate</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th scope="row">Gmail's Smart Reply</th>
      <td>Let me type a reply manually.</td>
      <td>The original Smart Reply picked likely replies from a set.</td>
      <td>Contextual Smart Replies draft a detailed response using the whole thread.</td>
    </tr>
    <tr>
      <th scope="row">Visual Studio's Code completion</th>
      <td>Lists the methods valid for this object type.</td>
      <td>IntelliCode moves the most likely methods to the top using the surrounding code.</td>
      <td>GitHub Copilot proposes implementation.</td>
    </tr>
    <tr>
      <th scope="row">Google Pixel's group photo</th>
      <td>Open the frame I picked.</td>
      <td>Top Shot recommends a frame from the sequence.</td>
      <td>Best Take combines expressions from different frames into one photo, correcting for people blinking in different frames.</td>
    </tr>
    <tr>
      <th scope="row">Search results</th>
      <td>Browse the original Yahoo Directory with links and categories chosen by Editors.</td>
      <td>Google Search ranks pages using signals from links.</td>
      <td>Google Search’s AI Mode combines findings across searches.</td>
    </tr>
  </tbody>
</table>


#### Heatmaps 

You can see this shift just by looking at the interface of common applications. In the following examples, I marked features that <strong style="color: #15803d;">Execute</strong> in green, the ones that <strong style="color: #b45309;">Estimate</strong> in orange, and features that <strong style="color: #b91c1c;">Generate</strong> in red.
</p>

<style>
  .heatmap-image {
    display: block;
    box-sizing: border-box;
    width: 100%;
    max-width: 600px;
    height: auto;
    margin: 0 auto 16px;
    border: 1px solid black;
    border-radius: 8%;
  }
</style>

In **Apple Numbers**, most of the interface is for working directly with cells and formulas. There are a few buttons that open up generative features, but they're pretty low priority as of today. We can say it's a low-stats app.  

<img class="heatmap-image" src="UI-low.jpeg" alt="Apple Numbers interface with execution features highlighted in green">

**Google Search** devotes much of the screen area to ranked links and ads. They now inserted a whole sections for generative AI answers. It's a mid-stats website.  

<img class="heatmap-image" src="UI-mid.jpeg"
     alt="Google Search interface with estimation features highlighted in orange">

**ChatGPT** was the first viral AI app, and Generative features sit at the center of the screen. The sidebar still has some mid-stats and low-stats features, like simple listing of chats by recent changes.  

<img class="heatmap-image" src="UI-high.jpeg"
     alt="ChatGPT interface with generative features highlighted in red">

### Features that should evolve

My stronger claim is that virtually any operation can benefit from a high-order statistical process once you look at what the user is trying to accomplish. Take addition. The arithmetic is exact. Deciding what the quantities represent, whether they can be added, and which result the user wants can be a much harder problem. The same applies to opening a file. Even when opening it is trivial, working out which of six drafts the user means by “the one we agreed to” may require reading the thread.

Quantum mechanics is a reminder of how much a theory can explain by making precise statements about probabilities. It predicts the probabilities of measurement outcomes even when it can’t tell you the outcome of an individual measurement. That’s the analogy I have in mind. An exact operation can sit inside a process that has to make sense of uncertainty. [Quantum measurement basics](https://quantum.cloud.ibm.com/learning/en/courses/use-a-qc-today/quantum-mechanics-basics)

A full expense report shows how much more of the job a spreadsheet could take on.

| Example | v1 (Low) | v2 (Medium) | v3 (High) |
| --- | --- | --- | --- |
| **Excel — add expenses** | Sum the cells I selected. Currency formatting changes how numbers look. | Find the expenses that belong in this month’s report. | Build the reimbursement total from the receipts and company policy. Exclude personal expenses, convert currencies at the applicable rates, and show how the total was calculated. Flag any ambiguous rate dates before finalizing. |
| **Meeting minutes** | Highlight the words that changed. | Bring edits that affect a board decision to the top. | Explain that changing “any two directors” to “any director” would allow one director to sign alone under the proposed wording. Show both passages. |
| **Search** | Open the conversation I name. | Find the messages about a deadline. | Tell me which deadline we agreed, who accepted it, and which earlier date it superseded. Link each part to the message that establishes it. |

### Hybrid features

Hybrid systems are useful for tasks with a clear answer. If I ask for the exact wording of the latest signed proposal, I want the model to fetch it and quote the clause. Retrieval-augmented generation, or RAG, gives the model the relevant document. The Model Context Protocol, or MCP, gives it a way to reach sources and call tools. In the Excel example, a calculator can do the arithmetic exactly once the model has worked out which rate to use.

But suppose I ask whether the supplier’s last email is an attempt to walk back the deal, and how I should reply without souring the relationship. The latest clause is one piece of evidence. Tone, bargaining position, the history between us, and how the supplier might react all matter. My bet is that, as more of the problem depends on human judgment, the strongest results will come from a more capable LLM doing the thinking itself. By a purer LLM, I mean one that can decide which parts of the situation matter and reason across them without a workflow spelling out every step. It can still pull up the contract. The model gets to decide why the contract matters and what to do with it.

### Investment opportunities

1. **Treat a green heatmap as a warning.** If the core of your app is a set of rules, forms, and buttons, I expect users will eventually be able to describe that behavior and get a working copy. Reliability will still matter to those users. It offers less protection as the behavior they rely on becomes easier to reproduce. I’d look for work the app can take over that customers still do by hand. In procurement, that means turning inconsistent quotes into a comparison someone can approve. I’d test it on twenty real sets of bids and measure time to a decision, including the time spent checking the AI’s work.
2. **Look for an advantage in the customer’s data and workflow.** If customers already generate useful data inside your product, build features that make that data useful to them. That could mean retrieving the latest records or adapting the model to their conventions. A feature that can run inside someone else’s interface may still be a business. I’d ask who owns the workflow and what keeps customers coming back.
3. **Consider local models where they earn their keep.** Running a model on the customer’s device can offer more control, lower latency for some tasks, or offline access. Whether it costs less depends on the workload and hardware.

# What this means for the world

I don't think this evolution is limited to plain software.

Covers, samples, and remasters were around long before LLMs. I like new versions of familiar tunes. A restaurant can play the original “Start Me Up.” A recommendation system can pick a bossa nova cover that already exists. The next step is a version made on the spot, quiet enough for dinner and still recognizably the Stones.

The same idea applies to films and games. A studio or some dude in his basement can make a new version and distribute it. Some of those changes could happen on users’ computers as they watch or play. Maybe the NPCs in GTA 7 will run on local models. Artists are already debating what this means for their work, and I think we’ll see where that lands.

### The analog world

So yes, I think we’ll keep hearing Stones covers in restaurants. The difference is that the version we hear might be made for that room, that crowd, and that moment. That’s what I mean by an analog future. Digital tools will increasingly do something we associate with people. They’ll adapt what they make to the situation they find themselves in.

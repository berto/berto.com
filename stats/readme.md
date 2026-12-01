# Our statistical future

Nov 30th, 2026

This short text tries to reason about where software is evolving to.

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

<style>
  .heatmap-example {
    width: min(100%, 600px);
    margin: 0 auto 24px;
    text-align: center;
  }

  .markdown-body .heatmap-example p {
    margin: 0 0 10px;
  }

  .markdown-body .heatmap-example img.heatmap-image {
    display: block;
    box-sizing: border-box;
    width: 100%;
    height: auto;
    margin: 0 auto;
    border: 0;
    border-radius: 16px;
    box-shadow: 0 4px 16px rgba(0, 0, 0, 0.13);
  }
</style>

<div class="heatmap-example">
  <p>In <strong>Apple Numbers</strong>, most of the interface is for working directly with cells and formulas. There are a few buttons that open up generative features, but they're pretty low priority as of today. We can say it's a low-stats app.</p>
  <img class="heatmap-image" src="UI-low.jpeg" alt="Apple Numbers interface with execution features highlighted in green">
</div>

<div class="heatmap-example">
  <p><strong>Google Search</strong> devotes much of the screen area to ranked links and ads. It now has a section for generative AI answers. It's a mid-stats website.</p>
  <img class="heatmap-image" src="UI-mid.jpeg" alt="Google Search interface with estimation features highlighted in orange">
</div>

<div class="heatmap-example">
  <p><strong>ChatGPT</strong> was the first viral AI app, and generative features sit at the center of the screen. The sidebar still has some mid-stats and low-stats features, like listing chats by recent activity.</p>
  <img class="heatmap-image" src="UI-high.jpeg" alt="ChatGPT interface with generative features highlighted in red">
</div>

##### Claims

My stronger claim is that virtually any operation can benefit from a high-order statistical process once you look at what the user is trying to accomplish. Take the original example of addition and the Excel functions + and ADD(). The arithmetic is exact. Deciding what the quantities represent, whether they can be added, and which result the user wants can be a much harder problem. The same applies to lots of other simple and complex actions: opening a file, moving the cursor on a screen, listing suggestions, picking the right gif to reply to a friend.

Even exact operations can sit inside a process that has to make sense of uncertainty. While unrelated, my mind is reminded of the fact that a bunch of Physics stuff like light and particles is understood only by making statements about probabilities. Quantum mechanics predicts the probabilities of measurement outcomes even when it can’t tell you the outcome of an individual measurement. 

#### Hybrid features

Hybrid systems have been used successfully for two reasons: 1) for tasks with a clear answer, and 2) solve clear limitations of pure train and infer systems. If I ask for the exact wording of the latest signed proposal, I want the model to fetch it and quote the clause. Even if the LLM is good enough to retrieve the doc verbatim, LLMs can't be retrained everything you create a new document or update an existing one. This is unfeasible, at least for now. Retrieval-augmented generation, or RAG, gives the model the relevant document. The Model Context Protocol, or MCP, gives it a way to reach 3rd-party sources and call tools. 

Even with these benefits, I think the pure Generative part of software will grow faster, and swallow up more non-generative parts. 

#### Things that deserve to be reinvented

These are the features I’d look at as a builder or investor. A green heatmap is a warning. If an app’s main value is a set of rules, forms, and buttons, I expect users will eventually be able to describe that behavior and get a working copy. A stronger reason to come back is what the app can do with the data people already create there and the work they still have to finish.

Some of these features already estimate. Others could go straight from a button to generating the thing I need. A dash means that stage can be skipped.

<table class="feature-examples reinvention-examples">
  <colgroup>
    <col style="width: 18%">
    <col style="width: 19%">
    <col style="width: 23%">
    <col style="width: 40%">
  </colgroup>
  <thead>
    <tr>
      <th scope="col">Feature</th>
      <th scope="col">Execute</th>
      <th scope="col">Estimate</th>
      <th scope="col">Generate</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th scope="row">1. Spreadsheet functions</th>
      <td>Add the cells I selected.</td>
      <td>Find this month’s reimbursable expenses and the relevant exchange rates.</td>
      <td>Read receipts and company policy, infer which dates and currency the report calls for, then build an auditable formula. In a dollar report, $20 + €20 becomes $41.83 at an illustrative rate of 1.0915 USD per EUR. Show the rate, date, and any exclusions.</td>
    </tr>
    <tr>
      <th scope="row">2. Meeting minutes</th>
      <td>Highlight the words that changed.</td>
      <td>Put edits that could change a decision at the top.</td>
      <td>Show what changes in practice. “Any two directors” becoming “any director” means one person could sign alone under the new wording. Quote both passages and draft a question for the next meeting.</td>
    </tr>
    <tr>
      <th scope="row">3. In-product search</th>
      <td>—</td>
      <td>Rank messages, files, and records by relevance.</td>
      <td>Put the answer above the results. “What deadline did we agree?” returns the final date, who accepted it, and which earlier dates it replaced, with links to the exact messages.</td>
    </tr>
    <tr>
      <th scope="row">4. File lists</th>
      <td>List files by name or date.</td>
      <td>Group files by topic and rank them by relevance to my work.</td>
      <td>Draw a mind map weighted by what matters now. Show which files record decisions, which contradict them, and which unanswered questions block progress. Every node opens its evidence.</td>
    </tr>
    <tr>
      <th scope="row">5. Print and export</th>
      <td>Print the current view or export it to PDF.</td>
      <td>—</td>
      <td>Turn “take this to the board” into a two-page decision brief with a separate evidence appendix. The same source can become a large-print handout, a field checklist, or slides with speaker notes.</td>
    </tr>
    <tr>
      <th scope="row">6. Charts</th>
      <td>Plot the chosen columns.</td>
      <td>Fit a trend and estimate a range of future values.</td>
      <td>Build an interactive explanation of why revenue fell. Combine a projection with uncertainty bands, an animation of how the customer mix shifted, and an infographic annotating the result.</td>
    </tr>
    <tr>
      <th scope="row">7. Minimize and close</th>
      <td>Hide or close the window.</td>
      <td>—</td>
      <td>Collapse the project into a small card with just the timer, the decision I’m waiting for, and my next action. When I come back, reopen the relevant tabs at the exact passages I need.</td>
    </tr>
    <tr>
      <th scope="row">8. Sort and filter</th>
      <td>Apply the conditions I set.</td>
      <td>Rank rows by how likely they are to need attention.</td>
      <td>Make a collection plan from overdue invoices, disputes, and promised payment dates. Split it into calls, reminders, and cases to leave alone, with a reason for each.</td>
    </tr>
    <tr>
      <th scope="row">9. Notifications</th>
      <td>Show alerts in arrival order.</td>
      <td>Rank alerts by urgency and cluster duplicates.</td>
      <td>Replace an afternoon of alerts with the two decisions I need to make. Show who is blocked, what changed, and which follow-ups can wait until tomorrow.</td>
    </tr>
    <tr>
      <th scope="row">10. Sharing and permissions</th>
      <td>Grant the selected people access to the selected file.</td>
      <td>Flag material that probably shouldn’t go to this audience.</td>
      <td>Build the version each recipient needs. Give a supplier the delivery schedule and their responsibilities, remove internal pricing, and show me the proposed access and redactions before sending.</td>
    </tr>
    <tr>
      <th scope="row">11. Approvals</th>
      <td>Approve or reject the submitted request.</td>
      <td>Flag unusual terms or missing evidence.</td>
      <td>Build a decision brief with approval options. Show what happens if I say yes today, approve with a spending cap, or wait a week, including who would be blocked.</td>
    </tr>
    <tr>
      <th scope="row">12. Import</th>
      <td>Load the file and map its columns.</td>
      <td>Match unfamiliar columns and likely duplicate records.</td>
      <td>Read a supplier’s PDFs and spreadsheets into one working table, preserving the original passages behind each field. Where sources disagree, leave a review item with the two versions side by side.</td>
    </tr>
    <tr>
      <th scope="row">13. Undo</th>
      <td>Reverse the last command.</td>
      <td>—</td>
      <td>Undo the intent of a change. “Undo the price rise for renewals” proposes a reversal across the pricing table and draft quotes while preserving unrelated edits. Show the proposed changes before applying them.</td>
    </tr>
    <tr>
      <th scope="row">14. Error messages</th>
      <td>Display an error code and stop.</td>
      <td>Rank likely causes using the logs and recent changes.</td>
      <td>Build a recovery plan from the failed job and its partial results. Show which work can be resumed safely, what needs to be rerun, and how to verify the result.</td>
    </tr>
    <tr>
      <th scope="row">15. Version history</th>
      <td>List snapshots by time and author.</td>
      <td>Group related edits and surface consequential changes.</td>
      <td>Produce a handover explaining what changed, why it changed, and which assumptions are still disputed. Link claims to comments or edits and point out where the reason was never recorded.</td>
    </tr>
    <tr>
      <th scope="row">16. Templates and forms</th>
      <td>Start from a saved template.</td>
      <td>Suggest the closest template for the task.</td>
      <td>Build a form around the decision it needs to support. A supplier onboarding form pre-fills facts from the contract and asks only for the missing information needed to approve the supplier.</td>
    </tr>
    <tr>
      <th scope="row">17. Scheduling</th>
      <td>Book the slot I selected.</td>
      <td>Rank slots by availability and preferences.</td>
      <td>Turn “we need a decision by Friday” into a plan. Check who can decide, find time for a short review, draft the questions for anyone who can’t attend, and show what can be settled asynchronously.</td>
    </tr>
    <tr>
      <th scope="row">18. Music playback</th>
      <td>Play the original “Start Me Up.”</td>
      <td>Pick an existing bossa nova cover for dinner.</td>
      <td>Make a fresh arrangement for this room and this moment. It can start quietly enough for dinner, then shift as the room gets louder while staying recognizably the Stones.</td>
    </tr>
    <tr>
      <th scope="row">19. Film playback</th>
      <td>Play the released cut.</td>
      <td>Suggest scenes or chapters I’m likely to want to revisit.</td>
      <td>When I resume a film after a week, make a spoiler-free recap from scenes I’ve already watched. If I ask about one character, build the recap around what I know about them so far.</td>
    </tr>
    <tr>
      <th scope="row">20. Game characters</th>
      <td>Run the dialogue and behavior the designer scripted.</td>
      <td>Choose a likely response based on the player’s history.</td>
      <td>Let a character remember how I treated them and offer a quest that makes sense for the relationship we’ve built. A model on my device could do this while the game enforces the rules of the world.</td>
    </tr>
  </tbody>
</table>

Some of these ideas are better suited to a model on the device. Think of a game character that remembers what happened even when I’m offline, or a work app that can reason over files that need to stay on my computer. I’d judge the opportunity by how much work it saves, what’s hard for another app to replicate, and whether running it locally gives the user a real benefit.

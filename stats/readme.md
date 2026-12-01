# Our statistical future

Nov 30th, 2026

This short text tries to reason about where software is evolving to.

To make my case, I will start with the simplest example, a spreadsheet function that adds two numbers. 20+20=40. It looks pretty final. But now let's do $20 + 20. Well, you've probably figured that Excel also outputs $40, and I have no problem with that. Now, what should Excel do with $20 + €20? Excel returns $40, which is dumb. A better answer is $41.83, or €38.32, assuming a conversion rate of €1 = $1.0915 for today. In 2026, this very simple operation $20 + €20 returns a wrong answer. It failed to get the right context from the format and the internet. It makes no sense. And from my example, it becomes sort of clear how we would solve this problem better than today.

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
    text-align: left;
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

#### Claims

My stronger claim is that virtually any operation can benefit from a high-order statistical process once you look at what the user is trying to accomplish. Take the original example of addition and the Excel functions + and ADD(). The arithmetic is exact. Deciding what the quantities represent, whether they can be added, and which result the user wants can be a much harder problem. The same applies to lots of other simple and complex actions: opening a file, moving the cursor on a screen, listing suggestions, picking the right gif to reply to a friend.

Even exact operations can sit inside a process that has to make sense of uncertainty. While unrelated, my mind is reminded of the fact that a bunch of Physics stuff like light and particles is understood only by making statements about probabilities. Quantum mechanics predicts the probabilities of measurement outcomes even when it can’t tell you the outcome of an individual measurement. 

#### Hybrid features

Hybrid systems have been used successfully for two reasons: 1) to return specific data for very analytical and precise tasks, and 2) to solve clear limitations of pure train & infer systems. If I ask for the exact wording of an existing document, I want the model to fetch it and quote the clause. Even if the LLM is good enough to retrieve the doc verbatim, LLMs can't be retrained everything you create a new document or update an existing one. This is unfeasible, at least for now. Retrieval-augmented generation, or RAG, gives the model the relevant document. The Model Context Protocol, or MCP, gives it a way to reach 3rd-party sources and call tools. 

Even with these benefits, I think the pure Generative part of software will grow faster, and swallow up more non-generative parts. 

#### Things that deserve to be reinvented

A green heatmap is a warning. If an app’s main value is a set of rules, forms, and buttons, I expect users will eventually be able to describe that behavior and get a working copy. A stronger reason to come back is what the app can do with the data people already create there and the work they still have to finish.

These are the features I’d look at as a builder or investor.

<table class="feature-examples reinvention-examples">
  <colgroup>
    <col style="width: 20%">
    <col style="width: 40%">
    <col style="width: 50%">
  </colgroup>
  <thead>
    <tr>
      <th scope="col">Idea</th>
      <th scope="col">Today</th>
      <th scope="col">Generative</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th scope="row">Context-aware Spreadsheet functions</th>
      <td>$20 + €20 becomes $40.00 </td>
      <td>$20 + €20 becomes $41.83 at a rate of 1.0915 USD per EUR, tied to the date in the header. Show the rate, date, and any exclusions.</td>
    </tr>
    <tr>
      <th scope="row">In-product search</th>
      <td>Rank messages, files, and records by relevance.</td>
      <td>"Deadline” returns documents with deadlines, and upcoming ones, who sets them, who accepted it, with links to the exact messages.</td>
    </tr>
    <tr>
      <th scope="row">File lists</th>
      <td>List files by name or date.</td>
      <td>Draw a mind map weighted by what matters to me now. Show which files open decisions, others with contradictions between them, ways to settle that, etc.</td>
    </tr>
    <tr>
      <th scope="row">Print as anything</th>
      <td>Print the current view or export it to PDF.</td>
      <td>Print as a checklist, field list, per person elements, slides.</td>
    </tr>
    <tr>
      <th scope="row">Charts</th>
      <td>Plot the chosen columns. Fit a trend line.</td>
      <td>Build an interactive reasoning with a projection, turn the Chart into an infographic.</td>
    </tr>
    <tr>
      <th scope="row">Close app window</th>
      <td>Hide or close the window.</td>
      <td>Take apart the app and make it into a small card with just a description of what going on in the background.</td>
    </tr>
    <tr>
      <th scope="row">Sharing as</th>
      <td>Grant the selected people access to the selected file.</td>
      <td>Build the version each recipient needs. Give a supplier the delivery schedule and their responsibilities, remove internal pricing, and show me the proposed access and redactions before sending.</td>
    </tr>
    <tr>
      <th scope="row">Import</th>
      <td>Load the file and map its columns.</td>
      <td>Read a supplier’s PDFs and spreadsheets into one working table, preserving the original passages behind each field. Where sources disagree, leave a review item with the two versions side by side.</td>
    </tr>
    <tr>
      <th scope="row">Undo</th>
      <td>Reverse the last command.</td>
      <td>Offers to revert changes across different softwares where changes propagated to.</td>
    </tr>
    <tr>
      <th scope="row">Error and Fix</th>
      <td>Display an error code and stop.</td>
      <td>Build a feature that proposes a fix to the software.</td>
    </tr>
    <tr>
      <th scope="row">Visual Version Gistory</th>
      <td>List snapshots by time and author.</td>
      <td>Produce a navigable heatmap of changes. Link changes to comments or edits and other elements.</td>
    </tr>
    <tr>
      <th scope="row">Templates and forms</th>
      <td>Start from a saved template.</td>
      <td>Build a form around the decision it needs to support.</td>
    </tr>
    <tr>
      <th scope="row">Auto A/B Testing</th>
      <td>Set-up A/B testing manually</td>
      <td>When the user asks for a feature that does not exist, that is rolled out to him, then tried across others.</td>
    </tr>
    <tr>
      <th scope="row">Cover Music</th>
      <td>Play the original “Start Me Up.”</td>
      <td>Make a fresh arrangement live for the particular audience.</td>
    </tr>
    <tr>
      <th scope="row">Film playback</th>
      <td>Play the released cut.</td>
      <td>When I resume a film after a week, make a spoiler-free recap from scenes I’ve already watched. If I ask about one character, build the recap around what I know about them so far.</td>
    </tr>
    <tr>
      <th scope="row">Better Game characters</th>
      <td>Run the dialogue and behavior through the designer scripted.</td>
      <td>Let a character remember how I treated them and offer a quest that makes sense for the relationship we’ve built. A model on my device could do this while the game enforces the rules of the world.</td>
    </tr>
    <tr>
      <th scope="row">Statistical Money</th>
      <td>Cash, Debit Cards, Stocks, ETFs.</td>
      <td>A custom ETF that tracks your context, risk profile, and hedges against your risks too.</td>
    </tr>
  </tbody>
</table>

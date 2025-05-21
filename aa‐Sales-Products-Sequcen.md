<html><head></head><body><p>Below is a <strong>single Markdown file</strong> you can copy-and-paste directly into a GitHub Wiki.<br>
I replaced the block-quote formatting and verified that each Mermaid diagram sits in its own fenced block that GitHub will recognise (<code inline="">```mermaid</code> … <code inline="">```</code>). No additional configuration is required on GitHub’s side—these should render automatically.</p>
<hr>
<h1>Comparative Review – Reply.io vs Apollo.io vs Outreach.io vs HeyReach</h1>
<h2>1  Introduction</h2>
<p>Modern sales-engagement platforms automate multi-touch outreach across email, phone, LinkedIn, and more.<br>
This page compares <strong>Reply.io, Apollo.io, Outreach.io, and HeyReach</strong> from the perspective of <strong>start-ups and enterprise sales teams</strong>. We cover:</p>
<ul>
<li>
<p>Supported use-cases</p>
</li>
<li>
<p>Pricing tiers</p>
</li>
<li>
<p>Core features and differentiators</p>
</li>
<li>
<p>Sequence-flow diagrams for each tool</p>
</li>
<li>
<p>A unified “generic” workflow</p>
</li>
</ul>
<hr>
<h2>2  Primary Use-Cases</h2>

Platform | Core Use-Cases | Best Fit For
-- | -- | --
Reply.io | Email + LinkedIn + calls + SMS/WhatsApp sequences, AI content, agency mode | SDR/BDR teams, agencies, fast-growing start-ups
Apollo.io | 250 M+ contact database → automated email/call sequences → CRM enrichment | GTM teams needing data and engagement in one tool
Outreach.io | Enterprise-grade sequencing, deal/risk AI, mutual action plans, conversation intelligence | Large sales orgs demanding deep analytics & governance
HeyReach | Multi-account LinkedIn automation, unified inbox, white-label | Agencies & growth teams scaling LinkedIn outreach


<hr>
<h2>5  Mermaid Sequence Diagrams</h2>
<h3>5.1  Reply.io</h3>
<pre><code class="language-mermaid">sequenceDiagram
    participant Rep as Sales Rep
    participant Reply as Reply.io
    participant Prospect

    Rep -&gt;&gt; Reply: Import prospects
    Rep -&gt;&gt; Reply: Launch multichannel sequence
    Reply -&gt;&gt; Prospect: Email #1
    Prospect --&gt;&gt; Reply: (no reply)
    Reply -&gt;&gt; Prospect: LinkedIn connect
    Prospect --&gt;&gt; Reply: Accepts
    Reply -&gt;&gt; Prospect: Email #2
    Prospect -&gt;&gt; Reply: Positive reply
    Reply -&gt;&gt; Rep: Alert &amp; stop sequence
    Rep -&gt;&gt; Prospect: Personal follow-up
</code></pre>
<h3>5.2  Apollo.io</h3>
<pre><code class="language-mermaid">sequenceDiagram
    participant SDR
    participant Apollo
    participant Prospect

    SDR -&gt;&gt; Apollo: Search DB &amp; add leads
    Apollo -&gt;&gt; Prospect: Email #1
    Apollo -&gt;&gt; SDR: Task – Call tomorrow
    SDR -&gt;&gt; Apollo: Log call (no answer)
    Apollo -&gt;&gt; Prospect: Email #2
    Prospect -&gt;&gt; Apollo: Positive reply
    Apollo -&gt;&gt; SDR: Notify &amp; create CRM task
</code></pre>
<h3>5.3  Outreach.io</h3>
<pre><code class="language-mermaid">sequenceDiagram
    participant SDR
    participant Outreach
    participant CRM
    participant AE
    participant Prospect

    SDR -&gt;&gt; Outreach: Enroll lead in sequence
    Outreach -&gt;&gt; Prospect: Email #1
    Outreach -&gt;&gt; SDR: Task – Call
    SDR -&gt;&gt; Outreach: Complete call
    Outreach -&gt;&gt; Prospect: Email #2 (AI-optimised)
    Prospect -&gt;&gt; Outreach: Reply
    Outreach -&gt;&gt; CRM: Create opportunity
    Outreach -&gt;&gt; AE: Assign follow-up
    AE -&gt;&gt; Prospect: Continue engagement
    Outreach -&gt;&gt; AE: Deal AI insights
</code></pre>
<h3>5.4  HeyReach</h3>
<pre><code class="language-mermaid">sequenceDiagram
    participant Manager
    participant HeyReach
    participant LinkedIn
    participant Lead

    Manager -&gt;&gt; HeyReach: Import profile URLs
    Manager -&gt;&gt; HeyReach: Start multi-account campaign
    HeyReach -&gt;&gt; LinkedIn: Sender A – Connect invite
    LinkedIn --&gt;&gt; HeyReach: Invite accepted
    HeyReach -&gt;&gt; LinkedIn: Sender A – Welcome message
    Lead -&gt;&gt; HeyReach: Reply
    HeyReach -&gt;&gt; Manager: Unified Inbox notification
    Manager -&gt;&gt; Lead: Respond as Sender A
    Note over HeyReach: Parallel sends via Sender B…N
</code></pre>
<h3>5.5  Generic Flow (All Platforms)</h3>
<pre><code class="language-mermaid">sequenceDiagram
    participant Team
    participant Platform
    participant Channel
    participant Prospect

    Team -&gt;&gt; Platform: Load leads &amp; set cadence
    loop Automated Outreach
        Platform -&gt;&gt; Prospect: Touch via Channel
        alt Prospect replies
            Prospect -&gt;&gt; Platform: Response
            Platform -&gt;&gt; Team: Alert &amp; stop automation
        else No reply
            Platform -&gt;&gt; Platform: Wait until next step
        end
    end
    Team -&gt;&gt; Prospect: 1-to-1 follow-up
    Platform -&gt;&gt; Team: Analytics &amp; optimisation
</code></pre>
<hr>
<h2>6  Takeaways</h2>
<ul>
<li>
<p><strong>Reply.io</strong> – Cost-effective multichannel; great for lean SDR/agency teams.</p>
</li>
<li>
<p><strong>Apollo.io</strong> – Combines prospect data + sequencing; perfect for early-stage GTM.</p>
</li>
<li>
<p><strong>Outreach.io</strong> – Enterprise powerhouse with deep AI insights and governance.</p>
</li>
<li>
<p><strong>HeyReach</strong> – Best-in-class for scaling LinkedIn outreach across many accounts.</p>
</li>
</ul>
<p>Most companies mix and match: e.g. Apollo for data, Reply/Outreach for multichannel email, HeyReach for LinkedIn. Choose based on channel strategy, team size, and required analytics.</p>
<hr>
<blockquote>
<p><strong>Screenshots:</strong> Upload images to <code inline="">/images</code> and embed as:</p>
<pre><code class="language-md">![Reply sequence builder](images/reply-sequence.png)
</code></pre>
</blockquote>
<p>Copy the whole file above into a GitHub Wiki page—Mermaid diagrams should render instantly.</p></body></html>
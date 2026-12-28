---
title: "Contact & Meeting Scheduling"
url: "/contact/"
comments: false
summary: "Send a tagged inquiry or book a meeting without exposing private contact details"
---

To avoid automated spam, my email address and phone number are not published directly on this page. You can book a tagged meeting slot below, send a message via the form, or connect on [LinkedIn](https://de.linkedin.com/in/andreasjosefwagner/).

## Schedule a Tagged Meeting

Select the topic tag that best matches your inquiry to pick an available slot on [Cal.com](https://cal.com/andreas-wagner-whciug/):

<div class="meeting-grid">
  <a class="meeting-card" href="https://cal.com/andreas-wagner-whciug/30min?notes=%5BTAG%3A+SEMANTICS%5D">
    <div>
      <span class="meeting-tag">[TAG: SEMANTICS] · 30 MIN</span>
      <div class="meeting-title">Semantics &amp; Ontologies</div>
      <div class="meeting-desc">Knowledge Graphs, RDF/OWL/SHACL, SPARQL, and industrial data modelling.</div>
    </div>
  </a>

  <a class="meeting-card" href="https://cal.com/andreas-wagner-whciug/30min?notes=%5BTAG%3A+ARCHITECTURE%5D">
    <div>
      <span class="meeting-tag">[TAG: ARCHITECTURE] · 30 MIN</span>
      <div class="meeting-title">Architecture &amp; Digital Twins</div>
      <div class="meeting-desc">Enterprise &amp; data architecture, IoT cloud platforms, and data strategy.</div>
    </div>
  </a>

  <a class="meeting-card" href="https://cal.com/andreas-wagner-whciug/30min?notes=%5BTAG%3A+SPEAKING-REVIEW%5D">
    <div>
      <span class="meeting-tag">[TAG: SPEAKING-REVIEW] · 30 MIN</span>
      <div class="meeting-title">Speaking &amp; Reviews</div>
      <div class="meeting-desc">Conference talks, panels, EU Commission evaluations, or academic reviews.</div>
    </div>
  </a>

  <a class="meeting-card" href="https://cal.com/andreas-wagner-whciug/15min?notes=%5BTAG%3A+INTRO%5D">
    <div>
      <span class="meeting-tag">[TAG: INTRO] · 15 MIN</span>
      <div class="meeting-title">Quick Intro &amp; Networking</div>
      <div class="meeting-desc">General exchange, mentoring, or initial project discussions.</div>
    </div>
  </a>
</div>

## Send a Tagged Message

<form action="https://api.web3forms.com/submit" method="POST">
  <input type="hidden" name="access_key" value="35ad10a3-0e59-464f-a031-622b56c76b72">
  <input type="hidden" name="subject" value="New Inquiry via andreaswagner.net">
  <input type="hidden" name="from_name" value="andreaswagner.net Contact Form">
  <input type="hidden" name="redirect" value="https://andreaswagner.net/contact/thanks/">
  <input type="checkbox" name="botcheck" style="display: none;">

  <p>
    <label for="tag"><strong>Topic Tag</strong></label><br>
    <select id="tag" name="tag" required>
      <option value="[TAG: SEMANTICS]">[TAG: SEMANTICS] – Ontologies, Knowledge Graphs, RDF/SHACL/SPARQL</option>
      <option value="[TAG: ARCHITECTURE]">[TAG: ARCHITECTURE] – Enterprise Architecture, Digital Twins, Data Strategy</option>
      <option value="[TAG: SPEAKING-REVIEW]">[TAG: SPEAKING-REVIEW] – Talks, Panels, EU &amp; Academic Reviews</option>
      <option value="[TAG: INTRO]">[TAG: INTRO] – General Networking &amp; Mentoring</option>
    </select>
  </p>

  <p>
    <label for="name"><strong>Your Name</strong></label><br>
    <input id="name" type="text" name="name" required>
  </p>

  <p>
    <label for="email"><strong>Your Email</strong></label><br>
    <input id="email" type="email" name="email" required>
  </p>

  <p>
    <label for="message"><strong>Message / Proposed Time Slots (CET/CEST)</strong></label><br>
    <textarea id="message" name="message" rows="6" required></textarea>
  </p>

  <p>
    <button type="submit">Send Message</button>
  </p>
</form>

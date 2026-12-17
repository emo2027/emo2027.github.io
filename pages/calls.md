---
layout: page
title: Call for Papers
permalink: /calls/
description: Call for papers for EMO 2027 - the premier venue for evolutionary multi-criterion optimization.
---

<div class="info-box notice">
  <p>Submissions to EMO 2027 are managed through EasyChair.</p>
  <a href="https://easychair.org/my/conference?conf=emo2027" class="btn btn-primary">Log in to EasyChair</a>
</div>

## Overview

The 14th International Conference on Evolutionary Multi-Criterion Optimization (EMO 2027) invites high-quality submissions presenting original research on all aspects of multi-criterion optimization using evolutionary computation and related approaches.

EMO 2027 will be held **{{ site.data.conference.dates.display }}** at the University of Exeter, {{ site.data.conference.location.full }}.

## Important Dates

<div class="info-box notice">
  <strong>Note:</strong> All deadlines are at 23:59 Anywhere on Earth.
</div>

<table>
  <thead>
    <tr>
      <th>Milestone</th>
      <th>Date</th>
    </tr>
  </thead>
  <tbody>
    {% assign call_dates = site.data.dates.dates | where: "include_in_calls", true %}
    {% for milestone in call_dates %}
    <tr{% if milestone.completed %} class="completed"{% endif %}>
      <td>{{ milestone.name }}</td>
      <td>{% if milestone.date contains '-' %}{{ milestone.date | date: "%-d %B %Y" }}{% else %}{{ milestone.date }}{% endif %}</td>
    </tr>
    {% endfor %}
    <tr>
      <td>Conference Dates</td>
      <td>{{ site.data.conference.dates.display }}</td>
    </tr>
  </tbody>
</table>

<p><a href="{{ '/assets/ics/emo-2027-deadlines.ics' | relative_url }}">Add key deadlines to your calendar (ICS)</a></p>

## Topics of Interest

{{ site.data.topics.intro }}

{% for category in site.data.topics.categories %}

### {{ category.name }}

{% for topic in category.topics %}

- {{ topic }}
  {% endfor %}

{% endfor %}

## Submission Guidelines

### Author Guidelines

- Papers must be submitted as PDF files
- All submissions must be original and not under review elsewhere
- Papers must be prepared using the Springer LNCS templates (LaTeX or Word), available from the [Springer Instructions for Authors of Proceedings](https://www.springer.com/gp/computer-science/lncs/conference-proceedings-guidelines)
- The submission and review process is double-anonymised, so please exclude author names and any other identifying information from the paper at the review stage
- Authors should also review the [Springer Book Authors' Code of Conduct](https://www.springernature.com/gp/authors/book-authors-code-of-conduct)

### Types of Submissions

The conference will comprise the main EMO track, along with special MCDM and Industry tracks.

For full papers (in any track), the page limit is **15 pages including references**. For abstract submissions (in MCDM and Industry tracks only), the page limit is **2 pages including references**. There is no separate limit for the main body and references.

**EMO track:** This is the main track of the conference, where traditional full papers should present state-of-the-art results on theory, algorithms, benchmarking, applications and other topics of interest as outlined in the Topics of Interest section.

**MCDM special track:** This track is intended to foster collaborations and knowledge-exchange between the two distinct but related areas of EMO and Multi-criteria Decision-making (MCDM). It recognises the value of methods in either domain that may be less known in the other, but can be of mutual benefit in solving open challenges in both fields. For this track, authors have the option to submit a full paper or an abstract, which are MCDM focused. Studies that use non-evolutionary methods are also welcome, but the relevance to the EMO field should be indicated for the benefit of the audience.

**Industry special track:** This track is intended to encourage collaborations and knowledge-exchange between practitioners and academics on topics relevant to the conference. The aim is to improve the collective understanding of the fundamental challenges that occur in real-world applications and work collaboratively towards solving them. To emphasise the involvement of practitioners, at least one author of the submission must be from industry or a non-academic institution (e.g. public service) to qualify for submission in this track. Authors have the option to submit a full paper or an abstract, which are focused on industrial/non-academic problems.

### Review Process

All full paper submissions (submitted to any track) will undergo standard peer review (at least 2, typically 3 reviews). The review and selection of abstract submissions will be overseen by the MCDM/Industry chairs and 1-2 additional reviewers from the programme committee if needed.

The review process is double-anonymised; see the author guidelines above for what to exclude from your submission.

## Publication

Accepted papers will be published in **Springer [Lecture Notes in Computer Science (LNCS)](https://www.springer.com/series/558)** and indexed in major databases including:

- Scopus
- Web of Science
- DBLP
- Google Scholar

Proceedings of previous EMO conferences are available via [SpringerLink](https://link.springer.com/conference/emo).

Please note, accepted abstracts will appear in the back matter of proceedings but will not be indexed by Springer in databases, only full papers will be indexed.

## Presentation Requirements

Each accepted full paper or abstract must be covered by the **registration** of at least one co-author who will present the work at the conference, or it will not be included in the proceedings. This registration must be completed by the author registration deadline listed under [Important Dates](#important-dates) above. See the [Registration page]({{ '/registration/' | relative_url }}) for fees and conditions.

Accepted papers, both full and abstract, will be presented as either oral or poster presentations. Submitting authors will be given an option to specify their preference of presentation mode (oral/poster/either), based on what suits their content the best. The final mode of presentation will be decided by considering the authors' preferences, the number of submissions received/accepted, and the conference scheduling constraints.

<!-- Wording from EMO 2025 call for papers -->
The presentation mode assigned will in no way be indicative of the quality or the reviews of the paper.

## Awards

At the conference, we will confer an **Outstanding EMO Paper Award** and an **Outstanding EMO Student Paper Award** (honorarium + plaque). Full papers in any track will be eligible for these awards (independently of presentation mode).

## Tutorials

<div class="info-box notice">
  <p>The call for tutorial proposals has closed. Tutorials take place on Monday 5 April 2027, and the accepted tutorials will be listed on the <a href="{{ '/programme/' | relative_url }}#tutorials">Programme page</a> once they are confirmed.</p>
</div>

{% comment %}
Tutorial call text, hidden when the call closed in December 2026. Kept for reference.

We invite proposals for delivering a **tutorial** at EMO 2027. Tutorials are intended to provide a valuable opportunity for attendees, especially students and early-career researchers, to learn from domain experts in the field. Tutorials should introduce important, emerging, or established research directions in evolutionary multi-criterion optimization and cover key developments with sufficient breadth. Proposals that include interactive elements to engage the audience are particularly encouraged.

The tutorial slots are expected to be **75-90 minutes** and delivered in person. To apply, please send a brief proposal to <a href="mailto:{{ site.data.conference.contact.email }}">{{ site.data.conference.contact.email }}</a> containing the following information:

- Title of the tutorial
- A brief description of the scope and content (~1 page)
- Names, affiliations, and brief biographies of the organiser(s)
- Email address of the corresponding organiser(s)
- If the tutorial has been delivered before, the previous venue(s) and a brief description of any differences from the proposed EMO 2027 version

The tutorial proposal and notification deadlines are listed under [Important Dates](#important-dates) above.
{% endcomment %}

One instructor/presenter of each accepted tutorial is eligible for a discounted registration — see the [Registration page]({{ '/registration/' | relative_url }}) for details.

## Contact

For questions regarding submissions, please contact the Programme Chairs:

{% assign programme_chairs = site.data.organizers.organizer_sections | where: "title", "Programme Chairs" | first %}
{% if programme_chairs %}
{% for chair in programme_chairs.people %}

- **{{ chair.name }}** ({{ chair.affiliation }}){% comment %} Email hidden: {% if chair.email %} — [{{ chair.email }}](mailto:{{ chair.email }}){% endif %}{% endcomment %}
  {% endfor %}
  {% else %}
- **Oliver Schütze** (CINVESTAV-IPN, Mexico)
- **Tea Tušar** (Jožef Stefan Institute, Slovenia)
  {% endif %}

Email: [{{ site.data.conference.contact.email }}](mailto:{{ site.data.conference.contact.email }})

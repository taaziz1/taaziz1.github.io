---
layout: page
title: annoying assistant
description: A virtual assistant designed to be simultaneously helpful and irritating.
img: assets/img/annoying-assistant.png
importance: 2
---

**annoying assistant** is an LLM-powered virtual assistant that sits on your desktop.
While virtual assistants usually help the user, the annoying assistant is a twist on the genre, taking his time to perform simple tasks, playing hide-and-seek when he feels like it, and boring you with random facts you never asked for.
I specifically worked on the appearance of the assistant and everything between typing in a query to displaying the output of the LLM.

<div class="row">
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.liquid loading="eager" path="assets/img/annoying_assistant_prompt.png" title="PharmaFinder Home Page" class="img-fluid rounded z-depth-1" %}
    </div>
</div>
<div class="caption">
    The default assistant avatar.
</div>

Beyond its tendency to quirk up, the assistant uses tooling to:

- Open and close applications
- Ask and answer simple questions
- Perform Google searches
- Navigate to websites

---
title: Team
nav:
  order: 3
  tooltip: About our team
---

{% include section.html %}

# {% include icon.html icon="fa-solid fa-users" %}Current Lab Members

{% include list.html data="members" component="portrait" filters="role: pi" %}

{% include list.html data="members" component="portrait" filters="role: ^(?!pi|honours_graduate.*|collaborator$)" %}

{% include section.html %}

# {% include icon.html icon="fa-solid fa-users" %}Alumni

{% include list.html data="members" component="portrait" filters="role: ^(honours_graduate.*)" %}

{% include list.html data="members" component="portrait" filters="role: research_intern_alum" %}

# {% include icon.html icon="fa-solid fa-users" %}Collaborators

{% include list.html data="members" component="portrait" filters="role: collaborator" %}



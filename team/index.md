---
title: Team
nav:
  order: 3
  tooltip: About our team
---

{% include section.html %}

# {% include icon.html icon="fa-solid fa-users" %}Current Lab Members

{% include list.html data="members" component="portrait" filter="role == 'pi'" %}

{% include list.html data="members" component="portrait" filter="!(role =~ /^(pi|honours_graduate.*|research_intern_alum|collaborator)$/)" %}

{% include section.html %}

# {% include icon.html icon="fa-solid fa-users" %}Alumni

{% include list.html data="members" component="portrait" filter="role =~ /^honours_graduate/" %}

{% include list.html data="members" component="portrait" filter="role == 'research_intern_alum'" %}

# {% include icon.html icon="fa-solid fa-users" %}Collaborators

{% include list.html data="members" component="portrait" filter="role == 'collaborator'" %}



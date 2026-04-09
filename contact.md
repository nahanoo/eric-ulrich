---
title: Contact
intro: Professional contact details and academic profiles.
---

{% assign profile = site.data.profile %}

- **Name:** {{ profile.name }}
- **Position:** {{ profile.position }}
- **Institution:** {{ profile.institution }}
- **Location:** {{ profile.location }}
- **Email:** [{{ profile.email }}](mailto:{{ profile.email }})

## Online profiles
- [ORCID]({{ profile.orcid }})
- [Google Scholar]({{ profile.google_scholar }})
- [GitHub]({{ profile.github }})
- [LinkedIn]({{ profile.linkedin }})

## Office / mailing address
Replace this section with your institutional address, lab website, or booking link.

---
layout: default
title: Famivo – Impressum
permalink: /impressum/
lang: de
---

# Impressum

**Angaben gemäß § 5 DDG und § 18 Abs. 1 MStV** *(Information pursuant to § 5 of the German Digital Services Act and § 18(1) of the German Interstate Media Treaty)*

{{ site.owner_name }}<br>
{{ site.owner_street }}<br>
{{ site.owner_city }}<br>
{{ site.owner_country_de }}

## Kontakt *(Contact)*

E-Mail: <a href="mailto:{{ site.contact_email }}">{{ site.contact_email }}</a>{% if site.contact_phone != "" %}<br>
Telefon: {{ site.contact_phone }}{% endif %}

{% if site.vat_id != "" %}
## Umsatzsteuer-ID *(VAT ID)*

Umsatzsteuer-Identifikationsnummer gemäß § 27a UStG: {{ site.vat_id }}
{% endif %}

---

Famivo ist eine App von {{ site.owner_name }}, Einzelentwickler. *(Famivo is an app by {{ site.owner_name }}, individual developer.)*

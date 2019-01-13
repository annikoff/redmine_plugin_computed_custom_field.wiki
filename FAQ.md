<details id="faq-1"><summary><strong><a href="#faq-1">1. How to retrieve a value from Key/value list custom field?</a></strong></summary>

For example if ID of key/value custom field is 1: 
- `cfs[1].try(:id)` will return ID of selected value
- `cfs[1].try(:name)` will return name of selected value

</details>

<details id="faq-2"><summary><strong><a href="#faq-2">2. How to get access from current issue to its project custom field?</a></strong></summary>

`project.try(:custom_field_value, 1)` Where 1 is current project custom field ID.

</details>
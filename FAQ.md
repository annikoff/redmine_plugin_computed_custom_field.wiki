<strong><a href="#faq-1">1. How to retrieve a value from Key/value list custom field?</a></strong>

For example if ID of key/value custom field is 1: 
- `cfs[1].try(:id)` will return ID of selected value
- `cfs[1].try(:name)` will return name of selected value


<strong><a href="#faq-2">2. How to get access from the current issue to project custom field?</a></strong>

`project.try(:custom_field_value, 1)` Where 1 is current project custom field ID.

<strong><a href="#faq-3">3. How to get access from the current issue to a custom field of another issue?</a></strong>

`Issue.find_by(id: 1).try(:custom_field_value, 2)` Where 1 is ID of another issue and 2 is  ID of custom field.
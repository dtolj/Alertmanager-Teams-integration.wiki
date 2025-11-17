
<img width="495" height="484" alt="image" src="https://github.com/user-attachments/assets/b7733021-e8cb-4425-960c-266665682954" />


I have opted for using the generic webhook instead of msteamsv2_config. 

* Use msteamsv2_config with internal markup templates from where adaptive cards are formatted and sent to Power Automate and requires "Post adaptive card and wait for a response" action.
* Use the generic webhook_config and define the JSON schema and format the adaptive card directly in Power Automate "Post card in a chat or channel"  action.


Alertmanager Config:
```receivers:
  - name: 'teams'
    webhook_configs:
      - send_resolved: true
        url: 'https://'  # Endpoint url generated from 'When a Teams webhook request is received' action
```

<img width="310" height="760" alt="image" src="https://github.com/user-attachments/assets/c8d04e2d-fcda-477e-b071-e99a499acfd9" />

* Parse Json takes the payload and extracts information from the defined schema. 

* Initialize a variable to hold key fields. 
```
Name: instanceArray
Type: Array
Value: []
```

* Add 'Apply to each' action that loops over all alerts. `body('Parse_JSON')?['alerts']`

* Append to array variable assigns alert instance, description and time inside a dictionary.
```
{
  "title": "@{coalesce(items('Apply_to_each')?['labels']?['instance'], 'N/A')}",
  "value": "@{coalesce(items('Apply_to_each')?['annotations']?['description'], 'Unknown')} (*@{if(equals(coalesce(items('Apply_to_each')?['startsAt'], ''), ''), 'Unknown', if(less(div(sub(ticks(utcNow()), ticks(items('Apply_to_each')?['startsAt'])), 36000000000), 1), concat(div(sub(ticks(utcNow()), ticks(items('Apply_to_each')?['startsAt'])), 600000000), ' minutes ago'), concat(div(sub(ticks(utcNow()), ticks(items('Apply_to_each')?['startsAt'])), 36000000000), ' hours ago')))}*)"
}
```
* Compose Instance Table simply reads the array `variables('instanceArray')`

* Post card in a chat or channel

```
{
  "type": "AdaptiveCard",
  "body": [
    {
      "type": "ColumnSet",
      "columns": [
        {
          "type": "Column",
          "width": "auto",
          "items": [
            {
              "type": "Image",
              "url": "@{if(equals(body('Parse_JSON')?['status'], 'firing'), 'https://img.icons8.com/color/48/000000/warning-shield.png', 'https://img.icons8.com/color/48/000000/ok.png')}",
              "size": "Medium",
              "height": "32px"
            }
          ]
        },
        {
          "type": "Column",
          "width": "stretch",
          "items": [
            {
              "type": "TextBlock",
              "text": "@{body('Parse_JSON')?['commonLabels']?['alertname']}",
              "weight": "Bolder",
              "size": "Large",
              "color": "@{if(equals(body('Parse_JSON')?['status'], 'firing'), 'Attention', 'Good')}",
              "wrap": true
            },
            {
              "type": "TextBlock",
              "text": "Alert Group: @{coalesce(body('Parse_JSON')?['groupLabels']?['alert_group'], 'N/A')}",
              "size": "Small",
              "color": "Accent",
              "wrap": true,
              "isSubtle": true
            }
          ]
        }
      ]
    },
    {
      "type": "Container",
      "style": "@{if(equals(body('Parse_JSON')?['status'], 'firing'), 'attention', 'default')}",
      "items": [
        {
          "type": "TextBlock",
          "text": "Total Alerts: @{length(body('Parse_JSON')?['alerts'])}",
          "size": "Small",
          "weight": "Bolder",
          "color": "@{if(equals(body('Parse_JSON')?['status'], 'firing'), 'Attention', 'Good')}"
        }
      ]
    },
    {
      "type": "FactSet",
      "facts": [
      {
          "title": "Environment:",
          "value": "@{coalesce(body('Parse_JSON')?['commonLabels']?['environment'], 'N/A')}"
        },
        {
          "title": "Severity:",
          "value": "@{coalesce(body('Parse_JSON')?['commonLabels']?['severity'], 'N/A')}"
        },
      {
          "title": "Summary:",
          "value": "@{coalesce(body('Parse_JSON')?['commonAnnotations']?['summary'], 'N/A')}"
        }
      ]
    },
    {
      "type": "Container",
      "items": [
        {
          "type": "TextBlock",
          "text": "**Affected Instances**:",
          "weight": "Bolder",
          "size": "Medium",
          "spacing": "Medium"
        },
    {
            "type": "FactSet",
            "facts": @{outputs('Compose_Instance_Table')}
        },
      ],
      "spacing": "ExtraSmall"
    }
  ],
  "$schema": "http://adaptivecards.io/schemas/adaptive-card.json",
  "version": "1.4"
}
```

If you want to output one alert per card, you can remove the loop.

## What's missing
It would be nice to have an acknowledge button to silence an alert and that can be accomplished with the HTTP response action via a API call to alertmanager but that action is not free from Microsoft.

Reference: 
https://adaptivecards.microsoft.com/designer
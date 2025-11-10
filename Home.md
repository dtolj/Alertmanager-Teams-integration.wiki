I have opted for using the generic webhook instead of msteamsv2_config. 

Use msteamsv2_config with internal markup templates from where adaptive cards are formatted and sent to Power Automate and requires "Post adaptive card and wait for a response" action.
Use the generic webhook_config and define the JSON schema and format the adaptive card directly in Power Automate "Post card in a chat or channel"  action.

Alertmanager Config:
receivers:
  - name: 'teams'
    webhook_configs:
      - send_resolved: true
        url: 'https://'  # Endpoint url generated from 'When a Teams webhook request is received' action

<img width="310" height="760" alt="image" src="https://github.com/user-attachments/assets/c8d04e2d-fcda-477e-b071-e99a499acfd9" />


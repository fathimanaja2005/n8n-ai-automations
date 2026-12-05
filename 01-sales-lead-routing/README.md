# 01 - Sales lead routing

A contact form that sorts every enquiry by type, records it in a Google Sheet and emails the team an alert for each new lead.

<img width="960" alt="n8n workflow canvas" src="https://github.com/user-attachments/assets/4a2b5f50-f533-4023-9c8a-c6bad57ecbf3" />



https://github.com/user-attachments/assets/2a30fcf4-df21-48c4-a912-e3dbb4d7539d




## Flow

1. **On form submission:** a hosted n8n form collects full name, email address, inquiry type (sales, support or partnership) and a message.
2. **Switch:** routes the submission on the inquiry type.
3. **Append row in sheet:** each branch writes the lead into its own tab of the Google Sheet with a timestamp.
4. **Send a message:** each branch sends a Gmail alert to the team with the lead's name, email and message, titled for that inquiry type.

   The form also rejects an invalid email address before anything runs. Each inquiry type has its own tab in the sheet.

   ## Nodes

   Form Trigger, Switch (rules mode), Google Sheets (append), Gmail (send).

   ## Setup

   1. Import `workflow.json` into n8n.
   2. Create a Google Sheet with three tabs (sales, support, partnership), each with the columns Timestamp, Full name, Email address, Inquiry Type, Message.
   3. Connect your Google account on the Sheets and Gmail nodes, select your sheet, and set your own address in the Gmail nodes' To field.
   4. Open the form URL from the trigger node and submit a test entry.

      ## Notes

      - The alerts are sent from the connected Gmail account. If you send them to that same account, Gmail will not show a notification, so use a second address to see them arrive.
      - Google OAuth in testing mode expires the token after 7 days. Publish the OAuth app to avoid reconnecting.



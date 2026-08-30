# n8n Automation Portfolio

This repository contains two reusable [n8n](https://n8n.io/) workflow exports. They automate two common office tasks:

1. Turning receipt photos sent through Telegram into organized Google Drive files and a Google Sheets log.
2. Moving Gmail attachments into an organized Google Drive folder structure and recording the email in Google Sheets.

The JSON files are workflow templates, not standalone applications. They must be imported into an n8n account, connected to the correct Telegram/Google accounts, pointed at your own Drive folders and Sheets, tested, and then activated.

Both exports are currently inactive. Nothing runs just because the files are stored in this repository.

## Files at a glance

| File | In plain language | Starts when | Main result |
|---|---|---|---|
| [`Telegram Receipt Photo Processing.json`](./Telegram%20Receipt%20Photo%20Processing.json) | Reads a receipt photo sent to a Telegram bot, asks Gemini to read the receipt, saves the original photo, and logs the extracted details. | A Telegram message arrives. Non-photo messages are ignored. | A Drive archive plus one row in a receipt log Sheet. |
| [`Gmail Multi-Label Export to Sheets & Drive.json`](./Gmail%20Multi-Label%20Export%20to%20Sheets%20%26%20Drive.json) | Watches three Gmail labels, saves email attachments into folders, and records the export status. | An unread email appears under one of the configured Gmail labels. | A Drive attachment archive plus pending/completed audit rows in a Sheet. |
| [`telegram_receipt_processing_ledger.csv`](./telegram_receipt_processing_ledger.csv) | Header-only template for the Telegram deduplication ledger. | Imported into an n8n Data Table or spreadsheet. | Column names for receipt message tracking. |
| [`gmail_multi_label_export_ledger.csv`](./gmail_multi_label_export_ledger.csv) | Header-only template for the Gmail deduplication ledger. | Imported into an n8n Data Table or spreadsheet. | Column names for email export tracking. |

The two CSV files contain column headers only; no personal, email, receipt, or transaction data is included. They are convenient starting points when creating the matching n8n Data Tables described below.

## What you need before importing

You do not need to write code to use these workflows, but you do need access to n8n and the services below.

| Service | Used by | What it is used for |
|---|---|---|
| n8n | Both | Imports and runs the workflows. |
| Telegram Bot API | Receipt workflow | Receives receipt photos from a bot. |
| Google Gemini | Receipt workflow | Reads the receipt image and returns receipt fields. |
| Gmail | Gmail workflow | Finds unread, labeled messages and marks successful exports as read. |
| Google Drive | Both | Creates folders and stores the original photo or attachments. |
| Google Sheets | Both | Provides a human-readable log. |
| n8n Data Tables | Both | Stores message IDs so the same item is not processed twice. |

The exports contain references to credentials and Google resources, but they do not contain the actual API keys, OAuth tokens, or passwords. After import, select credentials that belong to your own n8n account. Treat the workflow files as public templates and never paste secrets into them.

## How to import a workflow

Repeat these steps for each JSON file:

1. Open your n8n workspace.
2. Use the workflow import option and choose the JSON file from this repository.
3. Open every node that connects to Telegram, Gemini, Gmail, Drive, or Sheets.
4. Replace the imported credential reference with your own credential.
5. Replace the imported Sheet, Drive folder, and Data Table references with resources in your account.
6. Save the workflow while it is still inactive.
7. Run the test described in the workflow's section below.
8. Activate it only after the test produces the expected result.

n8n's menu labels can differ slightly between n8n Cloud and self-hosted versions. Look for an option named **Import from File** or **Import workflow**.

---

## Workflow 1: Telegram Receipt Photo Processing

### Purpose

This workflow lets a person send a picture of a receipt to a Telegram bot. The workflow keeps the original image, uses Gemini to read the important receipt details, and records those details in a Google Sheet.

### What happens to each Telegram message

1. **Receive the message.** The Telegram trigger listens for messages and downloads the largest available version of a photo.
2. **Ignore non-photos.** Messages without a photo stop immediately.
3. **Prevent duplicates.** The workflow checks the `telegram_receipt_processing_ledger` Data Table using the Telegram message ID. A message already in that table is skipped.
4. **Read the receipt.** Gemini receives the original image and is asked for JSON containing the merchant, total, currency, receipt date, confidence, and notes.
5. **Clean the result.** The Code node converts the AI response into consistent fields. If the merchant or a positive total is missing, the row is marked `needs_review` instead of `processed`.
6. **Prepare the Drive archive.** The workflow looks for a folder named `Telegram Receipt Photos`. It also looks for a folder named with the submission date in `YYYY-MM-DD` format. Missing folders are intended to be created automatically.
7. **Save the original photo.** The photo is uploaded with its original filename into the date folder.
8. **Write the log.** The extracted details and the Drive link are appended to the `Receipts` tab of the receipt log Sheet.
9. **Record completion.** The Telegram message ID and final status are written to the Data Table ledger.

### Expected Google Drive structure

```text
My Drive/
└── Telegram Receipt Photos/
    └── YYYY-MM-DD/
        └── original receipt photo
```

The date is the date the Telegram message was submitted, not necessarily the date printed on the receipt. The printed receipt date is stored separately in the Sheet.

### Receipt Google Sheet

The exported workflow is configured for a spreadsheet named `Telegram Receipt Log` and a tab named `Receipts`. Use your own spreadsheet and tab after import. Create a header row with these names, or map the columns in the **Append Receipt to Google Sheet** node:

| Column | Meaning |
|---|---|
| `telegram_message_id` | Unique ID of the Telegram message. |
| `telegram_chat_id` | Chat that sent the message. |
| `submitted_by` | Telegram sender name or username. |
| `submitted_at` | Exact submission time in ISO format. |
| `submission_date` | Submission date in `YYYY-MM-DD` format. |
| `merchant_name` | Merchant name read from the receipt. |
| `total_amount` | Numeric total read from the receipt. |
| `currency` | Currency read from the receipt. |
| `receipt_date` | Date printed on the receipt, when found. |
| `extraction_confidence` | Gemini's confidence value from 0 to 1. |
| `processing_status` | `processed` or `needs_review`. |
| `drive_file_id` | Google Drive file ID for the original image. |
| `drive_file_url` | Link to the original image in Drive. |
| `gemini_raw_response` | The original AI response, retained for review. |

The raw Gemini response is limited to 5,000 characters by the workflow. It may contain text from the receipt, so restrict Sheet access to people who should see it.

### Receipt deduplication Data Table

Create an n8n Data Table named `telegram_receipt_processing_ledger` with these columns:

| Column | Meaning |
|---|---|
| `telegram_message_id` | Matching key used to prevent duplicate processing. |
| `chat_id` | Telegram chat ID. |
| `received_at` | Time the photo was received. |
| `processing_status` | Final receipt status. |
| `sheet_row_status` | Set to `logged` after the Sheet row is written. |
| `drive_file_id` | ID of the uploaded receipt photo. |

The two Data Table nodes in the workflow must point to this same table.

### Telegram setup

1. Create a Telegram bot with BotFather and copy its bot token into an n8n Telegram credential. Keep the token private.
2. In the **Telegram Receipt Photo Trigger** node, select that credential.
3. In the **Extract Receipt Details with Gemini** node, select a Google Gemini credential with permission to use the configured Gemini model.
4. Connect Google Drive and Google Sheets credentials in their respective nodes.
5. Point the two Drive nodes at the Drive location you want to use.
6. Point **Append Receipt to Google Sheet** at your own spreadsheet and `Receipts` tab.
7. Point both Data Table nodes at your own receipt ledger.

### Receipt test

Send one clear receipt photo to the bot and confirm all of the following:

- A date folder exists under `Telegram Receipt Photos`.
- The original image is visible in that folder.
- A row appears in `Receipts` with a Drive link.
- The status is `processed` when the merchant and amount were readable, otherwise `needs_review`.
- One row appears in the receipt ledger.
- A second test message with an intentionally unreadable image is logged as `needs_review`, not silently discarded.

---

## Workflow 2: Gmail Multi-Label Export to Sheets & Drive

### Purpose

This workflow monitors three Gmail labels. It gives emails a predictable routing priority, saves every attachment using its original filename, records the result, and marks the email as read only after the export is complete.

This workflow does not summarize email content and does not use AI. It records email metadata and copies the original attachments.

### Gmail labels and routing priority

Create these Gmail labels exactly as written:

| Trigger | Gmail search | Priority |
|---|---|---|
| `AUTO-EXPORT-CLIENTS` | `is:unread label:AUTO-EXPORT-CLIENTS` | Highest |
| `AUTO-EXPORT-FINANCE` | `is:unread label:AUTO-EXPORT-FINANCE -label:AUTO-EXPORT-CLIENTS` | Middle |
| `AUTO-EXPORT-DOCUMENTS` | `is:unread label:AUTO-EXPORT-DOCUMENTS -label:AUTO-EXPORT-CLIENTS -label:AUTO-EXPORT-FINANCE` | Lowest |

Each trigger polls every five minutes. If one email has more than one of these labels, the exclusions make it follow one route: Clients first, then Finance, then Documents.

### What happens to each Gmail message

1. **Find an eligible email.** One of the three triggers finds an unread message with the correct label.
2. **Assign the source label.** The workflow records which route found the email.
3. **Normalize the details.** Sender name, sender email, subject, dates, attachment names, and message IDs are put into consistent fields. Unsafe characters in the sender name are replaced before it is used as a folder name.
4. **Prevent duplicates.** The `gmail_multi_label_export_ledger` Data Table is checked by Gmail message ID.
5. **Write a pending audit row.** The email is appended to the `Email Log` tab with `processing_status = pending`.
6. **Check for attachments.** An email with no attachments skips Drive and can still finish successfully.
7. **Create or reuse folders.** For emails with attachments, the workflow looks for each folder before creating it.
8. **Upload every attachment.** Attachments are split into individual items and uploaded with their original filenames.
9. **Write the completed audit row.** The completed result, folder path, and uploaded count are appended to the Sheet.
10. **Record completion and mark as read.** The final status is written to the ledger, and the Gmail message is marked read only at the end.

### Intended Google Drive structure

```text
Master Folder/
└── Sender Folder/
    └── Gmail label/
        └── YYYY-MM-DD/
            └── original attachment files
```

The sender folder is based on the sender's display name. The Gmail label folder is one of `AUTO-EXPORT-CLIENTS`, `AUTO-EXPORT-FINANCE`, or `AUTO-EXPORT-DOCUMENTS`. The date is the email's received date.

### Gmail Google Sheet

The exported workflow is configured for a spreadsheet named `Gmail Multi-Label Export Log` and a tab named `Email Log`. Use your own spreadsheet and tab after import. Create a header row with these names, or map the columns in both Google Sheets nodes:

| Column | Meaning |
|---|---|
| `gmail_message_id` | Unique Gmail message ID and deduplication key. |
| `thread_id` | Gmail conversation/thread ID. |
| `sender_name` | Display name of the sender. |
| `sender_email` | Email address of the sender. |
| `subject` | Email subject. |
| `received_at` | Received time in ISO format. |
| `received_date` | Received date in `YYYY-MM-DD` format. |
| `source_label` | Label route that processed the message. |
| `attachment_count` | Number of attachments found. |
| `attachment_names` | Attachment names separated by ` | `. |
| `drive_folder_id` | ID of the date folder used for uploads. |
| `drive_folder_path` | Relative path such as `Sender/AUTO-EXPORT-FINANCE/2026-08-31`. |
| `processing_status` | `pending` or `complete`. |
| `processed_at` | Completion time. |
| `uploaded_attachment_count` | Number of successfully uploaded attachments. |

Both Sheet nodes are configured with the Google Sheets **append** operation. Therefore, a successful email normally produces two audit rows: one `pending` row and one `complete` row. This is useful as an audit trail. If you want one row to be updated instead, change the Sheet mapping and operation deliberately and test the result.

### Gmail deduplication Data Table

Create an n8n Data Table named `gmail_multi_label_export_ledger` with these columns:

| Column | Meaning |
|---|---|
| `gmail_message_id` | Matching key used to prevent duplicate exports. |
| `thread_id` | Gmail thread ID. |
| `sender_name` | Sender name. |
| `sender_email` | Sender email. |
| `source_label` | Selected label route. |
| `received_at` | Received timestamp. |
| `received_date` | Received date. |
| `attachment_count` | Number found. |
| `attachment_names` | Names found. |
| `drive_folder_id` | Date folder ID. |
| `drive_folder_path` | Relative Drive path. |
| `processing_status` | Final status. |
| `processed_at` | Completion timestamp. |
| `uploaded_attachment_count` | Number uploaded. |

The skip and completion Data Table nodes must point to this same table.

### Gmail setup

1. Create the three Gmail labels shown above.
2. Connect a Gmail OAuth credential with permission to read matching messages and change their read status.
3. Connect Google Drive and Google Sheets OAuth credentials.
4. Create or choose the Master Folder where the archive should live.
5. In **Find Sender Folder**, choose that Master Folder as the search parent.
6. In **Create Sender Folder**, choose the same Master Folder as the creation parent. The imported export currently searches under a folder cached as `Master Test Folder` but creates a new sender folder at the My Drive root; align these two settings before activation.
7. Point both Google Sheets nodes at your own spreadsheet and `Email Log` tab.
8. Point **Skip Previously Exported Messages** and **Record Completed Export** at your own Gmail ledger Data Table.

### Gmail test

1. Send a test email with one harmless attachment to the connected Gmail account.
2. Apply exactly one of the three export labels and leave the message unread.
3. Wait for the five-minute polling interval or run the trigger test in n8n.
4. Confirm that the attachment appears in the expected sender/label/date folder.
5. Confirm that the Sheet contains a pending row and a completed row.
6. Confirm that `uploaded_attachment_count` matches the number of attachments.
7. Confirm that the original email is now read.
8. Confirm that the message ID is present in the ledger and that the workflow does not export it again.
9. Test an email with no attachment. It should be logged as complete, with zero uploaded attachments, and it should not create an unnecessary Drive folder.

---

## Important review items before activation

These are observations about the current exported JSON, not missing credentials:

- **Telegram branch wiring:** `Receipt Archive Root Ready` currently has no outgoing connection in the export, while the existing-root branch also connects directly to `Find Submission Date Folder`. The later date-folder nodes expect fields such as `root_folder_id` and `submission_date`. Test both “archive folder already exists” and “archive folder does not exist” cases. If the intended path is one continuous flow, connect the ready node to the date-folder search and remove any unintended direct branch.
- **Gmail sender-folder parent:** the search node uses the cached `Master Test Folder`, but the create node is configured with the My Drive root as its parent. Set both to the same Master Folder or new senders can be created in the wrong place and not found on later runs.
- **Resource references:** spreadsheet IDs, tab IDs, folder references, and Data Table references in an exported workflow belong to the environment that created the export. Re-select your own resources after import instead of assuming those references are valid.
- **Permissions:** Google credentials must have access to the exact Sheet and Drive folder. A successful connection alone does not guarantee access to a particular file.
- **AI accuracy:** receipt extraction is an aid, not accounting proof. Review `needs_review` rows and high-value transactions against the original image.

## Troubleshooting for non-technical users

| Symptom | What to check first |
|---|---|
| Nothing happens | The workflow is active, the trigger credential is selected, and the message is actually a photo or unread labeled email. |
| “Credential not found” | Open each service node and select a credential in your n8n account. Imported credential names are not portable. |
| Duplicate rows | Confirm the workflow's Data Table nodes point to one shared ledger and that the message ID column exists. |
| Drive folder is not found | Confirm the Google account can see the parent folder and that the search/create nodes use the same parent. |
| Sheet rows fail | Confirm the tab name and header names match the workflow mapping, and that the Google account can edit the Sheet. |
| Receipt says `needs_review` | Open the original image and check that it is clear, upright, complete, and shows the merchant and total. |
| Gmail attachment count is zero | Confirm the Gmail trigger has `downloadAttachments` enabled and that the message really contains an attachment. |
| Gmail email stays unread | Inspect the last successful nodes. The workflow marks the message read only after the Sheet and ledger steps finish. |

## Privacy and operating guidance

- Receipt images are sent to the configured Gemini service for extraction.
- Gmail attachments are copied into Google Drive and can contain confidential information.
- Telegram chat IDs, Gmail message IDs, sender details, receipt data, and raw AI output are stored in logs.
- Give the bot, Sheet, Drive folder, and n8n workspace only to people who need access.
- Use test accounts and non-sensitive files first.
- Do not commit bot tokens, API keys, OAuth tokens, service-account private keys, or downloaded customer data.
- If these templates are published publicly, replace personal resource names and IDs with your own test resources or placeholders and verify that linked Drive/Sheet resources are not publicly shared.

## Suggested commit message

Because this initial change adds reusable workflow assets and their documentation, a conventional commit message is:

```text
feat: add n8n receipt and Gmail export workflows
```

If only the README is changed in a later commit, use:

```text
docs: clarify n8n workflow setup and usage
```

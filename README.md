# sheets-gemini-linkedin-publisher
A Make.com automation blueprint that watches a Google Sheet for content ideas, leverages the Gemini 2.5 Flash API via HTTP to generate copy, publishes the post to LinkedIn, and updates the row status.
# AI-Powered LinkedIn Content Publisher (Make.com Automation)

This repository contains a Make.com (formerly Integromat) scenario blueprint designed to fully automate social media content scheduling, generation, and cross-platform logging. 

## 🚀 How It Works
1. **Trigger (Google Sheets - Watch New Rows):** Scans a designated content calendar spreadsheet for new topic entries or data rows.
2. **Generation (HTTP - Gemini API POST):** Forwards the row data to the `gemini-2.5-flash` API model endpoint to draft a contextual, platform-optimized text post.
3. **Distribution (LinkedIn - Create a User Text Post):** Instantly publishes the AI-generated text content to the user's professional LinkedIn feed.
4. **Logging (Google Sheets - Update a Row):** Goes back to the original spreadsheet row to write a completion status, timestamp, or tracking confirmation.

## 📦 What's Included
* `/blueprints/sheets-gemini-linkedin-publisher.json`: The complete exported Make.com scenario configuration blueprint.

## 🔧 Setup Instructions
1. Open your **Make.com** account.
2. Create a new scenario, click the three dots (`...`) along the bottom toolbar, and choose **Import Blueprint**.
3. Upload the `.json` file from this repository.
4. Configure your module connections:
   * **First Google Sheets Module:** Link your Drive and choose your target content calendar spreadsheet.
   * **HTTP Module:** Paste your API key/headers and ensure the URL points accurately to your required Gemini endpoint.
   * **LinkedIn Module:** Re-authenticate your LinkedIn profile connection.
   * **Final Google Sheets Module:** Ensure the Row ID maps dynamically to the `Row ID` from the first trigger module to update the correct line.
5. Save the workflow and switch the scheduling toggle to **ON**.

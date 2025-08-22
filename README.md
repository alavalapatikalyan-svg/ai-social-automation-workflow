# AI-Powered Social Media Automation Workflow

This project is an automated workflow designed to transform article links into optimized social media content for multiple platforms, ensuring a consistent and efficient online presence.

## 📝 Description

This automated workflow solves the challenge of manually repurposing content for different social media platforms. It fetches article links from a Google Sheet, uses AI to generate tailored content for each platform, and automatically schedules and publishes the posts, all in a single, seamless pipeline.

## ✨ Key Features

* **Article-to-Post Conversion:** Automatically reads article URLs and transforms them into engaging posts.
* **Multi-Platform Content Generation:** Creates unique, platform-specific content, including long-form posts for LinkedIn and concise comments for X.
* **AI-Powered Content Generation:** Uses an AI API to summarize articles and generate original post copy.
* **Automated Scheduling:** Publishes content on a set schedule.
* **Seamless API Integration:** Connects directly with Google Sheets, X, and LinkedIn.

## 🚀 Technologies Used

* **n8n:** The core workflow automation tool.
* **OpenAI API:** For content generation and article summarization.
* **Google Sheets:** Serves as the data source for article links.
* **X & LinkedIn APIs:** For publishing and scheduling content.

## ⚙️ How to Use

1.  Export the `My workflow.json` file.
2.  Import the workflow into your n8n instance.
3.  Configure your credentials for the Google Sheets, OpenAI, X, and LinkedIn API nodes.
4.  Add article links to your Google Sheet.
5.  Activate the workflow to start the automation.

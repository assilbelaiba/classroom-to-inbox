# Classroom to Inbox

Two [n8n](https://n8n.io) workflows for students who use Google Classroom:

1. **New work alert:** emails you the title, due date and link when a teacher posts new work.
2. **Course summary:** turns a course PDF into a revision PDF and emails it to you. It contains key ideas, the full course section by section, points to double-check, practice questions and answers.

<img src="images/1-cover.png" width="420" alt="Google Classroom, Drive, Gemini, JavaScript and Gmail steps next to a sample revision PDF">

## How it works

```mermaid
flowchart LR
  subgraph Course summary
    A[Google Classroom<br>find the course] --> B[Google Drive<br>download the PDF]
    B --> C[Gemini<br>write the summary]
    C --> D[JavaScript<br>build the PDF]
    D --> E[Gmail<br>send it]
  end
```

```mermaid
flowchart LR
  subgraph New work alert
    A[Every 30 minutes] --> B[Google Classroom<br>list the work]
    B --> C[Keep only<br>new work]
    C --> D[Gmail<br>send the alert]
  end
```

Some details:

- The PDF is generated in plain JavaScript inside an n8n Code node, with no library or outside service.
- The alert remembers what it has already sent, so you don't get the same work twice.
- Due dates arrive in UTC and are converted to Tunis time.
- The prompt asks the AI to keep its own opinions in a separate "to double-check" section.

<img src="images/2-workflow.png" width="420" alt="The 11 steps of the course summary workflow in n8n"> <img src="images/3-summary-pdf.png" width="420" alt="Sample revision PDF about binary search">

*The PDF shows the real layout with sample text.*

## Status

This is a first version, tested on my own PC with n8n 2.49.9.

- The course summary handles one PDF at a time, when you click **Execute**.
- The alert has been tested by hand. Its 30-minute timer starts when you publish the workflow in n8n, and it only runs while your computer and n8n are on.
- AI summaries can contain mistakes. Check them against the course.

## Set it up

You need n8n, a Google account that can open your Classroom, and a [Gemini API key](https://aistudio.google.com/apikey).

1. **Google Cloud:** create a project, turn on the Classroom, Drive and Gmail APIs, and create an OAuth client of type "Web application". Use the redirect URL that n8n shows you.
2. **n8n, Google account:** create a "Google OAuth2 API" credential with your client ID and secret, and these scopes:
   ```
   https://www.googleapis.com/auth/classroom.courses.readonly
   https://www.googleapis.com/auth/classroom.coursework.me.readonly
   https://www.googleapis.com/auth/classroom.courseworkmaterials.readonly
   https://www.googleapis.com/auth/drive.readonly
   https://www.googleapis.com/auth/gmail.send
   ```
3. **n8n, Gemini:** create a "Google Gemini(PaLM) Api" credential with your API key.
4. **Import** the files from [`workflows`](workflows), then choose your credentials in the Google and Gemini steps.
5. **Change these values:**

   | Step | What to change |
   | --- | --- |
   | Write the email | `TO`: your email address |
   | Only this school year | the start date of your school year |
   | Posted since setup | the date from which you want alerts |
   | Pick one PDF | `WANTED`: part of the PDF's file name |

## Privacy

- The workflows can read your courses and Drive files and send email. They cannot read your inbox or change your courses.
- The course PDF is sent to Gemini. On the free tier, Google may use it to improve its products, so don't use it for private documents.
- Keep your API key and client secret in n8n's credentials, never in the workflow files.

## Built with

n8n, JavaScript, the Google Classroom, Drive and Gmail APIs, Gemini, and Claude.

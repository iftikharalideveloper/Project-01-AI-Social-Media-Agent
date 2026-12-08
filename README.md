# Khan Academy --- AI Social Media Agent

An n8n-based AI workflow that turns one education-related idea into
LinkedIn, X, and Instagram drafts, generates a matching image, and
routes the content through human approval.

> **Safety rule:** AI drafts content; a human makes the approval
> decision. This workflow does not automatically publish posts.

## 1. Brand

  Item                   Details
  ---------------------- ------------------------
  Brand                  Khan Academy
  Platform               n8n
  Text generation        Google Gemini
  Image generation       Cloudflare Workers AI
  Approval and records   Google Sheets
  Image storage          Google Drive
  Social platforms       LinkedIn, X, Instagram

The brand voice card was prepared using two official Khan Academy
LinkedIn posts. It is a project voice reference, not a claim that it is
Khan Academy's official internal brand guideline.

### Brand rules

1.  Keep educational information accurate; avoid unsupported statistics
    and claims.
2.  Never make misleading promises about learning outcomes.
3.  Use inclusive, respectful, learner-first language.
4.  Prefer simple language over unnecessary jargon.
5.  Encourage curiosity, exploration, and lifelong learning.
6.  Do not invent facts, research findings, or official brand
    statements.
7.  Include a relevant CTA in every platform draft.
8.  Avoid these misleading phrases: `guaranteed`, `miracle cure`,
    `get rich quick`, `100% guaranteed`.

## 2. Demo

**2-minute demo:** `[video link]`

Suggested walkthrough:

  Time         Demonstration
  ------------ -----------------------------------------------------
  0:00--0:15   Introduce the problem and agent
  0:15--1:15   Run one idea; show three drafts and generated image
  1:15--1:35   Show the Google Sheets human approval step
  1:35--1:55   Show evaluation result and pass rate
  1:55--2:00   Share one important design decision or lesson

Show the working user journey, not just the n8n node layout.

## 3. How it works

The project has three workflows: a parent workflow for the 10-idea
evaluation, a content-generation workflow, and a separate approval
listener.

### A. Parent workflow --- `Project 01 - 10 Ideas Evaluation`

``` text
Manual Trigger
  → Prepare 10 Ideas (Code)
  → Add Brand Information (Edit Fields)
  → Filter
  → Execute Sub-workflow
```

-   **Manual Trigger:** starts the run.
-   **Prepare 10 Ideas:** creates 10 test items and assigns
    `idea_number`.
-   **Add Brand Information:** adds `brand_name`, `brand_voice`,
    `target_audience`, and `brand_rules`.
-   **Filter:** selects the idea number being processed.
-   **Execute Sub-workflow:** passes the idea and brand fields to the
    child workflow.

The 10 original ideas were processed sequentially.

### B. Content-generation workflow --- `Project 01 - AI Social Media Agent - Voice Integration Test`

``` text
When Executed by Another Workflow / Manual Trigger
  → Edit Fields
  → Input Validation
  → Merge
  → Basic LLM Chain + Gemini Chat Model + Structured Output Parser
  → Output Validation
  → Image Prompt Generation
  → Cloudflare Workers AI (HTTP Request)
  → Convert Image to File
  → Upload to Google Drive
  → Append row in Google Sheets
```

-   **Edit Fields:** maps the incoming idea and brand details into the
    expected fields.
-   **Input Validation / Merge:** prepares and combines the input
    data.
-   **Basic LLM Chain + Gemini Chat Model:** generates the platform
    content.
-   **Structured Output Parser:** structures the model response.
-   **Output Validation:** checks required post fields and the X
    character limit.
-   **Image Prompt Generation:** creates a prompt for a related image.
-   **Cloudflare Workers AI:** generates the image.
-   **Convert Image to File:** converts the image response into a file.
-   **Upload to Google Drive:** stores the generated image.
-   **Append row in Google Sheets:** saves the drafts, image
    information, and `Pending` approval status.

### C. Approval Listener

The separate approval workflow watches Google Sheets for review-status
changes.

``` text
Google Sheets Trigger
  → Get row(s) in sheet
  → Mark Existing Approved Row
  → Approval Listener
  → Check Approval Status
      ├─ Approved → Check Duplicate → Approved Posts → Append row
      └─ Rejected → AI Rewrite Posts → Validate Revised Posts
                    → Update row → Pending for human review
```

The workflow also uses feedback and duplicate checks. Rewritten content
returns to `Pending`; AI does not approve its own rewrite. A human must
review it again.

### D. Google Sheets and Drive

The Google Sheets document is `Project 01 - Social Media Approval`.

-   **Sheet1:** generated drafts, validation fields, approval status,
    review notes, and image information.
-   **Approved Posts:** records transferred after approval.
-   **Testing & Review Log:** test IDs, idea numbers, platforms, issues,
    actions, results, and decisions.

Generated images are stored in Google Drive. The sheet stores image
name, file ID, URL, and image status.

### E. Data passed to the child workflow

`idea_number`, `idea`, `brand_name`, `brand_voice`, `target_audience`,
and `brand_rules`.

## 4. Run it

### Requirements

-   An n8n instance.
-   Google account access for Sheets and Drive.
-   Google Gemini credentials configured in n8n.
-   Cloudflare Workers AI credentials.
-   The exported n8n workflow JSON files.

### Setup

1.  Import the n8n workflow JSON exports.
2.  Configure Google Sheets and Google Drive credentials.
3.  Configure Google Gemini credentials for the Gemini Chat Model.
4.  Configure Cloudflare credentials for the image-generation HTTP
    Request node.
5.  Select or reconnect the correct Google Sheets document and tabs.
6.  Check that nodes use your own credential entries and resource IDs.
7.  Test the child content-generation workflow with one idea.
8.  Test both approval paths: Approved and Rejected.
9.  Run the parent 10-idea workflow after individual paths work.

### Security

-   Never commit API keys, access tokens, passwords, or private
    credential files.
-   Do not hardcode secrets in workflow code or exported JSON.
-   Use n8n credentials.
-   Search workflow exports for exposed secrets before submission.
    Revoke and replace any credential that was exposed.

Suggested repository structure (use your actual exported filenames):

``` text
workflows/
├── project-01-10-ideas-evaluation.json
├── project-01-ai-social-media-agent.json
└── approval-listener.json
```

## 5. Evaluation

The 10 original ideas produced 30 posts: 10 each for LinkedIn, X, and
Instagram. Each post was checked against four criteria.

  -------------------------------------------------------------------------
  Criterion             What was checked                             Result
  --------------------- ---------------------- ----------------------------
  Brand Tone            Supportive, inclusive,                   30/30 Pass
                        learner-first, clear,  
                        non-misleading         
                        language               

  Platform Length       Platform-appropriate                     30/30 Pass
                        length; X below 280    
                        characters             

  Banned Words          Four configured                          30/30 Pass
                        prohibited phrases     

  CTA                   Relevant closing                         30/30 Pass
                        question or engagement 
                        action                 

  **Total**             **30 posts × 4                     **120/120 Pass**
                        checks**               
  -------------------------------------------------------------------------

### Final result

  Metric                Result
  ----------------- ----------
  Original ideas            10
  Posts evaluated           30
  Checks                   120
  Passed                   120
  Failed                     0
  **Pass rate**       **100%**

Three extra or duplicate records in the source CSV were excluded from
the 10-idea evaluation.

### Data corrections

Two saved X character counts did not match their actual post text:

  Idea                             Previous count   Recalculated count
  ------------------------------ ---------------- --------------------
  Idea 2 --- Making mistakes                  267                  269
  Idea 5 --- Critical thinking                232                  222

Both X posts remain below 280 characters.

### Method and limitations

-   Brand tone and CTA were manually reviewed against the supplied brand
    rules and post content.
-   X length was checked against the 280-character ceiling.
-   LinkedIn and Instagram length was assessed qualitatively because the
    project rubric did not specify fixed character limits for them.
-   The banned-word scan checked the four configured phrases using
    case-insensitive exact-substring matching. It may not catch every
    synonym, spelling variation, or paraphrase.
-   Individual results and the X count audit are in
    `Project_01_Evaluation_Report.xlsx`.

## 6. Decisions

**Why human approval?** AI content can be inaccurate or unsuitable. A
person remains responsible for the final decision; the workflow does not
automatically publish posts.

**Why Google Sheets?** It gives the reviewer a familiar place to inspect
drafts, image details, and approval status.

**Why Gemini?** It is the text-generation model used by the n8n
generation chain. Structured Output Parser makes the response easier for
later nodes to process.

**Why Cloudflare Workers AI?** It is used for generating an image
related to the submitted idea.

**Why a separate Approval Listener?** It separates generation from human
review, approval, duplicate checks, and transfer to the approved-posts
sheet.

**Why rewrite rejected posts?** Reviewer feedback can guide a revision.
The revised post is validated and returned to `Pending` for another
human decision.

## 7. Cost per run

Actual cost was **not measured** during this project. Do not interpret
this as zero cost.

  -----------------------------------------------------------------------
  Service                 Usage                   Project-specific cost
  ----------------------- ----------------------- -----------------------
  Google Gemini           Draft generation and    Not measured
                          possible rewrite calls  

  Cloudflare Workers AI   Image generation        Not measured

  Google Sheets           Draft, approval, and    Not measured
                          test records            

  Google Drive            Image storage           Not measured

  n8n                     Workflow                Depends on hosting plan
                          execution/hosting       
  -----------------------------------------------------------------------

To calculate a reliable cost per run, record actual Gemini token usage,
image-generation usage, and the provider prices applicable on the date
of the run.

## 8. Next

1.  Add stronger semantic checks for unsupported claims and brand tone.
2.  Improve banned-phrase detection for spelling variations and
    paraphrases.
3.  Record actual token and image usage to calculate cost per run.
4.  Improve error handling and retry reporting for external API
    failures.
5.  Make reviewer feedback and rewrite history easier to audit.
6.  Run a final secret scan on workflow exports and the repository.


## Submission checklist

-   [ ] GitHub repository link is accessible to the reviewer.
-   [ ] Sanitized n8n workflow exports are included.
-   [ ] README contains all eight required sections.
-   [ ] Two-minute demo link is added.
-   [ ] Evaluation report is included.
-   [ ] No API keys, tokens, or passwords are committed.
-   [ ] Demo shows the human approval step.
-   [ ] README evaluation figures match the attached report.

## Project status

The 10 original ideas have been processed. Their three-platform drafts
have been approved, and the 30 posts completed the four-criterion
evaluation with a reported 100% pass rate. The detailed evaluation
report is provided separately.

**GitHub repository:** `[Add repository URL]`\
**Demo video:** `[Add unlisted video link]`

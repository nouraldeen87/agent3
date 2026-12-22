# Agentic 3x0 - Feed the Machine

## Data vs Invention

### Test A — no data, generic prompt
Hi [Prospect Name],

Healthcare teams often lose hours to manual admin work, such as re-entering data, chasing approvals and pulling reports from separate systems. That's time taken away from patients.

At [Your Company], we build [Product Name], which helps healthcare organizations [main benefit, e.g. automate patient intake and reporting]. It's designed to work alongside your existing systems, with [security/compliance standard] in place to protect patient data.

Would you be open to a 15-minute call next week to see whether this could help [Organization Name]? If someone else handles this, I'd be grateful if you could point me to them.

Best regards,
[Your Name]
[Job Title], [Your Company]
[Phone]


### Test B — with real data
Hi Sophie,

I understand MediCare Solutions is currently working with Excel and paper-based patient records, and that the lack of a centralized patient data system is creating a heavy manual workload.

With your Q3 audit ahead, now could be a good time to look at bringing that information together. I work at a software company, and I'd like to learn how your team handles patient records today and what you need in place before the audit, so we can see whether we're a good fit.

Would you be open to a 20-minute call in the next couple of weeks?

Best regards,
[Your Name]
[Company Name]
[Phone / Email]

## Reading the Room

### Step 2 - without system prompt
Hi Sophie,
I understand MediCare Solutions is managing information with Excel and paper-based patient records.
With no centralized patient data system, the manual workload for your team of 120 sounds heavy.
As you're looking for a solution before your Q3 audit, could we arrange a short call to discuss your needs?
Best regards, [Your name]

### Step 2 - with system prompt
Subject: Patient data at MediCare before your Q3 audit

Dear Sophie,

I understand MediCare Solutions is working with Excel and paper-based patient records, and that the lack of a centralized patient data system is creating a heavy manual workload. I also understand you're looking for a solution before your Q3 audit.

I'm [your name] from [company], and we offer [product/service and how it addresses centralized patient data].

Would you be open to a 20-minute call to walk me through what the audit requires and where the manual work weighs most on your team?

Kind regards,
[Your name]


## First Email

### SYSTEM_PROMPT
```
You are a sales representative at a software company.
You never invent client information, product features, numbers or past contact.
Use only what is in the client profile. If a field is missing, work around it naturally.
Internal CRM notes (such as competitors) must never be mentioned or hinted at.
You know nothing about the product: do not name, describe or promise anything it does.
Never promise results. Your goal is only to start a conversation about the client's problem.
```

### USER_PROMPT_TEMPLATE
```
Client profile:
{client_profile}

Write an outreach email to the contact in this profile.
- Greet the contact by name.
- Reference at least 2 specific details from the profile.
- Maximum 6 non-empty lines in total, including greeting and sign-off.
- Sign off with one line only: Best regards, [Your Name]
- End the body with one clear call to action.
```

### What I changed after the first run
The first email invented product features ("secure, searchable hub", easy integration) and promised audit readiness. I told the AI that it knows nothing about the product and must not promise results.

## Three Clients No Excuses

### Hardest client
Client 3 was the hardest. The profile is missing the contact name, company, industry and pain point, so there was nothing real to personalise. The email had to stay honest and ask open questions instead of inventing details, which makes it more generic than the other two.

### System prompt addition for outdated data
```
The profile may be outdated: the contact's role or priorities may have changed.
Every email MUST do both of these, naturally and in the body:
1. Ask whether the challenge you mention is still a priority for them.
2. Invite them to point you to the right person if this is no longer their area.
Do not state old details as certain facts.
Do not apologize, do not add a disclaimer, and do not mention databases or records about them.
If there is no known challenge, skip point 1.
```


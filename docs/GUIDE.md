# 📖 AI Email Writer - Complete User Guide

## Table of Contents
1. [Getting Started](#getting-started)
2. [Step-by-Step Usage](#step-by-step-usage)
3. [Email Type Guide](#email-type-guide)
4. [Tone Selection](#tone-selection)
5. [Examples](#examples)
6. [Tips & Tricks](#tips--tricks)
7. [Troubleshooting](#troubleshooting)

---

## Getting Started

### Starting the Application

#### Option 1: Direct Local File (Windows)
1. Download `index.html`
2. Double-click the file
3. It will open in your default browser
4. Ready to use!

#### Option 2: Python Web Server
```bash
# Navigate to directory
cd /path/to/email-writer-app

# Start server (Python 3)
python -m http.server 8000

# Open browser: http://localhost:8000
```

#### Option 3: GitHub Pages (Published)
Simply visit the hosted version (link provided in repository)

---

## Step-by-Step Usage

### Step 1: Select Email Type
**What it does**: Determines the template structure and opening/closing phrases

**Available Options**:
- Professional/Business
- Job Application
- Follow-up
- Thank You
- Apology
- Request
- Introduction
- Resignation

**💡 Tip**: Choose the type that best matches your main goal, not just the topic.

### Step 2: Enter Recipient Name
**What it does**: Personalizes the greeting with the recipient's name

**How to fill**:
- Enter just the first name: "John" → "Dear John,"
- Leave blank for generic: "[Blank]" → "Dear Recipient,"
- Full name also works: "John Smith" → "Dear John Smith,"

**💡 Tip**: Using a name makes emails feel more personal and professional.

### Step 3: Add Subject/Purpose
**What it does**: Becomes the email subject line

**Examples**:
```
Short input: "meeting"
Enhanced to: "Meeting Request"

Short input: "leave"
Enhanced to: "Leave Application Request"

Longer input: "Quarterly Budget Review Meeting"
Stays as-is: "Quarterly Budget Review Meeting"
```

**💡 Tip**: Be specific. "Budget Discussion" is better than just "Budget".

### Step 4: List Details
**What it does**: Main body content of the email

**Input Formats**:
- Single paragraph
- Multiple bullet points (one per line)
- Mixed content

**Examples**:
```
Bullet points:
- Point 1
- Point 2
- Point 3

Single paragraph:
I would like to discuss the project timeline and resource allocation for Q2.

Short phrases (auto-enhanced):
fever
→ "I am writing to inform you that I am unwell and suffering from fever. 
   I would like to request a leave of absence to recover."
```

**💡 Tip**: More details = better emails. Include as much context as you can.

### Step 5: Choose Tone
**What it does**: Sets the formality and style of the entire email

**Options**:
- **Formal** - For official/legal matters
- **Professional** - Standard business communication
- **Friendly** - Collegial and warm
- **Casual** - Informal team settings

**Affects**:
- Greeting style
- Closing signature
- Overall formality level
- Professional distance

**💡 Tip**: When unsure, choose "Professional" - it works for most situations.

### Step 6: Generate & Copy

1. Click **"Generate Email"** button
2. Email appears instantly below
3. Click **"📋 Copy"** to copy to clipboard
4. Paste into email client
5. Review and customize as needed

---

## Email Type Guide

### 📊 Professional/Business
**Purpose**: General workplace communication

**Use for**:
- Status updates
- Meeting requests
- Team announcements
- Formal workplace topics
- Standard business correspondence

**Structure**:
```
Subject: [Your subject]

Dear [Name],

I hope this email finds you well.

[Your content]

I look forward to your response.

Best regards,
Your Name
```

**Example Input**:
- Type: Professional
- Recipient: John Smith
- Subject: Q2 Budget Review
- Details: Need to discuss budget allocation for new projects

---

### 💼 Job Application
**Purpose**: Resume submission and career inquiries

**Use for**:
- Applying to jobs
- Submitting resumes
- Expressing job interest
- Career inquiries

**Structure**:
```
Subject: [Position] - Application

Dear [Name],

I am writing to express my interest in the position mentioned.

[Your qualifications/interest]

I have attached my resume for your review.

Thank you for considering my application.

Best regards,
Your Name
```

**Example Input**:
- Type: Job Application
- Recipient: Hiring Manager
- Subject: Senior Developer Position
- Details:
  - 5+ years web development experience
  - Expert in React and Node.js
  - Led team of developers

---

### ↩️ Follow-up
**Purpose**: Reconnecting after initial contact

**Use for**:
- Following previous emails
- Checking on responses
- Reconnecting after time
- Sales follow-ups

**Structure**:
```
Subject: [Original topic] - Follow-up

Dear [Name],

I wanted to follow up on my previous email.

[Your content]

I would appreciate any update you can provide.

Best regards,
Your Name
```

**Example Input**:
- Type: Follow-up
- Recipient: Sarah
- Subject: Project Proposal Discussion
- Details: Checking status of Q1 project proposal submitted last week

---

### 🙏 Thank You
**Purpose**: Gratitude and appreciation

**Use for**:
- Post-meeting thank you
- Expressing gratitude
- Appreciating help received
- Professional courtesy

**Structure**:
```
Subject: Thank You for [Topic]

Dear [Name],

I wanted to take a moment to express my sincere gratitude.

[Specific reasons for thanks]

Thank you once again for your time and consideration.

Warm regards,
Your Name
```

**Example Input**:
- Type: Thank You
- Recipient: Michael
- Subject: Your Guidance and Support
- Details: Your mentorship has been invaluable for my career growth and project success

---

### 😔 Apology
**Purpose**: Addressing mistakes and conflicts

**Use for**:
- Apologizing for errors
- Conflict resolution
- Expressing regret
- Professional accountability

**Structure**:
```
Subject: Sincere Apology

Dear [Name],

I am writing to sincerely apologize for the situation.

[Details of apology]

I take full responsibility. Thank you for your understanding.

Best regards,
Your Name
```

**Example Input**:
- Type: Apology
- Recipient: Client Name
- Subject: Missed Deadline
- Details: Delayed project delivery caused inconvenience. Implementing process changes to prevent recurrence.

---

### 📝 Request
**Purpose**: Asking for assistance

**Use for**:
- Requesting help
- Asking for information
- Requesting resources
- Professional help-seeking

**Structure**:
```
Subject: Request for [Topic]

Dear [Name],

I am reaching out to request your assistance with the following:

[Your request details]

I would greatly appreciate your help.

Best regards,
Your Name
```

**Example Input**:
- Type: Request
- Recipient: Department Head
- Subject: Budget Information
- Details:
  - Need 2024 budget allocation details
  - For Q2 planning and forecasting
  - Timeline: needed by end of week

---

### 👋 Introduction
**Purpose**: Making professional connections

**Use for**:
- Networking introductions
- First contact with new people
- Professional introductions
- Starting collaborations

**Structure**:
```
Subject: Introduction - [Your Name/Topic]

Dear [Name],

Allow me to introduce myself. [Background info]

[Details about who you are and why you're reaching out]

I look forward to connecting with you.

Best regards,
Your Name
```

**Example Input**:
- Type: Introduction
- Recipient: Jane Doe
- Subject: Introduction - Digital Marketing Professional
- Details:
  - 8 years experience in digital marketing
  - Expertise in social media and content strategy
  - Interested in potential collaboration

---

### 📋 Resignation
**Purpose**: Professional career transitions

**Use for**:
- Resignation letters
- Job departures
- Career changes
- Professional transitions

**Structure**:
```
Subject: Resignation Notice

Dear [Name],

I am writing to formally notify you of my resignation.

[Your details]

I am committed to ensuring a smooth transition.

Thank you for the opportunities and experiences.

Best regards,
Your Name
```

**Example Input**:
- Type: Resignation
- Recipient: Manager Name
- Subject: Resignation - Effective [Date]
- Details:
  - Last working day: [date - typically 2 weeks]
  - Willing to help train replacement
  - Will document all ongoing projects

---

## Tone Selection

### Formal
**When to use**:
- First time contacting someone
- Legal/compliance matters
- Sensitive topics
- Official communications
- Unfamiliar recipients

**Characteristics**:
- Phrase: "Dear Mr./Ms. [Last Name]"
- Closing: "Sincerely, Your Name"
- Respectful distance
- Official tone throughout

### Professional
**When to use**:
- Most workplace emails
- Business communications
- Standard interactions
- When unsure (safest choice)
- Professional contexts

**Characteristics**:
- Phrase: "Hello [Name]"
- Closing: "Best regards, Your Name"
- Balanced professionalism
- Approachable but formal

### Friendly
**When to use**:
- Internal team members
- Familiar colleagues
- Supportive communications
- Casual workplace culture
- Established relationships

**Characteristics**:
- Phrase: "Hi [Name]"
- Closing: "Warm regards, Your Name"
- Warmer, more personal
- Collegial approach

### Casual
**When to use**:
- Very informal teams
- Established relationships
- Relaxed workplace culture
- Internal communications
- Familiar contacts only

**Characteristics**:
- Phrase: "Hey [Name]"
- Closing: "Thanks, Your Name"
- Relaxed tone
- Informal approach

---

## Examples

### Example 1: Job Application Email

**Inputs**:
```
Type: Job Application
Recipient: Hiring Team
Subject: Senior Software Engineer Position
Details:
- 7+ years full-stack development experience
- Proficient in React, Node.js, and AWS
- Led team of 4 developers
- Passionate about clean code and mentoring
Tone: Professional
```

**Generated Output**:
```
Subject: Senior Software Engineer Position

Hello Hiring Team,

I am writing to express my interest in the position mentioned in the subject line.

- 7+ years full-stack development experience
- Proficient in React, Node.js, and AWS
- Led team of 4 developers
- Passionate about clean code and mentoring

I have attached my resume for your review. I would welcome the opportunity 
to discuss how my skills and experience align with your needs.

Thank you for considering my application.

Best regards,
Your Name
```

---

### Example 2: Professional Meeting Request

**Inputs**:
```
Type: Professional
Recipient: Sarah Chen
Subject: Q2 Planning Meeting
Details:
- Need to align on project timeline
- Discuss resource allocation
- Review budget constraints
Tone: Professional
```

**Generated Output**:
```
Subject: Q2 Planning Meeting

Hello Sarah Chen,

I hope this email finds you well.

- Need to align on project timeline
- Discuss resource allocation
- Review budget constraints

I look forward to your response.

Best regards,
Your Name
```

---

### Example 3: Thank You Email

**Inputs**:
```
Type: Thank You
Recipient: Michael Johnson
Subject: Mentorship and Support
Details:
- Your guidance invaluable for career growth
- Project success attributed to your advice
- Leadership lessons learned
Tone: Formal
```

**Generated Output**:
```
Subject: Thank You for Your Mentorship and Support

Dear Michael Johnson,

I wanted to take a moment to express my sincere gratitude.

- Your guidance invaluable for career growth
- Project success attributed to your advice
- Leadership lessons learned

Thank you once again for your time and consideration.

Sincerely,
Your Name
```

---

### Example 4: Leave Request Email

**Inputs**:
```
Type: Request
Recipient: Manager
Subject: Medical Leave Request
Details:
fever
Tone: Formal
```

**Generated Output**:
```
Subject: Medical Leave Request

Dear Manager,

I am reaching out to request your assistance with the following matter:

I am writing to inform you that I am unwell and suffering from fever. 
I would like to request a leave of absence to recover.

I would greatly appreciate your help with this. 
Please let me know if you need any additional information.

Sincerely,
Your Name
```

---

## Tips & Tricks

### ✅ Do's

1. **Be Specific** - More details create better emails
2. **Use Bullet Points** - Easier to read and understand
3. **Choose Right Tone** - Match the recipient and context
4. **Review Generated Email** - Always proofread before sending
5. **Customize Further** - Personal touches make emails better
6. **Use Names** - Personalization increases response rates
7. **Be Clear** - Avoid ambiguity in requests
8. **Proofread** - Check for typos before sending

### ❌ Don'ts

1. **Don't Leave Details Blank** - Use bullet points or paragraphs
2. **Don't Choose Wrong Type** - Choose the closest template to your goal
3. **Don't Ignore Tone** - Match the situation appropriately
4. **Don't Send Without Review** - Always customize if needed
5. **Don't Use Casual Tone for Formal Situations** - Be appropriate
6. **Don't Make Emails Too Long** - Concise is professional
7. **Don't Skip the Signature** - Add your real name and contact
8. **Don't Ignore Grammar** - Check spelling and punctuation

### 💡 Pro Tips

1. **Multiple Regenerations** - Click regenerate to get different versions
2. **Test Different Tones** - Generate same email in different tones to compare
3. **Prepare Details First** - Write your details first, then input them
4. **Use Short Keywords** - The app will expand them intelligently
5. **Combine Multiple Points** - Better context makes better emails
6. **Save Drafts** - Copy email and save to text file for reference
7. **Leverage Templates** - Each template type has specific advantages
8. **Personalization** - Always replace "Your Name" with your actual name

---

## Troubleshooting

### Email Not Generating?

**Problem**: Clicking Generate does nothing
**Solution**: 
- Check that "Subject/Purpose" field has content
- Check that "Key Points/Details" field has content
- Try clicking Generate again
- Refresh the page if necessary

### Copy Not Working?

**Problem**: Copy button doesn't work
**Solution**:
- Try again - ensure email is generated first
- Check browser compatibility
- Use keyboard (Ctrl+C) as alternative
- Manually select and copy text

### Email Looks Wrong?

**Problem**: Generated email doesn't look right
**Solution**:
- Check details were entered correctly
- Try a different email type
- Regenerate to get variations
- Edit the output email in your email client

### Missing Content?

**Problem**: Some details aren't in the email
**Solution**:
- Very short inputs get expanded, not copied verbatim
- Multiple lines are preserved as bullet points
- Use longer descriptions for better inclusion
- Check that details field had your content

### Privacy Concerns?

**Solution**:
- Your data never leaves your computer
- No internet connection needed
- No servers receive your information
- All processing is local and private

### Browser Compatibility?

**Solution**:
- Use Chrome, Firefox, Safari, or Edge
- Update to latest browser version
- IE11 may not support copy feature
- Try different browser if issues persist

### Offline Not Working?

**Solution**:
- Download the HTML file
- Open locally without web server
- Should work completely offline
- Check file isn't corrupted

---

## Getting Help

- Check FEATURES.md for detailed feature documentation
- Review example emails above
- Try different email types and tones
- Customiz generated output as needed
- Report issues on GitHub

---

**Happy email writing! Send impactful, professional emails with confidence.** ✨

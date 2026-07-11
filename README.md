[Job Application Kit](https://apify.com/macheta/job-application-kit?fpr=data)

# Job Application Kit (AI) — Resume Bullets, Cover Letter, Interview Prep

💼 Resume bullets • 📝 Cover letter • 🎙️ Interview Q&A

Turn a job description + your resume text into a complete **application kit**:

- Improved resume bullets aligned to the role
- A tailored cover letter
- Interview questions + suggested answers
- Skill gaps and concrete fixes

## Keywords (SEO)

cover letter generator, resume bullet rewrite, interview preparation, ATS optimization, job application assistant, career coach ai, skill gap analysis

## Input

- `resumeText` (string)
- `jobDescription` (string)
- `targetRole` (string, optional)
- `language` (string)

## Output

Dataset items (mixed types):

- `resume_bullet`
- `cover_letter`
- `interview_qna`
- `skill_gap`

## Example input

```
{
  "resumeText": "Built APIs, improved uptime, worked with React...",
  "jobDescription": "We need a backend engineer with Python, Postgres, and CI/CD...",
  "targetRole": "Backend Engineer",
  "language": "English"
}
```
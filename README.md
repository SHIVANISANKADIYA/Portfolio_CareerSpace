# CareerSpace student portfolio

A responsive, single-page portfolio prototype built with plain HTML, CSS, and JavaScript. Open `index.html` in a browser to view it.

## Included

- Cinematic dark theme with a softly animated ambient gradient backdrop and a recruiter-friendly light theme
- Portfolio sections for projects, skills, education, experience, certificates, and contact
- Student portrait and Build with Codex certificate, published with the student's permission
- Editable profile, project stories, skill groups, and local preview settings
- CareerSpace job hub with an AI search form backed by the Talent Market Scout's LangGraph workflow and live Adzuna postings, plus browse links for LinkedIn, Naukri, Indeed, Internshala, and Wellfound
- Featured Talent Market Scout Agent project linking to its GitHub repository
- Combine deduplicated AI search results and manually saved job URLs in one feed; filter by title/company, skill, location, experience, work mode, and source
- Compare a saved job to profile skills, experience, and listing requirements with matched and missing terms
- Track Saved, Applied, Interview, Offer, and Rejected stages; application links open the original listing
- Recruiter snapshot, portfolio sharing, QR generation, and accessibility display controls

## Prototype limits

The portfolio site is static. Profile edits, saved jobs, and application stages are stored in the current browser only and do not sync between devices. AI searches call the separate Talent Market Scout FastAPI service, which searches Adzuna and returns deduplicated listings. LinkedIn, Naukri, Indeed, Internshala, and Wellfound links open their own sites; this app does not connect to those accounts or ask for their credentials. Matching uses listing text and profile keywords as guidance, not a hiring prediction. Job applications remain on the employer's website.

The public repository omits the resume PDF and uses placeholder contact details. The original resume and private contact details are not committed here.

## Local setup

Open `index.html` in a browser. Use **Edit portfolio** to customize the profile. The portrait, certificate, and muted looping backdrop are in `assets/`.




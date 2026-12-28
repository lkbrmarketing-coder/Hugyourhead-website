# Hug Your Head Foundation — Website Change Log

---

## December 28, 2026: SEO update
- Added sitemap.xml, robots.txt, official page addresses, organization data for Google and share previews
- Internal links now use the clean addresses (/about instead of about.html), so preview the site through Vercel or a local server, not by double-clicking a file
- Rewrote page titles, descriptions and main headings to say what each page is about
- Added pages: donate, brain-injury-resources-arizona, what-is-a-tbi-support-group, how-to-support-someone-with-a-brain-injury, college-after-brain-injury, helmet-safety-talks, privacy and 404
- Donate Now buttons go to the new Donate page (same six Stripe links); the donation card on Get Involved is unchanged
- Replaced unsourced TBI statistics with CDC figures and linked the source
- Compressed images into the images folder (WebP). Original photos are kept
- Linked Financial Literacy for Life from the homepage card and footer. The main menu is unchanged
- Old blog tag addresses (/tag/...) redirect to About
- Fixed cramped side-by-side cards on phones on TBI Info and Speaking
- Corrected program claims on every page: Financial Literacy for Life and speaking are shown as running now. Support groups, mentoring, wellness classes, education workshops and research support are shown as planned
- Removed "12 Support Groups", "300+ Families Supported" and the research donation and partnership claims. "500+" now says where it comes from
- Financial Literacy pages now say workshops are running instead of starting in late 2026

## November 7, 2026
- Added educational-purposes-only disclaimers to the Financial Literacy page (hero line and full disclaimer above the footer) and a short disclaimer on the sign-up page
- Updated the copyright year to 2026 on every page and made it update automatically
- Sign-up page: confirmed hero image, removed hero subtext and "Please note" box
- Programs page Program 07 now says in-person only
- Image lock-down: every image used by the site is stored locally in the Website folder and tracked in git; full backup made

## November 4, 2026
- Moved Financial Literacy sign-up form to its own page, financial-literacy-signup.html, with a call-to-action button on the program page
- Rebuilt the form with a required Photo & Video Release and electronic signature (release v2-2026-11), conditional participant fields, inline validation, and accessibility improvements
- Added optional contact preference, availability, and accommodations fields
- Rewrote "How the Program Works" for individual sign-up
- Fixed programs.html Program 07 to say in-person only
- Sign-up page: added hero background image, removed hero subtext and the "Please note" box (the Photo & Video Release already states recording is required)

## August 29, 2026 — Update 4
- Updated financial-literacy.html signup form from organization meeting request to individual participant signup
- Changed hero button text to "Sign Up"
- Updated section headline and subtext to reflect individual enrollment

## August 29, 2026 — Update 3
- Removed Financial Literacy for Life from main navigation on all 8 pages (desktop and mobile nav)
- Financial Literacy page remains accessible only via Sign Up button on programs.html
- Verified Sign Up button on programs.html correctly links to financial-literacy.html

## August 29, 2026
- Created financial-literacy.html — full standalone page for Financial Literacy for Life program
- Added Financial Literacy nav link to all pages
- Program includes: overview, core skills, how it works, who it serves, Cardinals partnership section, meeting scheduling form for Sept/Oct 2026

## August 23, 2026
- Updated Dr. Mary Riordan-Karlsson advisory card — replaced McGraw Hill with Karlsson Consulting, updated expertise to education with specialty in neurodiversity
- Added Dr. Penny Dyer to Advisory Team on about.html

## May 23, 2026
- Fixed logo to use local file Hug Your Head.png across all pages
- Fixed NDP Lacrosse photo to use local file across all pages
- Fixed hero background image on index.html
- Downloaded all remote images as local files to prevent future breakage
- Updated all HTML pages to reference local image files only

## May 22, 2026
- Fine tuned Lukas speaking photo position to center 15% on about.html
- Fixed Lukas speaking photo to show top of image using object-position: top on about.html
- Fixed Hospital Recovery image filename to Hospital Recovery.JPG on about.html
- Re-added local image files (Hospital Recovery.JPG, Lukas speaking.JPG, Lukas and Mary with Dr Kwasnica.jpeg) to git tracking
- Reverted recent image changes that caused display issues on about.html
- Updated Claude Code to version 2.1.150 using native installer
- Fixed PATH for Claude Code native installation
- Created CHANGELOG.md to track all website updates going forward

## May 4, 2026
- Added "The Doctor Who Helped Rebuild a Life" section to about.html featuring photo of Lukas, Mary, and Dr. Christina Kwasnica at Cardinals Climb
- Added Financial Literacy for Life program section to programs.html
- Added Financial Literacy for Life preview card to index.html
- Replaced broken TBI page image with Unsplash brain scan photo on tbi.html

## April 30, 2026
- Fixed all social media links across all 7 pages to correct handles: facebook.com/HugYourHead, instagram.com/hugyourhead, youtube.com/@hugyourhead
- Fixed donation buttons on get-involved.html to use six Stripe Payment Links with preset amounts ($25, $50, $100, $250, $500, $1,000)
- Updated newsletter links to http://eepurl.com/hPcne9 across all pages
- Fixed donation button layout to 2-column grid on get-involved.html

## April 14, 2026
- Updated Formspree ID to xkokwgbg on all forms across all 7 pages
- Removed blue eyebrow pill badges from all page headings
- Moved 501c3 nonprofit badge below hero headline on index.html
- Changed "The Woman Beside Him" heading to "A Mother's Love" on about.html

## April 13, 2026
- Initial multi-page website built and deployed: index.html, about.html, tbi.html, programs.html, speaking.html, get-involved.html, contact.html, style.css, script.js
- Deployed to Vercel at hugyourhead-website.vercel.app
- Connected hugyourhead.org domain via Vercel nameservers
- Added vercel.json for clean URLs (no .html extension)
- Fixed factual corrections: Lukas age at accident corrected to 19, coma duration to 2 weeks, rehab location corrected to Barrow Neurological Institute CTN at St. Joseph's Hospital Phoenix AZ
- Updated foundation story copy across all pages
- Corrected Mary Riordan-Karlsson description — removed incorrect nurse reference, updated to reflect doctorate in English
- Added Lukas speaking.JPG local photo to speaking.html and about.html
- Updated Dr. Kwasnica advisory team card with correct background information
- Added Cardinals Climb context to Dr. Kwasnica photo caption

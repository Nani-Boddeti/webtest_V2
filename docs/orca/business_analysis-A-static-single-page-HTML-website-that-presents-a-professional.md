# business_analysis: A static single-page HTML website that presents a professional profile for a software engineer with 11 years of experien

Status: draft

## outOfScope

- Backend server or server-side processing
- Dynamic content management (CMS)
- Analytics or visitor tracking (beyond basic server logs)
- SEO optimization beyond basic <meta> tags
- Contact form or any form submissions
- Database integration
- User authentication or accounts
- Real-time data fetching or API calls (Play Store links are static)
- JavaScript interactivity or frameworks (page is purely static HTML/CSS)
- Integration with live Play Store APIs

## assumptions

- The engineer will provide a professional photo that meets the size and format requirements.
- Both Android apps are live on Google Play Store; static links are known and will be hardcoded into the page.
- The engineer's email address is known and will be used as a static mailto link.
- No contact form or server-side processing is needed; the contact method is a simple email link.
- Hosting will be a simple web server (e.g., Nginx, Apache) or static hosting service; no backend infrastructure is required.
- The engineer may supply additional branding assets, but the base style guide is sufficient to meet the 'clean' expectation.

## userStories

- As a visitor, I want to quickly understand the engineer's background, skills, and current focus on AI.
- As a visitor, I want to see details of the engineer's Android apps, including icons/screenshots and links to the Play Store.
- As a visitor, I want to contact the engineer via a static email link.
- As a visitor, I want the page to be visually clean, professional, and accessible across devices.

## scopeQuestions


## acceptanceCriteria

- Page loads as static HTML with no errors.
- Profile photo is displayed with alt text and meets defined dimensions (300x300px, PNG or JPG, optimized).
- Profile summary includes 11 years of experience and current AI focus.
- Two app sections each include name, icon, screenshot, short description, and a link to Google Play Store that opens in a new tab.
- Contact section contains a clickable mailto email link.
- Layout is responsive and renders correctly on mobile, tablet, and desktop.
- Semantic HTML5 is used (e.g., <header>, <main>, <section>, <footer>), with proper heading hierarchy and ARIA labels where needed.
- All images have descriptive alt text.
- Design follows provided style guide: primary color #2c3e50 (dark blue), background #ecf0f1 (light gray), font family 'Roboto' (sans-serif), clean spacing, and whitespace.

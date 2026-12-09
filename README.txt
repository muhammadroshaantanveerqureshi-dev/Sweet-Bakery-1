GOLDEN CRUMB BAKERY WEBSITE

Included:
- 5 responsive pages: Home, About, Menu & Services, Gallery, Contact
- Shared Black & Gold styling in css/style.css
- JavaScript in js/script.js
- Bootstrap 5 and Bootstrap Icons via CDN
- Sample bakery photos from Unsplash

HOW TO OPEN:
1. Extract the ZIP file.
2. Open the extracted sweet-bakery folder in Visual Studio Code.
3. Open index.html in a browser, or use the VS Code Live Server extension.

IMPORTANT:
The contact form is currently a front-end demo. It validates fields but does not email/store submissions.
Before using it for real customers, connect a form service such as Formspree or FormSubmit and update the form action.

VERCEL DEPLOYMENT:
1. Create a GitHub account and a new repository named sweet-bakery.
2. Open this folder in VS Code. Open Terminal > New Terminal.
3. Run:
   git init
   git add .
   git commit -m "Create Sweet Bakery website"
4. Copy the HTTPS repository URL from GitHub, then run:
   git branch -M main
   git remote add origin https://github.com/YOUR-USERNAME/sweet-bakery.git
   git push -u origin main
   Replace YOUR-USERNAME with your GitHub username.
5. Sign in at https://vercel.com/ using GitHub.
6. Select Add New > Project, import the sweet-bakery repository.
7. For a plain HTML website, leave Framework Preset as Other. Leave Build Command and Output Directory empty.
8. Click Deploy. Vercel will provide your live website URL.
9. Every future push to the connected main branch can trigger a new deployment.

No Node.js build is required for this plain HTML/CSS/JS website.

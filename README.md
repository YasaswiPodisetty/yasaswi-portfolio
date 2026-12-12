# Yasaswi Portfolio
React + Vite + plain CSS. Requires Node.js 18+ (Node 22 recommended).

## Run locally
Extract the ZIP, open this folder in VS Code, then run `npm install` and `npm run dev`. Open the URL printed by Vite. For production run `npm run build` and `npm run preview`.

## Customize
Edit `src/data.js` for projects, skills and links; `src/main.jsx` for page copy; `src/style.css` for styling. Replace `public/resume.pdf` with a public-safe resume. The supplied resume includes a phone number: remove it from the PDF if you do not want it publicly downloadable. The site itself omits the phone number. Project artwork is illustrative, not screenshots. Verify all project links and Archvialia implementation claims before publication. No contact backend is needed: email opens the visitor's mail app.

## Deploy on Vercel
Create a GitHub repository and upload this folder's contents (not node_modules). Import the repository in Vercel, select Vite, build command `npm run build`, output directory `dist`, and deploy. No environment variables required.

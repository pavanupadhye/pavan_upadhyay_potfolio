# Pavan Upadhyay — Portfolio Website

A responsive, one-page professional portfolio built with Next.js App Router, TypeScript and CSS. It is prepared for deployment on Vercel and version control with GitHub.

## Included sections
- Hero / professional introduction
- About
- Areas of focus
- Field experience and activity categories
- Professional approach
- Contact

## Before publishing
1. Confirm the public spelling of your name (this version uses **Pavan Upadhyay**).
2. Replace the LinkedIn URL in `app/page.tsx` with your actual profile URL.
3. Add your own professional portrait and real field photographs. The current hero and field images are temporary remote Unsplash images.
4. Verify the experience duration and all role descriptions. The site uses the details supplied so far and does not claim specific farmer-event counts or crop results.
5. Add only farmer testimonials and feedback that you have permission to publish. Obtain consent before publishing identifiable farmer photos or contact details.

## Run locally
Install Node.js 20.9 or newer.

```bash
npm install
npm run dev
```

Open http://localhost:3000.

## Deploy with GitHub + Vercel
1. Create a new empty GitHub repository named `pavan-upadhyay-portfolio`.
2. Upload the project files or push this folder using Git.
3. Sign in to Vercel using GitHub.
4. Select **Add New → Project**, import the repository and keep the detected Next.js settings.
5. Click **Deploy**. Vercel will provide a live URL.
6. For later updates, push commits to GitHub; Vercel will redeploy automatically.

## Main files
- `app/page.tsx` — website content and sections
- `app/globals.css` — layout, colors and responsive styling
- `app/layout.tsx` — metadata and global layout
- `package.json` — dependencies and scripts

## Content editing
Search `app/page.tsx` for text to update. Search `app/globals.css` for colors and visual styling. The current palette is forest green, soft lime and warm off-white.

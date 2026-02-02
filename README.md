# Massachusetts State Tax Form 128

A web application to fill out the Massachusetts Application for Abatement of Real Property Tax / Personal Property Tax (State Tax Form 128).

## Features

- Fillable web form matching the official Massachusetts form layout
- Optional digital signature (typed or drawn)
- Generates printable PDF matching the original form format
- No server-side processing required (all client-side)
- Does not save any data

## Deployment to Vercel

### Option 1: Vercel CLI
```bash
npm install -g vercel
vercel
```

### Option 2: GitHub Integration
1. Push this repository to GitHub
2. Connect your GitHub repo to Vercel
3. Vercel will auto-deploy on push

### Option 3: Drag & Drop
1. Go to vercel.com/new
2. Drag the project folder to upload

## Files

- `index.html` - Main application (form + PDF generation)
- `vercel.json` - Vercel deployment configuration

## Technical Notes

- Uses [pdf-lib](https://pdf-lib.js.org/) loaded from CDN for client-side PDF generation
- No dependencies to install
- No build step required
- Works as a static site

## Usage

1. Fill out the form fields
2. Optionally add a digital signature (type or draw)
3. Click "Generate Printable PDF"
4. Print the downloaded PDF
5. If you skipped digital signature, sign by hand
6. Attach any additional documentation as noted on the form
7. Submit to your local Board of Assessors

## Notes

- The "Disposition of Application" section is for Assessors' use only and is not fillable
- All form fields are optional - you can generate a PDF with incomplete data
- Remember to attach written authorization if signing as an agent
"# ma-tax-form-128" 

# Wirtshaus – Rechnungen

## Deployment via GitHub → Netlify

Drag-drop on Netlify does NOT support serverless functions.
You need to connect via GitHub. Takes 3 minutes.

### Step 1 – Put this folder on GitHub

1. Go to github.com and sign in (free account)
2. Click the + icon → "New repository"
3. Name it "wirtshaus", set to Private, click "Create repository"
4. Click "uploading an existing file"
5. Drag ALL files from this folder into the upload area
   (make sure you also drag the netlify/ subfolder)
6. Click "Commit changes"

### Step 2 – Connect to Netlify

1. Go to app.netlify.com
2. Click "Add new site" → "Import an existing project"
3. Click "GitHub" and authorize
4. Select the "wirtshaus" repository
5. Leave all build settings as-is (Netlify reads netlify.toml automatically)
6. Click "Deploy site"

Done. Netlify gives you a URL like https://wirtshaus-xyz.netlify.app
Share that URL with anyone — works on any device, no setup needed.

### Folder structure
wirtshaus/
├── index.html                  ← the app
├── netlify.toml                ← tells Netlify where the function is
└── netlify/
    └── functions/
        └── proxy.js            ← serverless API proxy

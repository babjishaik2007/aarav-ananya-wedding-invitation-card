# Aarav Sharma weds Ananya Reddy — Royal Hyderabadi Wedding Website

A responsive, static wedding invitation website styled in **Hyderabadi Royal / Nizami Heritage** aesthetics, structured for direct deployment on **GitHub Pages** and **Vercel**.

## Repository Structure (Root-Ready)
```text
├── index.html          # Main entry point (served automatically by Vercel & GitHub Pages)
├── vercel.json         # Vercel static configuration
├── .gitignore          # Standard ignore rules
├── README.md           # Deployment instructions
└── assets/             # All 6 wedding portraits & original invitation PDF
    ├── couple_garlands.png
    ├── groom_royal.png
    ├── bride_royal.png
    ├── couple_casual.png
    ├── groom_casual.png
    ├── bride_silk_saree.png
    └── hindu_wedding_invitation_sample.pdf
```

## How to Deploy on Vercel (Recommended)
1. Extract this ZIP file.
2. Create a new GitHub repository and upload all extracted files (`index.html`, `vercel.json`, `README.md`, `.gitignore`, and the `assets/` folder) directly to the **root** of the repository.
3. Go to [vercel.com/new](https://vercel.com/new) and import your GitHub repository.
4. Keep **Framework Preset** as `Other` and **Output Directory** as default/empty, then click **Deploy**.

## How to Deploy on GitHub Pages
1. Open your GitHub repository **Settings → Pages**.
2. Under **Build and deployment → Source**, choose **Deploy from a branch**.
3. Select branch `main` and folder `/ (root)`, then click **Save**.

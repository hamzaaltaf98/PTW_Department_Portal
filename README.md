# PTW Department — Unified Portal (Project 1005312)

Combines all three PTW Department web applications into one clean Wison Corporate Light (White, Navy Blue & Red) tabbed portal with shared Google Drive Login for you and your colleague:

1. **Permit Details Consolidator** (`apps/permit-consolidator/index.html`)
2. **PTW & Certificate Coordinator** (`apps/ptw-coordinator/index.html`)
3. **Signatory Form Portal** (`apps/signatory-portal/index.html`)

## Deploy to GitHub Pages (3 Steps)
1. Create a new GitHub repository (for example, `ptw-department`).
2. Unzip `PTW_Department_Portal_Package.zip` and upload `index.html` and the entire `apps/` folder to the root of your repository.
3. Open **Settings → Pages**, select **Deploy from a branch** → **`main`** → **`/ (root)`**, and click **Save**.

## Google Drive Login for You & Your Colleague
- Click **Google Drive Login** in the top-right red button to switch accounts or add your colleague's Google email.
- Click **Drive Ready (Settings)** in the top bar to open each tab's existing Google Apps Script sync URL—all three existing Google Drive vaults (`Permit_Details_30Day_Archive`, `Greenfield PTW Coordinator Vault`, and `Greenfield Signatory Vault`) continue working with zero data migration.
- Share those three Google Drive folders with your colleague as **Editor**.

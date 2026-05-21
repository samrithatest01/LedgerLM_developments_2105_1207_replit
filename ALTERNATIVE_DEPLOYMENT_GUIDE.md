# Alternative Deployment Guide - No Azure DevOps Parallelism Required

## Why This Guide?

Azure DevOps requires Microsoft approval for free build minutes (parallelism).
This can take 1-3 business days. **This guide shows 3 alternative methods that work TODAY.**

---

## Choose Your Method:

| Method | Difficulty | Time | Best For |
|--------|------------|------|----------|
| **Method A: Azure Cloud Shell** | Easy | 30 min | No installations needed |
| **Method B: GitHub Actions** | Medium | 45 min | Automated future builds |
| **Method C: Self-Hosted Agent** | Medium | 60 min | Keep using Azure DevOps |

**Recommended: Method A (Azure Cloud Shell)** - Simplest, works immediately!

---

# Method A: Azure Cloud Shell (RECOMMENDED)

## What is Azure Cloud Shell?

- A **browser-based terminal** in Azure Portal
- **Docker is pre-installed** - no need to install anything!
- **Free** with your Azure subscription
- Works from any computer with a browser

---

## Step A.1: Open Azure Cloud Shell

Time: 5 minutes
Where: Your web browser

### Navigate to Azure Portal:

1. **Open** your web browser (Chrome, Edge, Firefox)

2. **Go to:** https://portal.azure.com

3. **Sign in** with your Matasma Azure account:
   - Email: azure@matasma.com (or your Azure account)
   - Password: (your password)

4. **Look at the top menu bar** - you'll see these icons:
   ```
   [Search bar] [>_] [Bell] [Settings] [?] [Profile]
                 ↑
            Cloud Shell icon (looks like >_ )
   ```

5. **Click:** The `>_` icon (Cloud Shell)

6. **First time only - Choose storage:**
   - A popup appears: "You have no storage mounted"
   - **Click:** "Create storage"
   - Wait 30-60 seconds for setup

7. **Cloud Shell opens** at the bottom of your screen:
   ```
   ┌─────────────────────────────────────────────────┐
   │  Azure Cloud Shell                    Bash ▼   │
   ├─────────────────────────────────────────────────┤
   │  yourname@Azure:~$                              │
   │  █                                              │
   │                                                 │
   └─────────────────────────────────────────────────┘
   ```

8. **Verify Docker is available:**
   ```bash
   docker --version
   ```
   
   **You should see:** `Docker version 20.x.x` or similar

**Cloud Shell is ready!**

---

## Step A.2: Get the Source Code

Time: 10 minutes
Where: Azure Cloud Shell

### Option 1: Clone from GitHub (If you pushed to GitHub)

1. **In Cloud Shell, type:**
   ```bash
   git clone https://github.com/matasma2025/ledgerlm-private.git
   ```

2. **If it asks for credentials:**
   - Username: your GitHub username
   - Password: your GitHub Personal Access Token (not password!)

3. **Navigate into the folder:**
   ```bash
   cd ledgerlm-private
   ```

4. **Verify files are there:**
   ```bash
   ls -la
   ```
   
   **You should see:** Dockerfile, package.json, client/, server/, etc.

---

### Option 2: Upload from Your Computer (If not on GitHub)

1. **In Cloud Shell**, click the **Upload/Download** icon:
   ```
   ┌─────────────────────────────────────────────────┐
   │  Azure Cloud Shell           [↑] [↓] [⚙]  Bash │
   │                               ↑                 │
   │                          Upload icon            │
   └─────────────────────────────────────────────────┘
   ```

2. **Click:** Upload icon (arrow pointing up)

3. **You need to upload a ZIP file:**
   - On your laptop, ZIP your project folder
   - Upload the ZIP file

4. **In Cloud Shell, unzip:**
   ```bash
   unzip ledgerlm-private.zip
   cd ledgerlm-private
   ```

**Source code is ready!**

---

## Step A.3: Login to Both Container Registries

Time: 5 minutes
Where: Azure Cloud Shell

### Login to Matasma ACR (Source):

1. **Type this command:**
   ```bash
   az acr login --name maborledgerlm
   ```

2. **Wait for:** "Login Succeeded"

---

### Login to Bosch ACR (Destination):

1. **Type this command:**
   ```bash
   docker login boschledgerlm.azurecr.io
   ```

2. **When prompted:**
   ```
   Username: boschledgerlm
   Password: v0vubK9B4cus5P1mkHcdxWSebsUb02d3PrF1VSyfpj+ACRBOyoY9
   ```
   
   **Note:** Password won't show as you type - this is normal!

3. **Wait for:** "Login Succeeded"

**Both registries connected!**

---

## Step A.4: Build the Docker Image

Time: 10-15 minutes
Where: Azure Cloud Shell

### Build the image:

1. **Make sure you're in the project folder:**
   ```bash
   pwd
   ```
   **Should show:** `/home/yourname/ledgerlm-private`

2. **Build the Docker image:**
   ```bash
   docker build -t ledgerlm-app:latest .
   ```
   
   **Note:** Don't forget the `.` at the end!

3. **Wait for the build:**
   - This takes 10-15 minutes
   - You'll see lots of output scrolling
   - Wait until you see: `Successfully tagged ledgerlm-app:latest`

4. **Verify the image was created:**
   ```bash
   docker images
   ```
   
   **You should see:**
   ```
   REPOSITORY      TAG       IMAGE ID       SIZE
   ledgerlm-app    latest    abc123def      xxxMB
   ```

**Docker image built!**

---

## Step A.5: Tag and Push to Bosch ACR

Time: 5-10 minutes
Where: Azure Cloud Shell

### Tag the image for Bosch:

1. **Create a tag for Bosch ACR:**
   ```bash
   docker tag ledgerlm-app:latest boschledgerlm.azurecr.io/ledgerlm-app:latest
   ```

2. **Also create a version tag (recommended):**
   ```bash
   docker tag ledgerlm-app:latest boschledgerlm.azurecr.io/ledgerlm-app:v1.0
   ```

---

### Push to Bosch ACR:

1. **Push the latest tag:**
   ```bash
   docker push boschledgerlm.azurecr.io/ledgerlm-app:latest
   ```

2. **Wait for upload:**
   - You'll see progress bars for each layer
   - This takes 5-10 minutes depending on image size

3. **Push the version tag:**
   ```bash
   docker push boschledgerlm.azurecr.io/ledgerlm-app:v1.0
   ```

4. **Verify the push:**
   ```bash
   az acr repository list --name boschledgerlm --output table
   ```
   
   **You should see:** `ledgerlm-app`

**Image pushed to Bosch!**

---

## Step A.6: Verify Image in Bosch ACR (Azure Portal)

Time: 2 minutes
Where: Azure Portal (browser)

1. **Go to:** Azure Portal (https://portal.azure.com)

2. **In search bar, type:** `boschledgerlm`

3. **Click:** on the Container Registry result

4. **In left menu, click:** "Repositories"

5. **You should see:** `ledgerlm-app`

6. **Click:** on `ledgerlm-app`

7. **You should see tags:**
   - `latest`
   - `v1.0`

**Deployment complete!**

---

## Step A.7: (Next Step) Deploy to Bosch VM

After the image is in Bosch ACR, you need to:

1. **SSH into Bosch VM** (ledger-llm-VM)
2. **Pull the image** from Bosch ACR
3. **Run the container**

This is covered in the VM deployment section of the main guide.

---

# Method B: GitHub Actions (Automated Builds)

## What is GitHub Actions?

- **Free CI/CD** built into GitHub
- **No parallelism approval needed**
- Automatically builds when you push code
- Free tier: 2,000 minutes/month for private repos

---

## Step B.1: Create GitHub Actions Workflow

Time: 10 minutes
Where: Your code editor (VS Code, Replit, etc.)

### Create the workflow file:

1. **In your project**, create folder structure:
   ```
   .github/
   └── workflows/
       └── deploy.yml
   ```

2. **Create file:** `.github/workflows/deploy.yml`

3. **Paste this content:**

```yaml
name: Build and Deploy to Bosch ACR

on:
  push:
    branches: [ main ]
  workflow_dispatch:  # Allow manual trigger

env:
  BOSCH_REGISTRY: boschledgerlm.azurecr.io
  IMAGE_NAME: ledgerlm-app

jobs:
  build-and-push:
    runs-on: ubuntu-latest
    
    steps:
    - name: Checkout code
      uses: actions/checkout@v4

    - name: Set up Docker Buildx
      uses: docker/setup-buildx-action@v3

    - name: Login to Bosch ACR
      uses: docker/login-action@v3
      with:
        registry: ${{ env.BOSCH_REGISTRY }}
        username: ${{ secrets.BOSCH_ACR_USERNAME }}
        password: ${{ secrets.BOSCH_ACR_PASSWORD }}

    - name: Build and push Docker image
      uses: docker/build-push-action@v5
      with:
        context: .
        push: true
        tags: |
          ${{ env.BOSCH_REGISTRY }}/${{ env.IMAGE_NAME }}:latest
          ${{ env.BOSCH_REGISTRY }}/${{ env.IMAGE_NAME }}:${{ github.run_number }}
        cache-from: type=gha
        cache-to: type=gha,mode=max

    - name: Image digest
      run: echo "Image pushed successfully!"
```

---

## Step B.2: Add Secrets to GitHub

Time: 5 minutes
Where: GitHub.com

### Navigate to repository settings:

1. **Go to:** https://github.com/matasma2025/ledgerlm-private

2. **Click:** "Settings" tab (top menu, far right)

3. **In left sidebar:**
   - **Look for:** "Secrets and variables"
   - **Click:** the arrow to expand
   - **Click:** "Actions"

4. **You'll see:** "Repository secrets" section

---

### Add first secret (Username):

1. **Click:** "New repository secret" (green button)

2. **Fill in:**
   - **Name:** `BOSCH_ACR_USERNAME`
   - **Secret:** `boschledgerlm`

3. **Click:** "Add secret"

---

### Add second secret (Password):

1. **Click:** "New repository secret" again

2. **Fill in:**
   - **Name:** `BOSCH_ACR_PASSWORD`
   - **Secret:** `v0vubK9B4cus5P1mkHcdxWSebsUb02d3PrF1VSyfpj+ACRBOyoY9`

3. **Click:** "Add secret"

**Secrets configured!**

---

## Step B.3: Push and Trigger Build

Time: 5 minutes
Where: Your terminal / Git

### Commit and push the workflow:

1. **Add the new files:**
   ```bash
   git add .github/workflows/deploy.yml
   ```

2. **Commit:**
   ```bash
   git commit -m "Add GitHub Actions deployment workflow"
   ```

3. **Push:**
   ```bash
   git push origin main
   ```

---

### Watch the build:

1. **Go to:** https://github.com/matasma2025/ledgerlm-private

2. **Click:** "Actions" tab

3. **You'll see:** Your workflow running

4. **Click:** on the running workflow to see details

5. **Wait:** 10-15 minutes for build + push

6. **When complete:** Green checkmark!

**Automated deployment configured!**

---

# Method C: Self-Hosted Azure DevOps Agent

## What is a Self-Hosted Agent?

- Runs on YOUR computer (Matasma laptop or any VM)
- **No Microsoft approval needed**
- Uses your computer's resources for builds
- Free and unlimited

---

## Step C.1: Create Agent Pool

Time: 5 minutes
Where: Azure DevOps

1. **Go to:** https://dev.azure.com/matasma-dev/LedgerLM

2. **Click:** "Project settings" (bottom left, gear icon)

3. **In left menu, under "Pipelines":**
   - **Click:** "Agent pools"

4. **Click:** "Add pool" (top right)

5. **Fill in:**
   - **Pool type:** Self-hosted
   - **Name:** `matasma-agents`
   - **Grant access permission:** Check this box

6. **Click:** "Create"

**Agent pool created!**

---

## Step C.2: Get Agent Download Link

Time: 2 minutes
Where: Azure DevOps

1. **Click:** on your new pool `matasma-agents`

2. **Click:** "Agents" tab

3. **Click:** "New agent" (top right)

4. **You'll see download options:**
   - Windows
   - macOS
   - Linux

5. **Click:** "Windows" (if using Windows laptop)

6. **Click:** "Download" button

7. **Save** the ZIP file to your computer

**Agent downloaded!**

---

## Step C.3: Install the Agent

Time: 15 minutes
Where: Your Matasma laptop

### Extract and configure:

1. **Create folder:** `C:\azagent`

2. **Extract** the downloaded ZIP to `C:\azagent`

3. **Open** Command Prompt **as Administrator**:
   - Click Start
   - Type "cmd"
   - Right-click "Command Prompt"
   - Click "Run as administrator"

4. **Navigate to agent folder:**
   ```cmd
   cd C:\azagent
   ```

5. **Run configuration:**
   ```cmd
   config.cmd
   ```

6. **Answer the prompts:**
   ```
   Enter server URL: https://dev.azure.com/matasma-dev
   Enter authentication type (PAT): [Press Enter for PAT]
   Enter personal access token: [Create one - see below]
   Enter agent pool: matasma-agents
   Enter agent name: matasma-laptop
   Enter work folder: [Press Enter for default]
   ```

---

### Create Personal Access Token (PAT):

1. **In Azure DevOps**, click your profile icon (top right)

2. **Click:** "Personal access tokens"

3. **Click:** "New Token"

4. **Fill in:**
   - **Name:** `agent-token`
   - **Expiration:** 90 days (or custom)
   - **Scopes:** Full access (or select "Agent Pools - Read & manage")

5. **Click:** "Create"

6. **COPY THE TOKEN NOW** - you won't see it again!

7. **Paste** this token when prompted in step 6 above

---

### Start the agent:

1. **Run as a service (recommended):**
   ```cmd
   run.cmd
   ```

2. **You should see:**
   ```
   Listening for Jobs
   ```

**Agent is running!**

---

## Step C.4: Update Pipeline to Use Self-Hosted Agent

Time: 5 minutes
Where: Azure DevOps

### Edit your pipeline YAML:

1. **Go to:** Pipelines → Your pipeline → Edit

2. **Change the pool section:**

   **FROM:**
   ```yaml
   pool:
     vmImage: 'ubuntu-latest'
   ```

   **TO:**
   ```yaml
   pool: 'matasma-agents'
   ```

3. **Save** the pipeline

4. **Run** the pipeline

5. **Your laptop will run the build!**

**Self-hosted agent configured!**

---

# Quick Reference: Which Method to Use?

| Situation | Recommended Method |
|-----------|-------------------|
| Need to deploy TODAY, no setup | **Method A: Azure Cloud Shell** |
| Want automated future deployments | **Method B: GitHub Actions** |
| Want to keep using Azure DevOps | **Method C: Self-Hosted Agent** |
| Don't want to install anything | **Method A: Azure Cloud Shell** |
| Have a powerful laptop | **Method C: Self-Hosted Agent** |

---

# Troubleshooting

## Azure Cloud Shell Issues

### "You have no storage mounted"
- Click "Create storage" and wait
- If it fails, try a different region

### "docker: command not found"
- Make sure you selected "Bash" not "PowerShell"
- Click the dropdown and switch to Bash

### Git clone fails with authentication error
- Use a Personal Access Token instead of password
- Create token at: GitHub → Settings → Developer settings → Personal access tokens

---

## GitHub Actions Issues

### "Login failed" error
- Double-check secrets are spelled correctly
- Make sure there are no extra spaces in the password

### Build takes too long
- GitHub Actions has 6-hour timeout
- Consider optimizing Dockerfile

---

## Self-Hosted Agent Issues

### Agent not connecting
- Check your PAT hasn't expired
- Make sure firewall allows outbound HTTPS

### Agent offline in Azure DevOps
- Run `run.cmd` again in the agent folder
- Check if another process is using port

---

# Summary

You now have THREE ways to deploy without waiting for Azure DevOps parallelism:

1. **Azure Cloud Shell** - Use browser-based Docker (easiest)
2. **GitHub Actions** - Free automated builds
3. **Self-Hosted Agent** - Use your own computer

**Recommended:** Start with **Method A (Azure Cloud Shell)** for your first deployment, then set up **Method B (GitHub Actions)** for automated future deployments.

## 📋 Table of Contents

- [1. Set Up & Configure Your GCP Project](#-1-set-up--configure-your-gcp-project)
- [2. Compute Engine VM Commands](#-2-compute-engine-vm-commands)
- [3. Listing Compute Engine Instances](#-3-listing-compute-engine-instances)
- [4. Understanding gcloud Help Output](#-4-understanding-gcloud-help-output)
- [5. Creating IAM Custom Roles](#-5-creating-iam-custom-roles)
- [6. Common Errors & Fixes](#-6-common-errors--fixes)
- [7. Best Practices](#-7-best-practices)

---

## 🚀 1. Set Up & Configure Your GCP Project

> Whether you're using a **Local Machine** or **Cloud Shell**, the first step is always to configure your project.

### 💻 Option A: From Local Machine (Windows/Mac)

Install [Google Cloud SDK](https://cloud.google.com/sdk/docs/install), then authenticate:

```bash
# Initialize gcloud and set up configuration
gcloud init

# Authenticate with your Google account
gcloud auth login
```

### ☁️ Option B: From Cloud Shell (Recommended)

Cloud Shell comes pre-configured with:
- ✅ Pre-installed `gcloud`, `kubectl`, `terraform`, `python`
- ✅ Permanent **5 GB** home directory at `/home/<username>`
- ✅ No installation required

### ⚙️ Project Configuration Commands

```bash
# Set your default project
gcloud config set project PROJECT_ID

# Verify the active project
gcloud config get-value project

# List all available projects
gcloud projects list
```

---

## 🖥️ 2. Compute Engine VM Commands

> Convert common **UI actions** into powerful **gcloud commands**.

### 🟢 A) Create a VM Instance

**UI Equivalent:** `Compute Engine → VM Instances → Create Instance`

```bash
gcloud compute instances create demo-vm \
  --project=flipcart10-nonprod \
  --zone=us-central1-a \
  --machine-type=e2-medium \
  --image-family=debian-12 \
  --image-project=debian-cloud \
  --boot-disk-size=20GB \
  --boot-disk-type=pd-balanced
```

<details>
<summary>📖 <b>What this command does</b></summary>

| Parameter | Description |
|-----------|-------------|
| `demo-vm` | Name of the VM instance |
| `--zone` | Deployment zone (`us-central1-a`) |
| `--machine-type` | VM size (`e2-medium`) |
| `--image-family` | Operating system (Debian 12) |
| `--boot-disk-size` | Disk size (20GB) |
| `--boot-disk-type` | Disk type (Balanced SSD) |

</details>

---

### 🟠 B) Stop a VM Instance

**UI Equivalent:** `VM Instances → Select VM → STOP`

```bash
gcloud compute instances stop demo-vm \
  --project=flipcart10-nonprod \
  --zone=us-central1-a
```

> 💡 **Tip:** Stopped VMs don't incur compute charges, only disk storage costs.

---

### 🔵 C) Start a VM Instance

**UI Equivalent:** `VM Instances → Select VM → START`

```bash
gcloud compute instances start demo-vm \
  --project=flipcart10-nonprod \
  --zone=us-central1-a
```

---

### 🟣 D) Change Machine Type

**UI Equivalent:** `Edit VM → Machine Configuration → Change machine type`

> ⚠️ **Important:** VM must be **stopped** before changing machine type!

```bash
# Step 1: Stop the VM
gcloud compute instances stop demo-vm \
  --project=flipcart10-nonprod \
  --zone=us-central1-a

# Step 2: Change machine type
gcloud compute instances set-machine-type demo-vm \
  --project=flipcart10-nonprod \
  --zone=us-central1-a \
  --machine-type=n1-standard-1

# Step 3: Start the VM again
gcloud compute instances start demo-vm \
  --project=flipcart10-nonprod \
  --zone=us-central1-a
```

---

### 🔴 E) Delete a VM Instance

**UI Equivalent:** `VM Instances → Select VM → DELETE`

```bash
gcloud compute instances delete demo-vm \
  --project=flipcart10-nonprod \
  --zone=us-central1-a \
  --quiet
```

> 💡 The `--quiet` flag skips the confirmation prompt.

---

## 📊 3. Listing Compute Engine Instances

```bash
# List all instances across all zones
gcloud compute instances list

# Filter instances by region
gcloud compute instances list --filter="zone:us-central1*"

# List with specific columns
gcloud compute instances list --format="table(name,zone,status,machineType)"
```

---

## 📚 4. Understanding gcloud Help Output

When you search for gcloud commands, you'll see help output like this:

```
gcloud compute instances list [NAME ...]
   [--regexp=REGEXP]
   [--zones=ZONE,...]
   [--filter=EXPRESSION]
   [--limit=LIMIT]
   [--sort-by=FIELD]
```

| Symbol | Meaning |
|--------|---------|
| `[NAME ...]` | Optional positional arguments |
| `[--flag=VALUE]` | Optional flags with values |
| `--filter` | Filter results |
| `--limit` | Limit number of results |

```bash
# Get help for any command
gcloud compute instances --help
gcloud compute instances create --help
```

---


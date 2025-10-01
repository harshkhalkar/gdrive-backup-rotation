# Automated Backup and Rotation Script with Google Drive Integration

# Overview

A complete automated system for handling backups of server-hosted code and projects.

Key features:

- Creates timestamped zip archives of your project
- Uploads backups to Google Drive using rclone
- Implements a rotational backup strategy (daily, weekly, monthly)
- Sends optional cURL POST requests to notify on successful backup
- Logs all operations for auditing and troubleshooting

# Install Necessary Packages

```bash
sudo apt update
sudo apt install -y zip unzip rclone jq curl
```

```bash
curl https://rclone.org/install.sh | sudo bash
```

# Configure rclone

1. `rclone config`
2. Choose n for new remote & name it. (gdrive).
3. Select google drive as the storage type. 
4. Scope, Full access (default), Read-only or Access to files created by rclone only.
5. Advance Config & Auto-Config choose no, Auto-Config, No when not on a local machine.
    1. Then it will provide a token with command, `rclone authorize "drive" "eyJzY29wZSI6IZlIn0"`
    2. Install rclone locally and authorize it. (Open PowerShell & Run following commands)
        1. `Invoke-WebRequest -Uri https://downloads.rclone.org/rclone-current-windows-amd64.zip -OutFile rclone.zip`
        2. `Expand-Archive .\rclone.zip -DestinationPath .\rclone`
        3. `cd .\rclone\rclone-*-windows-amd64\`
        4. `rclone authorize "drive" "eyJzY29wZSI6IZlIn0"` (This will open a browser, then grant the access afterward it will prompt back a string(token) copy and paste it on server)
6. Test the remote.

```bash
rclone ls gdrive:
rclone mkdir gdrive:Backups
rclone ls gdrive:Backups
OR
echo "test" > test.txt
rclone copy test.txt gdrive:Backups           [Make sure foldor exist on drive(Backups)]
rclone ls gdrive:Backups
```

# Cronjob

- `crontab -e`
- `15 2 * * * /home/ubuntu/backup_project.sh >> /home/ubuntu/backups/demo/backup.log 2>&1`

# ShellScript

```bash
#!/usr/bin/env bash
set -euo pipefail

# -----------------------------
# CONFIGURATION (edit as needed)
# -----------------------------
PROJECT_NAME="Demo"                 # Name used in filenames and folders
PROJECT_DIR="/home/ubuntu/test"    # Directory to backup (absolute)
BACKUP_ROOT="${HOME}/backups"                  # local root for backups
RCLONE_REMOTE="gdrive:Backups"                 # rclone remote:path (example)
WEBHOOK_URL="https://webhook.site/31b795e-722-4a67-5621105ad"  # webhook to POST on success
LOG_FILE="${BACKUP_ROOT}/${PROJECT_NAME}/backup.log"
KEEP_DAILY=7
KEEP_WEEKLY=4
KEEP_MONTHLY=3
# Temporary working dir for backup creation
TMP_DIR="/tmp/backup-${PROJECT_NAME}"
# Allow overriding behaviours
NOTIFY=true

# -----------------------------
# Parse args
# -----------------------------
while [[ $# -gt 0 ]]; do
  case "$1" in
    --no-notify) NOTIFY=false; shift ;;
    --project-dir) PROJECT_DIR="$2"; shift 2 ;;
    --project-name) PROJECT_NAME="$2"; shift 2 ;;
    --rclone-remote) RCLONE_REMOTE="$2"; shift 2 ;;
    --help) echo "Usage: $0 [--no-notify] [--project-dir PATH] [--project-name NAME] [--rclone-remote REMOTE:PATH]"; exit 0 ;;
    *) echo "Unknown arg: $1"; exit 1 ;;
  esac
done

# Derived vars (update after possible arg changes)
TIMESTAMP="$(date +%Y%m%d_%H%M%S)"
YYYY="$(date +%Y)"
MM="$(date +%m)"
DD="$(date +%d)"
DAY_OF_WEEK="$(date +%u)"   # 1..7 (Mon..Sun)
DAY_OF_MONTH="$(date +%d)"
DATE_DIR="${BACKUP_ROOT}/${PROJECT_NAME}/${YYYY}/${MM}/${DD}"
ARCHIVE_NAME="${PROJECT_NAME}_${TIMESTAMP}.zip"
ARCHIVE_PATH="${DATE_DIR}/${ARCHIVE_NAME}"

mkdir -p "${DATE_DIR}"
mkdir -p "${TMP_DIR}"

# Ensure log file exists
mkdir -p "$(dirname "${LOG_FILE}")"
touch "${LOG_FILE}"

log() {
  echo "[$(date '+%Y-%m-%d %H:%M:%S')] $*" | tee -a "${LOG_FILE}"
}

cleanup_tmp() {
  rm -rf "${TMP_DIR}"
}
trap cleanup_tmp EXIT

log "=== Starting backup for ${PROJECT_NAME} ==="
log "Project dir: ${PROJECT_DIR}"
log "Local backup path: ${ARCHIVE_PATH}"

# 1) Create zip archive (exclude common unwanted files; adjust patterns)
log "Creating zip archive..."
if [[ ! -d "${PROJECT_DIR}" ]]; then
  log "ERROR: Project dir does not exist: ${PROJECT_DIR}"
  exit 2
fi

# change to project parent to preserve folder structure inside zip (optional)
pushd "${PROJECT_DIR}" >/dev/null
# Create zip; -r recursively; -x to exclude .git and node_modules etc — change as needed
zip -r "${ARCHIVE_PATH}" . -x "*/.git/*" "*/node_modules/*" "*/venv/*" "*/__pycache__/*" >/dev/null
popd >/dev/null

if [[ ! -f "${ARCHIVE_PATH}" ]]; then
  log "ERROR: Archive failed to create."
  exit 3
fi
log "Archive created: ${ARCHIVE_PATH}"

# 2) Marking as daily / weekly / monthly copies for rotation management
DAILY_DIR="${BACKUP_ROOT}/${PROJECT_NAME}/rotation/daily"
WEEKLY_DIR="${BACKUP_ROOT}/${PROJECT_NAME}/rotation/weekly"
MONTHLY_DIR="${BACKUP_ROOT}/${PROJECT_NAME}/rotation/monthly"
mkdir -p "${DAILY_DIR}" "${WEEKLY_DIR}" "${MONTHLY_DIR}"

# Copy (or hardlink if same filesystem) to rotation dirs
# We'll attempt a hardlink (saves space) and fallback to cp if fails.
link_or_copy() {
  src="$1"; dst="$2"
  if ln "$src" "$dst" 2>/dev/null; then
    return 0
  else
    cp "$src" "$dst"
  fi
}

# Daily: always keep a copy in daily
DAILY_COPY="${DAILY_DIR}/${ARCHIVE_NAME}"
log "Adding to daily rotation: ${DAILY_COPY}"
link_or_copy "${ARCHIVE_PATH}" "${DAILY_COPY}"

# Weekly: if today is Sunday (7) then also add to weekly
# Note: date +%u returns 7 for Sunday
if [[ "${DAY_OF_WEEK}" == "7" ]]; then
  WEEKLY_COPY="${WEEKLY_DIR}/${ARCHIVE_NAME}"
  log "Today is Sunday — adding to weekly rotation: ${WEEKLY_COPY}"
  link_or_copy "${ARCHIVE_PATH}" "${WEEKLY_COPY}"
fi

# Monthly: if today is first day of month then also add to monthly
if [[ "${DAY_OF_MONTH}" == "01" || "${DAY_OF_MONTH}" == "1" ]]; then
  MONTHLY_COPY="${MONTHLY_DIR}/${ARCHIVE_NAME}"
  log "Today is first of month — adding to monthly rotation: ${MONTHLY_COPY}"
  link_or_copy "${ARCHIVE_PATH}" "${MONTHLY_COPY}"
fi

# 3) Upload to Google Drive via rclone
log "Uploading to Google Drive via rclone: ${RCLONE_REMOTE} ..."
if ! command -v rclone >/dev/null 2>&1; then
  log "ERROR: rclone not found. Please install and configure rclone first."
  exit 4
fi

# Use rclone copy (non-destructive): keep local copy, push to remote
if rclone copy --progress "${ARCHIVE_PATH}" "${RCLONE_REMOTE}" >/dev/null 2>&1; then
  UPLOAD_STATUS="success"
  log "Upload succeeded to ${RCLONE_REMOTE}"
else
  UPLOAD_STATUS="failed"
  log "ERROR: rclone upload failed for ${ARCHIVE_PATH} -> ${RCLONE_REMOTE}"
fi

# 4) Rotation / pruning functions
prune_dir_keep_latest_n() {
  dir="$1"
  keep="$2"
  # find files (regular files), sort by mtime desc, skip first $keep, delete rest
  files=( $(ls -1t "${dir}" 2>/dev/null || true) )
  if [[ ${#files[@]} -le ${keep} ]]; then
    echo "0"
    return 0
  fi
  to_delete=( "${files[@]:${keep}}" )
  count=0
  for f in "${to_delete[@]}"; do
    rm -f "${dir}/${f}" && ((count++))
  done
  echo "${count}"
}

# Prune daily
log "Pruning daily backups, keeping last ${KEEP_DAILY}..."
deleted_daily=$(prune_dir_keep_latest_n "${DAILY_DIR}" "${KEEP_DAILY}")
log "Deleted ${deleted_daily} old daily backups."

# Prune weekly
log "Pruning weekly backups, keeping last ${KEEP_WEEKLY}..."
deleted_weekly=$(prune_dir_keep_latest_n "${WEEKLY_DIR}" "${KEEP_WEEKLY}")
log "Deleted ${deleted_weekly} old weekly backups."

# Prune monthly
log "Pruning monthly backups, keeping last ${KEEP_MONTHLY}..."
deleted_monthly=$(prune_dir_keep_latest_n "${MONTHLY_DIR}" "${KEEP_MONTHLY}")
log "Deleted ${deleted_monthly} old monthly backups."

# Optional: Also remove empty YYYY/MM/DD directories older than X days (extra cleanup)
# (e.g., remove local date folders older than 365 days)
find "${BACKUP_ROOT}/${PROJECT_NAME}" -type d -empty -mtime +365 -print -delete 2>/dev/null || true

# 5) Notification via curl (only if upload succeeded)
if [[ "${UPLOAD_STATUS}" == "success" && "${NOTIFY}" == true ]]; then
  if [[ -n "${WEBHOOK_URL}" ]]; then
    payload=$(jq -n \
      --arg project "${PROJECT_NAME}" \
      --arg date "${TIMESTAMP}" \
      --arg file "${ARCHIVE_NAME}" \
      '{project: $project, date: $date, file: $file, status: "BackupSuccessful"}')
    # send POST
    if curl -s -X POST -H "Content-Type: application/json" -d "${payload}" "${WEBHOOK_URL}"; then
      log "Notification sent to webhook."
    else
      log "WARNING: Failed to send notification to webhook."
    fi
  else
    log "Webhook URL is empty; skipping notification."
  fi
else
  if [[ "${NOTIFY}" == false ]]; then
    log "Notification disabled by --no-notify."
  else
    log "Upload status not successful; skipping notification."
  fi
fi

log "=== Backup finished: ${ARCHIVE_PATH} ==="
exit 0
```

# **Retention Settings**

```bash
DAILY_RETENTION=7      # Keep last 7 daily backups
WEEKLY_RETENTION=4     # Keep last 4 weekly backups (Sundays)
MONTHLY_RETENTION=3    # Keep last 3 monthly backups
```

# **Webhook Notification**

**Example JSON payload**

```json
{
  "project": "YourProjectName",
  "date": "2025-09-30 02:15:00",
  "status": "BackupSuccessful"
}
```

# **Sample cURL in script**

```bash
curl -s -X POST -H "Content-Type: application/json" \
    -d "{\"project\":\"$PROJECT_NAME\",\"date\":\"$(date '+%Y-%m-%d %H:%M:%S')\",\"status\":\"BackupSuccessful\"}" \
    https://webhook.site/your-unique-url
```

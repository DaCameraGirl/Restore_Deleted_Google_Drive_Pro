# Restore Deleted Google Drive Pro

A Python command-line utility for reviewing and restoring trashed files in a
Google Drive account. It can list the files that would be restored, filter by
filename substring, and restore matching files by clearing their trashed
status.

**Status:** Public, non-archived repository. The Python CLI implementation is
present, but it was not run as part of this documentation review. A Next.js
web-app source tree is also present and is incomplete in the checked revision:
`web/app/page.tsx` imports `web/components/TrashDashboard`, which is not present
in the repository. The web app is therefore not presented as a completed,
verified product.

## Features

- Authenticate to Google Drive through a local OAuth desktop flow.
- Paginate through trashed Drive files, including shared-drive items.
- Preview matching files with `--dry-run`.
- Filter candidate files by a case-insensitive filename substring.
- Restore matching files through the Google Drive API.
- Run the Python CLI directly or use the included PowerShell wrapper.

The CLI operates on the authenticated account's Drive trash. A non-dry-run
invocation changes the trashed status of matching files; review the preview
before choosing to restore.

## Technology and architecture

- **Python CLI:** `restore_drive_trash.py` uses the Google Drive API v3 and
  Google OAuth libraries.
- **PowerShell wrapper:** `restore.ps1` checks for Python, installs the
  requirements when its local marker is absent, and forwards dry-run/filter
  options to the Python script.
- **Web app source:** `web/` contains a Next.js 14 and React 18 application
  scaffold with Auth.js Google sign-in and Drive list/restore API routes. The
  dashboard component imported by the page is absent in this repository
  revision, so web-app setup and functionality are not documented as ready to
  use.

## Requirements and setup

The documented CLI requires Python, a Google Cloud project with the Google
Drive API enabled, and an OAuth client ID for a desktop application.

1. Clone the repository and enter its directory:

   ```powershell
   git clone https://github.com/DaCameraGirl/Restore_Deleted_Google_Drive_Pro.git
   cd Restore_Deleted_Google_Drive_Pro
   ```

2. Install the Python packages listed in
   [`requirements.txt`](requirements.txt):

   ```powershell
   python -m pip install -r requirements.txt
   ```

3. Create a desktop OAuth client in the
   [Google Cloud credentials page](https://console.cloud.google.com/apis/credentials),
   download its JSON file, and save it as `credentials.json` in the repository
   root. Enable the Google Drive API for the project if needed.

On first use, the CLI opens a browser for authorization and saves the returned
token in `token.json`. Both credential files are listed in `.gitignore`; keep
them private and do not commit them.

## Usage

Preview all trashed files before restoring:

```powershell
python restore_drive_trash.py --dry-run
```

Preview only names containing a substring:

```powershell
python restore_drive_trash.py --dry-run --filter ".pdf"
```

After reviewing the preview, restore all matching trashed files:

```powershell
python restore_drive_trash.py
```

The filter is optional and case-insensitive. The included PowerShell wrapper
also accepts `-DryRun` and `-Filter`; it installs the requirements when its
`.deps_installed` marker does not exist:

```powershell
.\restore.ps1 -DryRun -Filter ".pdf"
```

The CLI requests the broad Google Drive OAuth scope
`https://www.googleapis.com/auth/drive`, not a trash-only permission. Review
the requested access and run only code you trust. Dry-run still requires
authorization and reads the trash listing; it does not restore files.

## Screenshots and deployment

No screenshots or verified live application URL are present in the repository
evidence reviewed. The checked web-app source is incomplete and no deployment
is documented, so this README does not present a live web product.

## Verification and limitations

- No application execution, dependency installation, build, or regression
  testing was performed for this documentation review.
- The web page imports a dashboard component that is absent from the checked
  repository tree; web-app completeness and runtime behavior are unverified.
- Restoring files changes Google Drive state. The CLI has a preview mode, but
  the owner should review the listed names before running without `--dry-run`.
- Credentials and tokens are created locally. Their protection depends on the
  user's machine and account security.
- No test results or supported Python-version range are documented here.

## License

No `LICENSE` file is present in the checked repository tree. The previous
README described the project as MIT-licensed, but that claim could not be
verified; do not assume the repository grants an open-source license.

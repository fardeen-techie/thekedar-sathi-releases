# Thekedar Sathi — APK Releases

Public APK downloads for the Thekedar Sathi Android app (WhatsApp / sideload distribution).

**Do not put source code or secrets here.** Only release notes and APK files attached to GitHub Releases.

## Publish a new version

1. Build APK in the main project (`npm run build:apk`).
2. On GitHub: **Releases → Draft a new release**.
3. **Choose a tag:** e.g. `v1.1` (create new tag).
4. **Release title:** e.g. `Thekedar Sathi v1.1`
5. **Attach** the `.apk` file.
6. Click **Publish release**.
7. Right-click the APK on the release page → **Copy link address**.
8. In Supabase SQL Editor, insert into `app_releases`:

```sql
insert into public.app_releases (
  platform, version_code, version_name, apk_url, release_notes, force_update
) values (
  'android',
  2,
  '1.1',
  'https://github.com/YOUR_GITHUB_USER/thekedar-sathi-releases/releases/download/v1.1/thekedar-sathi.apk',
  'Describe what changed.',
  false
);
```

`version_code` must match `android/app/build.gradle` in the main project.

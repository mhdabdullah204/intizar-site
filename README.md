# QuranUnlocker website

The public pages of the QuranUnlocker app, served by Vercel:

- `/privacy` the privacy policy
- `/terms` the terms of use
- `/delete-account` how to delete an account (Google Play asks for this page)
- `/app-version.json` read by the app when it opens. `minimum` is the oldest version still allowed to run:
  raise it to make everyone on an older version update before they can go on. `latest` is the newest version in the store.

Plain HTML and one stylesheet. To change a page, edit its file and push; Vercel publishes it.

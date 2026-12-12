# Firebase setup

1. **Create a project.** Go to https://console.firebase.google.com → *Add project*. Analytics is optional.
2. **Register a web app.** *Project overview* → the `</>` icon → name it → *Register app*. Copy the `firebaseConfig` values into `js/firebase-config.js`.
3. **Enable sign-in.** *Build → Authentication → Get started → Sign-in method*. Turn on **Email/Password** and **Google** (choose a support email for Google).
4. **Create Storage.** *Build → Storage → Get started*, pick a location close to your users. Firebase may ask you to upgrade to the pay-as-you-go (Blaze) plan to create a bucket. It still has a free monthly quota, so set a budget alert in Google Cloud billing.
5. **Publish the security rules.** *Storage → Rules*, paste the contents of `storage.rules`, then *Publish*. Or with the CLI:
   ```bash
   npm i -g firebase-tools
   firebase login
   firebase use --add        # choose your project
   firebase deploy --only storage
   ```
6. **Authorize your domains.** *Authentication → Settings → Authorized domains*. `localhost` is there already. After deploying, add your Netlify domain (for example `your-site.netlify.app`) so Google sign-in works.

## Troubleshooting
- `auth/unauthorized-domain`: add the domain in step 6.
- `storage/unauthorized`: the rules are not published, or you are signed out.
- Uploads work but links fail to load: check that the bucket name in your config matches the one shown in the Storage page.

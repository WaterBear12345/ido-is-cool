# Slide Check-in

Students press "I'm finished" on their phone or laptop. The teacher's screen shows how
many are done, who is still working, and a green "Everyone's finished" banner (with an
optional chime). "Next slide · reset all" clears everyone's button for the next slide.

Nobody needs an account. Students open the page, type the class code and their name.

Live URL once Pages is on: `https://waterbear12345.github.io/ido-is-cool/checkin/`

## Files

- `index.html` — the whole page
- `firebase-config.js` — your Firebase project's settings (you fill this in once)
- `database.rules.json` — security rules to paste into Firebase

## One-time setup (about 10 minutes, free)

The page needs somewhere online to share the button presses. It uses Firebase's free
"Spark" plan, which is far more than one class needs.

1. Go to <https://console.firebase.google.com>, sign in with a Google account and click
   **Create a project**. Any name works. You can turn Google Analytics off.
2. **Turn on anonymous sign-in.** In the left menu: Build → **Authentication** → Get
   started → Sign-in method → **Anonymous** → Enable → Save. This gives each browser
   an invisible ID so students can only change their own button.
3. **Create the database.** Build → **Realtime Database** → Create database. Pick a
   location near you, choose **Start in locked mode**, and finish.
4. **Paste the rules.** In Realtime Database, open the **Rules** tab, replace everything
   with the contents of `database.rules.json`, and click **Publish**.
5. **Get your settings.** Click the gear next to "Project overview" → Project settings →
   scroll to "Your apps" → click the **</>** (web) icon → give it any nickname → Register.
   You'll see a `firebaseConfig = { ... }` block.
6. Copy those values into `firebase-config.js`, replacing the placeholders. Make sure
   `databaseURL` is there. If it's missing from the block, copy the URL shown at the top
   of the Realtime Database page.
7. **Allow your website.** Authentication → Settings → **Authorized domains** → Add
   domain → `waterbear12345.github.io`.
8. Commit, merge into `main`, and make sure GitHub Pages is on (see the main README).

The values in `firebase-config.js` are not passwords. Every Firebase website sends them
to the browser. The rules in step 4 are what stop students from resetting the class or
changing someone else's button.

## Using it in class

- **Teacher:** open the page, press **Start a class**, and put it on the projector. It
  shows a 5-letter code and a QR code. The same browser goes back to the class if the
  page is reloaded.
- **Students:** scan the QR code, or go to the address and type the code and their name.
  Keep the page open during the lesson. Closing it removes them from the teacher's list.
- **Teacher, after each slide:** press **Next slide · reset all**.

## What the rules allow

- Anyone signed in (every visitor gets an anonymous ID) can read a class if they know
  its code. Nobody can list all classes.
- Only the browser that started a class can move it to the next slide.
- Each student can only write their own entry. The teacher can remove entries.

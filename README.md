# Five Dooms

An online comic-style team card game for 2 to 12 players. Three original teams, Doom Legion, Vanguard and Nova Crew, play cards to place poker chips on matching squares of a 10 by 10 board and race to make lines of five. It's a static site that runs on GitHub Pages and uses Firebase Firestore to keep every player's screen in sync.

## Setup (about 10 minutes, one time)

### 1. Create the Firebase project
1. Go to https://console.firebase.google.com and click **Create a project**. Google Analytics is not needed.
2. Open **Build > Authentication > Get started**. On the **Sign-in method** tab, enable **Anonymous**.
3. Open **Build > Firestore Database > Create database**. Choose a location and start in **production mode**.
4. In Firestore, open the **Rules** tab. Replace everything with the contents of `firestore.rules` from this repo and click **Publish**.
5. Open **Project settings** (gear icon) > **General** > **Your apps**. Click the web icon `</>`, register an app (no hosting needed), and copy the `firebaseConfig` values.
6. Paste those values into `firebase-config.js`.

### 2. Publish on GitHub Pages
1. The repository is https://github.com/ramesh06190/Sequence
2. Push this folder:
   ```
   git remote add origin https://github.com/ramesh06190/Sequence.git
   git push -u origin main
   ```
3. On GitHub, open the repo's **Settings > Pages**. Under **Build and deployment**, choose **Deploy from a branch**, branch `main`, folder `/ (root)`, then click **Save**.
4. After a minute the site is live at `https://ramesh06190.github.io/Sequence/`.

### 3. Allow your Pages domain in Firebase
In Firebase, open **Authentication > Settings > Authorized domains** and add `ramesh06190.github.io`. Without this step, sign-in fails on the live site.

## Playing
1. One person opens the site, enters a name and clicks **Create room**.
2. Everyone else opens the same site and joins with the 4 character room code.
3. Pick teams, choose how many lines it takes to win, and deal.

Rules are under **How to play** on the home screen.

## Testing locally
ES modules don't load from `file://`, so serve the folder:
```
npx serve .
```
Then open the address it prints. `localhost` is already an authorized domain in Firebase.

## Notes
- Players sign in anonymously, so nobody needs an account.
- Everyone's hand is stored in the shared room document, so someone could read other hands with browser developer tools. It's built for friendly games and can't stop cheating.
- The Firebase free tier (Spark plan) is far more than a team needs.

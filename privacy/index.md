---
title: "SYNC - Privacy Policy"
---

# SYNC — Privacy Policy

Last updated: 5 December 2026

SYNC ("the game", Android package `com.levver.sync`) is made by Lev Albrant ("we",
"us"). This page explains what the game stores about you, why, and how to delete it.

**Short version:** we store what the game needs to run accounts, matches, ratings,
purchases and the leaderboard. The game shows banner ads from Google AdMob unless you
buy Remove ads. We never sell your data.

## 1. What we store

### Your account
- **Email and password.** Handled by Firebase Authentication; we never see your
  password. Firebase also sends your verification and password-reset emails, and stores
  whether your email is verified. Online play needs a verified email.
- **Sign in with Google (optional).** Instead of a password, you can sign in with your
  Google account. Google then gives Firebase your email address, your Google account ID
  and whether Google has verified the email; that counts as a verified email here.
  Google also sends your Google name and profile photo, which Firebase keeps in the
  sign-in record; the game never uses or shows them. Your username stays your own
  choice. If your Google account has the same email as an existing SYNC account, it
  signs in to that account.
- **Username.** The name other players see. You choose it, or you get a random one like
  `PLAYER-7KQ2`. It is never taken from your email.
- **Rating and stats.** Your rating (with its deviation and volatility), matches played
  and won, and the other numbers on your profile.
- **Match history.** Your last 20 matches (online and practice): the result, score,
  opponent, mode and time, shown on your profile.

### When you play online
- **Match records.** Both players' IDs and usernames, every card bid, the prize order,
  round and game scores, clock times, the result, rating changes and timestamps.
- **Presence.** During a match, whether you're connected and when you were last seen.
  It decides disconnects.
- **Current match.** A pointer to the match you're in, so you can rejoin after the app
  closes.
- **Matchmaking entry.** While you search: your ID, username, rating and when you
  joined. It is deleted when you're matched, cancel, or stop responding.

### Purchases
You buy through **Google Play**. Google handles the payment; we never see your card or
payment details. For each purchase we store the product (for example the CIRCUIT card
skin or Remove ads), the Google Play order ID, the time, and the purchase token, which we
check with Google Play. We store this against your account, so your purchases follow you
to a new device when you sign in.

### Ads
Unless you've bought Remove ads, the game shows banner ads on menus and between games.
Never during a match, in the tutorial, on the sign-in screens or in account deletion. The ads come from **Google AdMob**, whose software in the app
collects and shares with Google, per Google's own disclosure:
- your device's **advertising ID** and app set ID;
- your **IP address**, which can be used to estimate your general location;
- how you interact with ads and the app (for example app launches and taps);
- diagnostics such as crash logs and app performance.

On Android versions that support it, the SDK can also use Android's **Privacy Sandbox**
ad features: **Topics** (broad interest topics your device works out from app use) and
**attribution reporting** (whether an ad led to an install or action).

Google uses this to show ads, measure them, and prevent fraud. In the EEA, the UK and
Switzerland, the game asks for your consent first, with Google's consent form, and the
ads are personalised only if you agree. See §7 for how to change your choice.

Ads are shown only while you're signed in. Practice while signed out shows no ads. Once
you own Remove ads, the game makes no ad requests at all.

### Technical data
Google's servers process your **IP address** and connection details to deliver the
service and protect it from abuse. Server logs may also record your player ID. They are
kept for 30 days.

### On your device only
Your sign-in token and email, so you stay signed in (deleted when you sign out), your
sound settings, your practice level and your card skin choice.

### What we don't collect
No contacts, photos, microphone, precise location or browsing data. We add no analytics
or crash reporting of our own; the only such data is what AdMob collects (above).

## 2. Why

| data | used for |
|---|---|
| email, password, Google account ID | signing you in; verification and password-reset emails |
| username | showing who you're playing; the leaderboard |
| rating, stats, match history | matchmaking by skill; the leaderboard; your profile |
| match records | deciding results fairly on the server; ratings; investigating cheating |
| presence, current match | disconnect rules; rejoining a match |
| matchmaking entry | finding you an opponent |
| purchase records | giving you what you bought; restoring it on a new device; refunds and fraud |
| ad data (AdMob) | showing and measuring ads; ad fraud prevention |
| IP address, logs | running the service; security |

Legal basis (where GDPR applies): running the game and selling you what you buy
(contract); our legitimate interest in fair play, security and non-personalised ads;
and your **consent** for personalised ads.

## 3. Who can see it

- **Your opponents** see your username, rating and moves in the matches you play with
  them.
- **Signed-in players** can see the username, rating and match stats of every player who
  has played a rated match, and that player's recent **rated** matches (result, score,
  opponent's username, time) on their profile. Friend and practice matches are visible
  only to you. The leaderboard shows the top 10.
- **Google (Firebase)** stores and processes the game data for us as our service
  provider. The database and server code run in Google's `europe-west1` region
  (Belgium); sign-in data is handled by Google globally, including in the United States.
- **Google** knows you use your Google account to sign in to SYNC, if you do. You can
  remove that at https://myaccount.google.com under your third-party connections.
- **Google Play** processes your payments under its own terms.
- **Google (AdMob)** receives the ad data in §1 and uses it under its own privacy policy:
  https://policies.google.com/technologies/partner-sites
- **Nobody else.** We don't sell or rent your data. We disclose data only if the law
  requires it.

## 4. The SYNC web game

The SYNC web game is a separate service with its own accounts and data. Deleting your
account in the app doesn't delete your web-game account. To delete that, email
levalbrant@gmail.com with the subject "Delete my SYNC web game account". We complete it
within 30 days.

## 5. How long we keep it

- **Account, stats, purchases and match records:** until you delete your account.
- **Matchmaking entries:** until you're matched or cancel.
- **Server logs:** 30 days, then deleted by Google.
- **Ad data:** kept by Google under its own policy.

## 6. Deleting your data

- **In the app:** Settings → Account → **Delete account**. It works when you're not in a
  live match, and takes effect at once.
- **Without the app:** follow
  https://levver.github.io/goofspiel-legal/delete-account/ or email
  levalbrant@gmail.com from your account's address. We complete it within 30 days.

**What is deleted:** your sign-in (including the link to your Google account), username, rating, stats, match history, leaderboard entry,
purchase records, current match and matchmaking entry, and any waiting private game you created.

**Purchases end with your account.** Deleting your account removes what you bought.
Google Play keeps its own record of the payment.

**What stays:** in matches you played, your ID and username are replaced with "deleted".
Your opponent keeps the result, so their history and rating stay correct, but nothing
links it to you. When both players have deleted their accounts, the match is removed.

## 7. Your choices about ads

- **Settings → AD PRIVACY** opens Google's consent form again, where it applies, so you
  can change your choice at any time.
- **Android settings → Google → Ads** (or **Privacy → Ads**) lets you reset or delete your
  advertising ID.
- **Android settings → Privacy → Ads → Ad privacy** (on devices with the Privacy Sandbox)
  lets you turn off ad topics and ad measurement.
- **Remove ads** in the store turns ads off for your account for good.

## 8. Your rights

Depending on where you live, you can ask us to access, correct, export or delete your
data, or object to how we use it, and withdraw your consent at any time. Email
levalbrant@gmail.com. You can also complain to your local data protection authority.

## 9. Children

The game is for ages 13 and up. We don't knowingly collect data from children under 13.
If you think a child has given us an email address, contact us and we'll delete it.

## 10. Security

All traffic is encrypted (HTTPS/TLS), including AdMob's. Database rules let each player
read only their own account and the matches they play in. Results, bids, ratings and
purchases are decided or checked on the server, never only on your device.

## 11. Changes

When this policy changes, we update this page and its date.

## 12. Contact

Lev Albrant, levalbrant@gmail.com


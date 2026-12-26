# Close Reader

A live classroom annotation tool. Teachers paste any text into a shared room; students select words and passages to tag and annotate them in real time.

## How it works

Everyone goes to the same URL. The teacher signs in and picks a room code; students join with just the code and their name.

**Teacher** checks "I'm the teacher," enters a room code (e.g. `HIST101`), and signs in with an email and password. A new code becomes theirs, and only they can edit that room. They get a floating **Edit Reading** button to open the edit panel, paste text, configure tags, and publish. The reading appears instantly for everyone in the room.

Rooms made before teacher accounts keep working as they did: the teacher enters the room code and that room's password. They can link the room to an account if they want to, which replaces the password.

**Students** enter the room code and their name. Clicking a word, or dragging across several, opens the annotation sidebar where they can apply one or more tags and write an optional note. Annotations from all students appear live. On a phone or tablet, tap a word or drag sideways across the text.

**With a keyboard,** Tab to the reading and move between words with the arrow keys. Hold Shift with the arrows to select several words, press Enter to read or add notes, and press Escape to go back to the text.

## Features

- Any text — line breaks, stanzas and indents are kept, and every word is selectable. **Join broken lines** tidies text copied from a PDF
- 8 default tags: Confusing, Interesting, Important, Surprising, Question, Quotable, Agree, Disagree
- Teachers can toggle tags on/off and add custom ones before publishing
- Colored highlights show at a glance where the class is engaging
- Clicking a highlight lists every note that touches those words
- Students can edit or delete their own notes; teachers can delete any note
- Teachers can edit the text after publishing — notes move with the words they were written on. Notes on words that were removed are hidden from the reading but stay in the exports
- Teachers can export the room as JSON or as a PDF
- Works by keyboard, with labels for screen readers and readable color contrast
- No student accounts and no installs — runs entirely in the browser

## Stack

Single HTML file. Vanilla HTML/CSS/JS, no build step. Firebase Realtime Database for live sync, and Firebase Authentication for teacher accounts.

## Running locally

Open `index.html` directly in a browser or serve the folder with any static file server:

```bash
npx serve .
```

## Hosting

The site is hosted on Cloudflare, set up in `wrangler.jsonc`, and updates when `main` changes. The whole folder is published except what `.assetsignore` lists, so add any new file there that isn't part of the site.

## Firebase setup

> **Site already in use?** Follow [Updating a live site](#updating-a-live-site) instead. Pasting the rules below while an older version is live locks everyone out until the new version is.

The Firebase project is configured in `index.html`. In the [Firebase console](https://console.firebase.google.com):

1. **Authentication → Sign-in method:** enable **Email/Password** and **Anonymous**. Anonymous gives each student device an identity in the background, so that only it can change its notes.
2. **Realtime Database → Rules:** paste these rules.

```json
{
  "rules": {
    "rooms": {
      "$room": {
        "config": {
          "ownerUid": {
            ".read": true,
            ".write": "auth != null && auth.token.firebase.sign_in_provider !== 'anonymous' && !data.exists() && newData.val() === auth.uid && (!data.parent().exists() || (data.parent().child('teacherPassword').isString() && data.parent().child('access/' + auth.uid).val() === data.parent().child('teacherPassword').val()))"
          },
          "createdAt": {
            ".read": true,
            ".write": "auth != null && !data.exists() && newData.parent().child('ownerUid').val() === auth.uid",
            ".validate": "newData.isNumber()"
          },
          "teacherPassword": {
            ".write": "auth != null && !newData.exists() && newData.parent().child('ownerUid').val() === auth.uid"
          },
          "access": {
            ".write": "auth != null && !newData.exists() && newData.parent().child('ownerUid').val() === auth.uid",
            "$uid": {
              ".write": "auth != null && auth.uid === $uid && data.parent().parent().child('teacherPassword').isString() && newData.val() === data.parent().parent().child('teacherPassword').val()"
            }
          }
        },
        "content": {
          ".read": true,
          ".write": "auth != null && newData.exists() && (root.child('rooms/' + $room + '/config/ownerUid').val() === auth.uid || (root.child('rooms/' + $room + '/config/teacherPassword').isString() && root.child('rooms/' + $room + '/config/access/' + auth.uid).val() === root.child('rooms/' + $room + '/config/teacherPassword').val()))",
          "tags": {
            "$i": {
              "id": {
                ".validate": "newData.isString() && newData.val().matches(/^[a-z0-9_]+$/)"
              },
              "color": {
                ".validate": "newData.isString() && newData.val().matches(/^#[0-9A-Fa-f]{6}$/)"
              }
            }
          }
        },
        "annotations": {
          ".read": true,
          "$note": {
            "$student": {
              ".write": "(auth != null && (root.child('rooms/' + $room + '/config/ownerUid').val() === auth.uid || (root.child('rooms/' + $room + '/config/teacherPassword').isString() && root.child('rooms/' + $room + '/config/access/' + auth.uid).val() === root.child('rooms/' + $room + '/config/teacherPassword').val()))) || (!data.exists() && root.child('rooms/' + $room + '/content').exists() && (!newData.child('uid').exists() || (auth != null && newData.child('uid').val() === auth.uid))) || (auth != null && data.child('uid').val() === auth.uid && (!newData.exists() || newData.child('uid').val() === auth.uid))",
              ".validate": "newData.hasChildren(['text', 'startWidx', 'endWidx', 'tags', 'studentName'])",
              "note": {
                ".validate": "newData.isString() && newData.val().length <= 5000"
              },
              "studentName": {
                ".validate": "newData.isString() && newData.val().length <= 80"
              }
            }
          }
        }
      }
    }
  }
}
```

With these rules, only a room's teacher can change its reading, students can only change their own notes, and nobody can list rooms or read a room password. Anyone who knows a room code can still read that room and add notes to it, under any name they type.

Firebase allows 100 new accounts per hour from one internet address, and each new student device counts as one. Past that, students can still join and add notes, but can't edit them afterwards. The limit can be raised for a while under Authentication → Settings.

### Updating a live site

From a version without teacher accounts. Existing rooms, readings, notes and room passwords all carry over, and teachers don't have to do anything.

1. Enable **Email/Password** and **Anonymous** sign-in, as above. The older version ignores this.
2. Put the new version live. It works with the old rules too. Until step 3 the site is as open as it was before.
3. When no class is running, and pages opened before step 2 have been closed or refreshed, paste the rules above. Copy the old rules somewhere first: pasting them back undoes this step.

One thing changes for students: once the new version is live, they can't edit notes they wrote before it. Their teacher can still delete those.

## Data structure

```
rooms/{ROOM_CODE}/
  config/
    ownerUid          string   the teacher account the room belongs to
    createdAt         timestamp
    teacherPassword   string   only in rooms from before accounts; not readable
    access/{uid}      string   who has entered that password; not readable
  content/
    title             string
    source            string
    rawText           string
    tags              [{id, label, color}]
    publishedAt       timestamp
    phrases           string[] only for pages opened before an update
  annotations/
    {noteKey}/
      {studentId}/
        text          string   the words the note is on
        startWidx     number   index of its first word in rawText
        endWidx       number   index of its last word
        tags          string[]
        note          string
        studentName   string
        uid           string   the identity allowed to change the note
        updatedAt     timestamp
```

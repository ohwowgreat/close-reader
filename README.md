# Close Reader

A live classroom annotation tool. Teachers paste any text into a shared room; students select words and passages to tag and annotate them in real time.

## How it works

Everyone goes to the same URL. The front page introduces the app and has a box for the room code, so students go straight from there to their class. The teacher signs in and picks a room code; students join with just the code and their name.

**Teacher** presses **Sign in**, or **Create a teacher account** the first time, and arrives at their own pages. A new teacher is shown the three steps to a first class, and can try it with a sample reading. **New room** makes a room with a class name and a code (e.g. `HIST101`), which only they can edit. **Rooms** lists every room with its reading and who is there now, and each has its own page with its reading, to open or edit, its students, how many notes each has written, the code to join, and an archive for when the class is over. **Saved readings** holds texts to use in any room. Leaving a room comes back here; **Sign out**, or closing the tab, ends it. In a room, everything is in the **Menu**: **Edit reading** to paste text, choose tags and publish, **Invite students** to show a link and a QR code that take students straight to the room, who is here, all the notes, a summary, settings and exports. The reading appears instantly for everyone in the room.

The teacher's screen is made to be projected or shown on a TV. The text is on the left and the notes have their own section on the right: every marked passage in reading order, with its most used tags. Clicking a passage, in the list or in the text, opens its notes there. The button beside **Export PDF** hides the notes, which makes the text larger and gives it the full width, and that choice is remembered on the device. **Full screen** puts away the browser's tabs and address bar. **Export PDF**, at the top of the notes, opens a page to print or save with the highlights numbered and the notes under the same numbers. Students on a laptop have the same layout, without the export.

Rooms made before teacher accounts keep working as they did: on the sign-in page, the teacher follows **Open it without an account** and enters the room code and that room's password. They can link the room to an account if they want to, which replaces the password.

**Students** open the teacher's link, or enter the room code, and add their name. Clicking a word, or dragging across several, opens a form beside the text (along the bottom on a phone) where they can apply one or more tags and write an optional note. Notes from all students appear live, and clicking a highlight shows them. A note that hasn't been saved is kept while the student looks at other words or refreshes the page. On a phone or tablet, tap a word or drag sideways across the text.

**With a keyboard,** Tab to the reading and move between words with the arrow keys. Hold Shift with the arrows to select several words, press Enter to read or add notes, and press Escape to go back to the text.

## Templates

Under **Menu → Settings** a teacher can switch the room between two looks. The change reaches every student's screen in the room at once.

- **Soft** (the default): warm background, gentle highlights
- **Crisp**: white background, stronger lines, for a faint projector

Text size, wider spacing and easy-to-read letters (Lexend) are there too, and students have them under **Aa**. Those only change the screen they're set on.

## In class

- **Ask a question** puts a question above the reading on every screen
- **Show on every screen**, on an open passage, opens it on every student's screen, and on any other screen the teacher has the room open on, such as the TV. It never replaces a note someone is writing
- **Students here** counts who has the room open and who hasn't written anything yet. Names stay off the projector until they're asked for
- **Summary** has the most marked passages, how often each tag was used, where people both agree and disagree, and the notes with the most "me too"
- **Start fresh** deletes all notes and keeps the reading, for the next class
- **Read aloud** reads from the top of the screen, or just the open passage, with the voice built into the browser. Students can use it too

## Features

- Any text — line breaks, stanzas and indents are kept, and every word is selectable. **Join broken lines** tidies text copied from a PDF
- 8 default tags: Confusing, Interesting, Important, Surprising, Question, Quotable, Agree, Disagree
- Teachers can toggle tags on/off and add or remove custom ones before publishing
- Changes to a reading are kept as a draft on the teacher's computer until they are published or discarded
- Colored highlights show at a glance where the class is engaging. The line under one is thicker from 6 students, and again from 9
- Clicking a highlight lists every note that touches those words. **All notes** lists every note in the room, by tag or by student, and clicking one goes to its passage
- Teachers can hide notes from students until they've all had a think, then reveal them. Until then students see only their own
- Names are off on the teacher's screen, for projecting, until they turn them on. Until then everyone becomes "Student 1", "Student 2" and so on in the PDF. Students' own screens and the JSON export still show names
- Students can edit or delete their own notes; teachers can delete any note
- Teachers can edit the text after publishing — notes move with the words they were written on. Notes on words that were removed are hidden from the reading but stay in the exports
- Students can answer each other's notes, or press **Me too**, once notes are shared
- Teachers can save readings to their account and use them in any of their rooms. This needs a room that belongs to an account, not one with a room password
- Teachers can export the room as a PDF, as a spreadsheet with a row for each note, or as JSON
- Works by keyboard, with labels for screen readers and readable color contrast
- No student accounts and no installs — runs entirely in the browser

## Stack

Single HTML file, plus the front page's pictures in `img/`. Vanilla HTML/CSS/JS, no build step. Firebase Realtime Database for live sync, and Firebase Authentication for teacher accounts.

### The front pages

The part of the address after `#` picks the page: nothing for the front page, `#signin`, `#signup`, `#join` for students, and `#open` for opening a room by its code. Once signed in, a teacher's own pages are `#rooms`, `#room/CODE`, `#new`, `#readings`, `#reading/ID`, `#account` and `#changes`. A teacher's invite link (`?room=HIST101`) goes straight to joining.

The pictures are screenshots of the app with made-up classes, reading texts that are out of copyright. If a screen changes a lot, take its picture again at the same size. The front pages always use the Soft template.

Paragraphs avoid leaving one word on the last line. Give a short one the class `even` if its right edge looks uneven. The few with their own letter or word spacing were set with [Good Rag](https://goodrag.design), so check them again if their words change.

### The changelog

**What's new**, at the lower left of a teacher's pages, is the `#changesPage` section in `index.html`. When something a teacher or student would notice goes live, add it at the top under that day's date.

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

1. **Authentication → Sign-in method:** enable **Email/Password** and **Anonymous**. In a project that has never used Authentication, press **Get started** first. Anonymous gives each student device an identity in the background, so that only it can change its notes.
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
        "settings": {
          ".read": true,
          ".write": "auth != null && (root.child('rooms/' + $room + '/config/ownerUid').val() === auth.uid || (root.child('rooms/' + $room + '/config/teacherPassword').isString() && root.child('rooms/' + $room + '/config/access/' + auth.uid).val() === root.child('rooms/' + $room + '/config/teacherPassword').val()))",
          "notesHidden": {
            ".validate": "newData.isBoolean()"
          },
          "$other": {
            ".validate": false
          }
        },
        "annotations": {
          ".read": "root.child('rooms/' + $room + '/settings/notesHidden').val() !== true || (auth != null && (root.child('rooms/' + $room + '/config/ownerUid').val() === auth.uid || (root.child('rooms/' + $room + '/config/teacherPassword').isString() && root.child('rooms/' + $room + '/config/access/' + auth.uid).val() === root.child('rooms/' + $room + '/config/teacherPassword').val())))",
          "$note": {
            "$student": {
              ".read": "!data.child('uid').exists() || (auth != null && data.child('uid').val() === auth.uid)",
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
        },
        "people": {
          ".read": "auth != null && (root.child('rooms/' + $room + '/config/ownerUid').val() === auth.uid || (root.child('rooms/' + $room + '/config/teacherPassword').isString() && root.child('rooms/' + $room + '/config/access/' + auth.uid).val() === root.child('rooms/' + $room + '/config/teacherPassword').val()))",
          "$person": {
            ".write": "auth != null && ((root.child('rooms/' + $room + '/config/ownerUid').val() === auth.uid || (root.child('rooms/' + $room + '/config/teacherPassword').isString() && root.child('rooms/' + $room + '/config/access/' + auth.uid).val() === root.child('rooms/' + $room + '/config/teacherPassword').val())) || (root.child('rooms/' + $room + '/config').exists() && (!data.exists() || data.child('uid').val() === auth.uid) && (!newData.exists() || newData.child('uid').val() === auth.uid)))",
            ".validate": "newData.hasChildren(['name', 'uid'])",
            "name": {
              ".validate": "newData.isString() && newData.val().length <= 80"
            },
            "uid": {
              ".validate": "newData.isString()"
            },
            "on": {
              "$connection": {
                ".validate": "newData.isBoolean()"
              }
            },
            "$other": {
              ".validate": false
            }
          }
        }
      }
    },
    "teachers": {
      "$uid": {
        "readings": {
          ".read": "auth != null && auth.uid === $uid && auth.token.firebase.sign_in_provider !== 'anonymous'",
          "$reading": {
            ".write": "auth != null && auth.uid === $uid && auth.token.firebase.sign_in_provider !== 'anonymous'",
            ".validate": "newData.hasChildren(['title', 'rawText', 'savedAt']) && newData.child('title').isString() && newData.child('rawText').isString()"
          }
        },
        "rooms": {
          ".read": "auth != null && auth.uid === $uid && auth.token.firebase.sign_in_provider !== 'anonymous'",
          "$room": {
            ".write": "auth != null && auth.uid === $uid && auth.token.firebase.sign_in_provider !== 'anonymous'",
            ".validate": "newData.hasChildren(['openedAt', 'name'])",
            "openedAt": {
              ".validate": "newData.isNumber()"
            },
            "name": {
              ".validate": "newData.isString() && newData.val().length <= 80"
            },
            "title": {
              ".validate": "newData.isString() && newData.val().length <= 200"
            },
            "label": {
              ".validate": "newData.isString() && newData.val().length <= 80"
            },
            "archived": {
              ".validate": "newData.isBoolean()"
            },
            "$other": {
              ".validate": false
            }
          }
        }
      }
    }
  }
}
```

With these rules, only a room's teacher can change its reading, students can only change their own notes, and nobody can list rooms or read a room password. Only a room's teacher can see who is in it, and only a teacher can see their own saved readings and list of rooms. While a teacher is hiding notes, the database gives each student only their own. Anyone who knows a room code can still read that room and add notes to it, under any name they type.

Firebase allows 100 new accounts per hour from one internet address, and each new student device counts as one. Past that, students can still join and add notes, but can't edit them afterwards. The limit can be raised for a while under Authentication → Settings.

### Updating a live site

**From a version with teacher accounts:** put the new version live, then paste the rules above. They only add to the ones before, so either order works, even during a class. Until they're pasted, the list of who is here and saved readings say that they aren't switched on, teachers type a room code instead of picking from their rooms, and everything else works.

The list of rooms starts empty. A new room is added when it's made, and an older one the first time its teacher opens it by its code with their account.

**From a version without teacher accounts:** existing rooms, readings, notes and room passwords all carry over, and teachers don't have to do anything.

1. Enable **Email/Password** and **Anonymous** sign-in, as above. The older version ignores this.
2. Put the new version live. It works with the old rules too. Until step 3 the site is as open as it was before, and hidden notes are only hidden on the page: someone determined could still read them.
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
  settings/
    notesHidden       boolean  students get only their own notes
  content/
    title             string
    source            string
    rawText           string
    look              string   the room's template: soft or crisp; soft if missing
    question          string   shown above the reading
    spotlight         {start, end, text}  the passage open on every screen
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
        replyTo       string   only in replies: the {noteKey}/{studentId} answered.
                               Their tag is "reply", or "metoo" with an empty note
  people/
    {person}/
      name            string
      uid             string   the identity allowed to change this entry
      on/{connection} true     one for each page they have open; none if they left

teachers/{uid}/
  readings/
    {id}              {title, source, rawText, tags, savedAt}
  rooms/
    {ROOM_CODE}       {openedAt, name, title, label, archived}   the teacher's list; label is the class name
```

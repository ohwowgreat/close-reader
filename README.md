# Close Reader

A live classroom annotation tool. Teachers paste any text into a shared room; students select words and passages to tag and annotate them in real time.

## How it works

Everyone goes to the same URL. The teacher creates a room with a code and password; students join with just the code and their name.

**Teacher** checks "I'm the teacher," enters a room code (e.g. `HIST101`) and a password, and joins. They get a floating **Edit Reading** button to open the edit panel, paste text, configure tags, and publish. The reading appears instantly for everyone in the room.

**Students** enter the room code and their name. Clicking a word, or dragging across several, opens the annotation sidebar where they can apply one or more tags and write an optional note. Annotations from all students appear live. On a phone or tablet, tap a word or drag sideways across the text.

## Features

- Any text — line breaks, stanzas and indents are kept, and every word is selectable. **Join broken lines** tidies text copied from a PDF
- 8 default tags: Confusing, Interesting, Important, Surprising, Question, Quotable, Agree, Disagree
- Teachers can toggle tags on/off and add custom ones before publishing
- Colored highlights show at a glance where the class is engaging
- Clicking a highlight lists every note that touches those words
- Students can edit or delete their own notes; teachers can delete any note
- Teachers can edit the text after publishing — notes move with the words they were written on. Notes on words that were removed are hidden from the reading but stay in the exports
- Teachers can export the room as JSON or as a PDF
- No accounts or installs — runs entirely in the browser

## Stack

Single HTML file. Vanilla HTML/CSS/JS, no build step. Firebase Realtime Database for live sync.

## Running locally

Open `index.html` directly in a browser or serve the folder with any static file server:

```bash
npx serve .
```

## Firebase setup

The Firebase project is configured in `index.html`. Before it will work, paste these rules into your Realtime Database (Firebase console → Realtime Database → Rules):

```json
{
  "rules": {
    "rooms": {
      "$room": {
        ".read": true,
        "config": { ".write": "!data.exists() && newData.exists()" },
        "content": {
          ".write": "newData.exists()",
          "tags": { "$i": {
            "id":    { ".validate": "newData.isString() && newData.val().matches(/^[a-z0-9_]+$/)" },
            "color": { ".validate": "newData.isString() && newData.val().matches(/^#[0-9A-Fa-f]{6}$/)" }
          } }
        },
        "annotations": { "$note": { "$student": {
          ".write": true,
          "note":        { ".validate": "newData.isString() && newData.val().length <= 5000" },
          "studentName": { ".validate": "newData.isString() && newData.val().length <= 80" }
        } } }
      }
    }
  }
}
```

These stop people listing rooms, wiping data or changing a room's password. They are not full protection: there is no sign-in yet, so anyone who knows a room code can still read that room's teacher password, replace its reading, or change another student's note.

## Data structure

```
rooms/{ROOM_CODE}/
  config/
    teacherPassword   string
    createdAt         timestamp
  content/
    title             string
    source            string
    rawText           string
    tags              [{id, label, color}]
    publishedAt       timestamp
  annotations/
    {noteKey}/
      {studentId}/
        text          string   the words the note is on
        startWidx     number   index of its first word in rawText
        endWidx       number   index of its last word
        tags          string[]
        note          string
        studentName   string
        updatedAt     timestamp
```

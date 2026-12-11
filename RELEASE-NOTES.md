# Release notes

What changed in each release of Frog, written for the people who use it. This
is what the What's new page inside the app shows.

`CHANGELOG.md` is the other one: generated from the commit messages, for
people working on Frog.

This project follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and
[semantic versioning](https://semver.org/spec/v2.0.0.html).

## Upcoming — Rain Frog —

In progress.

## [2.0.1] — Tree Frog — 2026-12-11

<!-- Drafted from the commit messages so the release is not blocked.
     Rewrite it in Frog's voice before merging: say what a person can now
     do, not what changed in the code. -->

### Changes

- Production is open on 2.0
- Production is open on 2.0

## [2.0.0] — Tree Frog — 2026-12-11

CouchFrog 2.0. Open to everyone, with a new name, cleaner lists and a calmer
title page.

![Home in the Glass theme](docs/screenshots/home-desktop-glass.jpg)

### Highlights

- **Open to everyone.** Anyone can look around: titles, people, search and
  what is airing, no account needed. Signing up takes a name, an email and
  a password, and anything you click before then is done as soon as you
  are in. Follow people to see what they watch.

- **Meet CouchFrog.** A new name and a new wordmark, with a sharper frog
  for the icon, the tab and the toolbar. Links you share show a card of
  their own, with the title's name, picture and description.

- **Yours to keep.** Choose who sees your profile (everyone, members, the
  people you follow or only you), and keep your library, ratings or stats
  to yourself. Any title can stay private from its "…" menu, and you choose
  whether your films, shows and reading appear in Activity. Mute, block or
  report someone from the "…" beside Follow on their profile.

- **Cleaner lists.** Search, Trending, recommendations, people's pages and
  Airing leave out shorts, music videos, making-ofs, talk shows and titles
  almost nobody has seen, and adult titles stay out everywhere. Anything in
  your library always stays. Books show one card for a series of volumes,
  and manga live under Manga.

- **A calmer title page.** Status, rating, favourite and shelves sit together,
  with everything else, Remove last, behind one "…". On a phone the logo,
  your progress and every control fit the first screen, the overview opens
  with More, and where to watch, studios and crew sit together under
  Details. A long season shows twelve episodes around where you are, then
  Show all.

- **Related, from AniList.** Anime show their whole franchise in place of
  the collection: sequels, prequels, side stories and films, each marked
  with how it relates. Redline included.

- **Three new themes.** Pond in CouchFrog's own greens, Ember for late
  nights, and Aurora, whose northern lights drift slowly by. Poster light,
  in Settings → Appearance, lets a title's page glow in its poster's
  colours. Dark and Light make way; whoever used them moves to Glass and
  Glass Light.

### Improvements

- **Search that keeps going.** A name finds films and shows twenty at a
  time each, and more arrive as you scroll, with no button to press.

- **A calendar of our own.** Picking a day, when you watched something, when
  it started or finished, or when an event opens, uses a calendar that matches
  the rest of the app. On a phone it opens from the bottom of the screen.

- **Notifications by email.** Choose which notifications also come by
  email, kind by kind, in Settings. Each one shows what it is about: the
  title's cover, the person who followed you or watched with you, or the
  badge you earned. A recommendation says who sent it and what the title is
  about.

- **More time slots on Airing.** Many more shows get a time, soaps and
  weekly shows included, and Airing opens faster.

- **One search for everything.** Search's All is one list: films, shows,
  anime, manga and books together, the best answer first, whoever lists it.
  A year after a name picks that year's title: "dune 1984".

- **Books to read.** Book search leaves out summaries, study guides, test
  preparation, textbooks, colouring and activity books, and print-on-demand
  filler, and a novel listed five times is one card.

- CouchFrog opens faster. Your pages draw at once and ask for what they
  show straight away.

- A page that takes a moment to open shows a line along the top while it
  comes.

- Rows rise into place as you scroll to them. The bar stays still while a
  page changes, and its capsule glides to the page you open, on a phone's
  tabs too.

- The frog in the corner blinks now and then.

- Anime and manga covers are a fraction of the size to load, and every
  poster comes at the size your screen needs, so pages full of them open
  sooner.

- A card says what it is while its picture is on the way, and a title you
  add lands on its card with a small pop.

- A title's page has an Information section: when its next episode airs,
  its original title, network, language and country, a film's budget and
  box office, an anime's season and source, and links to its official site,
  IMDb, TMDB and AniList.

- Crew now names who shot and scored a film, after its director and
  writers.

- A book's card in search says who wrote it.

- A book is found by the name people know it by: Batman: Year One answers
  its name, and so does The Great Gatsby, which a manga of the same name
  used to push out.

- A book's page says who published it, how many editions it has and its
  ISBN, and links to Open Library and Google Books. An author's name opens
  their books.

- Button labels are easier to read in Glass, and the footer's links are
  easier to tap.

- Forgot your password? Sign-in sends a link to your email that sets a new
  one, and only you can ask for it. You can also show the password as you
  type it, and sign in with your username or your email.

- Every account has an email. If yours has none, CouchFrog asks for it the
  next time you open it: it gets you back in if you forget your password.
  Open the link it sends to carry on.

- People lists everyone whose profile you can see, the people you follow
  first. Activity shows everyone or only the people you follow, and you
  hear when someone starts following you.

- Reporting someone asks why and what happened, and administrators read it
  with the report.

- Your calendar, anywhere: Settings → Connections gives you a private
  address for Google Calendar, Outlook or Apple Calendar with everything
  you follow.

- A status page shows at a glance whether CouchFrog and the services it
  reads from are up, with each service's uptime over the last day.

- An API guide explains personal tokens, with examples for logging what
  you watch from your own scripts, and a place to try each call. The API
  has a versioned home at `/v1`: read your library and any title with a
  personal token, from any site. Find the guide beside your tokens in
  Settings → Connections; the footer and About link to it and to the
  status page.

- Search engines find every title on its own page.

- On a phone, the tab bar is there before you sign in too: Home, Search,
  Airing and About.

- The front page is roomier: the bar spans the page with signing in at its
  right, and the features stand out. Sign in and Sign up have a way back
  to it.

- Privacy and Terms say who runs CouchFrog, which services handle your data
  and why, and which law applies. The short version comes first, then
  numbered sections, and a way to write to us at the end.

- The footer links to CouchFrog's code on GitHub.

- Search has an Anime tab, and finds anime by their English, romaji or
  Japanese names, a series before its specials. Search filters by country,
  and Anime and Manga by format; each kind of result offers only the
  filters that fit it.

- A search tab with nothing on it says where the results are, and Manga,
  Books, People, Characters and Studios ask for a name to look for.

- Ctrl K remembers what you searched for and opened lately, and can search
  everything for what you typed.

- Posters in search show their buttons when you point at them. On a phone,
  hold a poster for the same choices.

- Library filters and sorting change at once. Search shows films and shows
  without waiting for books, which follow as they arrive.

- Theme previews show each theme as it really looks.

- Shelves float on a slim lit ledge, on Shelves and on your Bookshelf
  alike. Each ends in an empty spine with room for one more, books of a
  kind stand at one height, and a spine's name reads on any cover.

- Statuses wear a quiet icon of their own, each in its own colour: in the
  Library, on cards, in the status picker and in edit mode.

- Cast and people without a photo show their initials over a soft crop of
  the title's picture, so a row of them never repeats one poster.

- People and studios without a picture of their own show their best-known
  title, marked Actor, Director, Studio and so on.

- A title's cast starts with top billing and shows twelve, then Show all.

- Completing something marks it watched today and puts it in your diary.
  Change the day right on the title's page by clicking Started, Finished
  or Watched.

- A film or show that is not out yet goes on your Watchlist.

- Chapters are one control on a book or manga page: a step either way, the
  chapter in the middle, and a book's total set by tapping it.

- Books and manga share their words: Reading, Plan to read, Completed, On
  hold and Dropped.

- Rating is a star until you give a score.

- Activity's days read like the rest of CouchFrog: the day's name with its
  date beside it, on glass only while it rides under the bar.

- Events are simpler: the countdown, the title and when it opens. When it
  reaches zero, a little confetti on Home, and a week later it is gone.
  With more than one on, choose which Home shows. Every event has its own
  Opening Night badge, its poster in gold.

- Anime and manga that only AniList lists count towards World Tour and
  Subtitles On.

- An empty library shows how to fill it.

- A profile without a banner starts higher up the page.

### Fixes

- Back from a title always brings the list back, even when pressed while
  the title is still opening.

- A new season of a show you finished is announced the day it starts, and
  shows airing that day are checked more often, so new episodes arrive on
  time.

- The welcome shows once, however you leave it, and its second step opens
  at its top.

- Sign in and sign up show the frog in the middle, with their links in the
  frog's green.

- The trailer behind a title plays with only the picture showing.

- A title's started and finished days appear as soon as you change its
  status.

- A rewatch can be taken back: tap Rewatched on a title, or use its "…"
  menu.

- The links at the foot of every page sit in two even rows on a phone.

- Switching between Library and Bookshelf shows the right titles straight
  away.

- On a phone, an opened shelf stands on the same slim ledge as on Shelves,
  and a book you hold stays on its shelf.

- A show you add with + is in Continue watching and on your Calendar
  straight away.

- A film's collection lists only its own films and shows.

- A person's Filmography heading stays in one piece on a phone.

- A profile lists what someone is reading under Reading now, apart from
  what they are watching. Recently added on Home holds films and shows,
  like the Library.

- Based on arrives on a title's first visit, leads with the work it was
  made from, and stays put when you tick an episode.

- A dismissed update note stays dismissed after a reload.

- The Bookshelf's bookend takes the shelf's colour.

- Airing on a phone fits its filters in three rows.

- The logo and icons update as soon as CouchFrog does.

- On a phone, switching a profile's tabs keeps your place.

- The Delighted and Bow icons show the frog's face clean.

- Activity's Following shows only the people you follow.

- A mistyped address says there is nothing there.

- Every anime shows its AniList score, brand-new films and series included.

- On a phone, a profile's followers and following sit centred under the
  name.

- A trailer's play button sits in the middle of its circle.

- Search finds a title that has no English description by its name, and a
  tag typed with its words apart: "#like me" finds #LikeMe.

- Book search answers names with brackets, colons or quotes in them.

- Book search answers with the books you named: other books that only
  shared a word with them are gone.

- A book shows its own cover rather than its large print or audio
  edition's.

- A title's page stays still while it opens: nothing jumps as its logo
  arrives.

- A row at the foot of the screen is easy to read before you scroll to it.

## [1.11.1] — Marsh Frog — 2026-12-08

A few improvements and fixes.

### Improvements

- Library and Bookshelf share one place in the menu: switch between them at
  the top of the page. Manga sit on the Bookshelf with your books.
- On a computer, the Bookshelf stands your books by their spines. Point at
  one and it turns to show its cover; click to open it.
- A calmer Library: filters, sort and search sit in one tidy row, with the
  rest behind Filters.
- Shelves have a new look: slim rails, floating shelves and a colour of
  their own for each.
- Edit your profile on the profile itself. Every profile is shown to the
  others here.
- Badges on a profile are quieter: three beside your name, the rest a tap
  away, and each badge says only what it needs to.
- Starting a book or manga, or wanting to read one, shows in Activity.
- Manga and books you are reading have a row of their own on Home,
  Continue reading. Continue watching is films and shows.
- Search leaves out empty entries, uploads, home videos and adult titles,
  for films, shows, manga and books alike, as well as people and studios
  with nothing to their name.
- Anime and manga find what they were based on far more often, sequels and
  light novels included.
- The Books tab in Search opens once there are books to show.
- Calendar entries take the colours of their poster, and Activity's days
  have a new heading.
- The countdown on Home is sleeker, and Administration's events and people
  are tidier, with each person's actions behind one button.
- A title with no picture of its own takes its colours from its poster.
- The menu bar never cuts off a section: what does not fit goes under More.
- Scrolling is smoother on tablets and phones.
- Books count wherever manga do: a profile's chapters, its ratings and
  Administration.
- The browser extension's window is simpler.
- Settings is shorter: titles that are the same are joined for good, so
  there is no list of merged titles to keep.

## [1.11.0] — Marsh Frog — 2026-12-01

Books, on a shelf of their own.

### Highlights

- **Books.** Search any English book, from romance to fantasy to the
  classics, and add it as you would a film.
- **Your Bookshelf.** Books keep a shelf of their own, beside your library.
  It appears with your first book, and one switch in Settings hides it.
- **Read by the chapter.** Mark where you are, chapter by chapter. If a
  book has no count yet, set it once and everyone reading it has it.
- **From page to screen.** A book's page shows the films and series made
  from it, and a film's page the book it came from. Manga and their anime
  find each other the same way. Something wrong? Take it away and it stays
  away.
- **Bring your shelves.** Import from Goodreads or StoryGraph: read, reading
  and want to read land where they belong, with your stars and the day you
  finished.

### Improvements

- Stats has a Books half once your Bookshelf has a book, with your top
  books, authors and how you rate them.
- A shared profile shows its Bookshelf, unless it is hidden.

## [1.10.1] — Golden Frog — 2026-11-23

Your shelves, as a bookcase.

### Highlights

- **A bookcase.** Your shelves stand in a bookcase: covers face out, the rest
  by their spines, each as thick as the title is long. Show one kind at a
  time.
- **Time left.** A watchlist says how long it has to go, on the bookcase and
  for every title on it, and the day you'd finish at one, two or three hours
  a day.
- **Step inside.** Opening a shelf zooms into it, and Back zooms out again.
- **By year.** Sort a shelf by year, newest or oldest first, and a watchlist
  by shortest or longest.
- **Arrange.** Drag shelves into place, or move them with the keyboard, and
  the rest slide aside.

## [1.10.0] — Golden Frog — 2026-11-17

Countdowns to the big ones, with what to watch before they land.

### Highlights

- **Events.** A countdown to Avengers: Doomsday takes the top of Home, with
  every film and show to see first in watch order, the essentials marked, and
  how many minutes a day gets you there.
- **Who's ready.** The event's page lists everything, filters it down to
  what is left, and shows how far everyone you follow has got.
- **Opening night.** When the countdown reaches zero, it opens with a moment
  of its own, once, wherever you open Frog first.
- **Two badges for each event.** Ready, for every essential seen before it
  opens, and Opening Night, for seeing it in its first three days.
- **Yours to hide.** Not for you? Hide it from Home and it goes quiet. It
  stays on Events.

## [1.9.1] — Reed Frog — 2026-11-17

A few improvements and fixes.

### Improvements

- Drag your pinned titles into the order your profile shows them.
- Anything you arrange by dragging lifts under your finger or pointer and
  follows it, while the rest slide aside to make room: shelves, the titles
  on a shelf, Home rows, the menu, your pinned titles and the badges beside
  your name. Esc puts it back.
- Genres read the same for films and shows everywhere: Science Fiction,
  Fantasy, Action and Adventure, once each, in Stats, profiles, filters and
  shelves.
- Airing lists each part of the day in the order things come out.
- The Calendar's key shows the chips it explains, and today's date.
- On a phone, a title's status and rating sit together, with its other
  actions on the row below.
- Administration's Storage card shows what is libraries, titles, kept
  pictures and free space, each once.
- A badge's notification shows the badge itself.
- About credits MDBList for scores and fanart.tv for logos.
- Searching a name you searched before answers at once.
- Your week: on Monday morning, a note of what you and your people watched
  and what airs next. Switch it off in Settings → Account → Notifications.
- Compare with someone shows what you watched together.
- Stats shows who you watched with most.
- Activity cards say who a title was watched with.
- A Frog backup brings back who each watch was with.
- Watching with… from a show's page, before you tick an episode.
- Select on a person's page adds several of their titles at once, as a
  studio's page does.
- Airing shows when a streamer usually puts its episodes out, for shows
  with no set time.
- Four new badges: World Tour, for titles from 15 countries; Subtitles On,
  for 25 titles not made in English; Back From the Dead, for a dropped show
  picked up again; and Watchlist Zero, for a watchlist of 20 or more watched
  down to nothing.

### Fixes

- An episode your AniList counts as watched reaches Frog as soon as it is
  out, even when you watched it early.
- A title you take off AniList leaves Frog too, and Connections no longer
  asks you to look at it.
- Your profile and Stats show the same figures, and a film watched twice
  counts as one film.
- A profile's Badges tab opens faster.
- The credits at the foot of a short page sit at the bottom.
- A setting that could not be saved says so.
- A title that was finished before it was started now starts on the day it
  was finished.
- A show's air times correct themselves when Frog had it matched to the
  wrong listing.

## [1.9.0] — Reed Frog — 2026-11-16

A few improvements and fixes.

### Improvements

- A profile's Badges tab shows every badge as a card: what it asks, how
  hard it is, how close you are and how many people here hold it. Search,
  filter by kind, and sort by difficulty, rarity or what is nearest.
- Choose the badges beside your name from your Badges tab, and drag them
  into order. Everyone who opens your profile sees every badge you hold.
- Administration has a Badges page of its own: every badge in one place,
  searchable and sortable, to make, redraw and give out. A badge made here
  can now earn itself, at a number of films, episodes, hours or any other
  count Frog keeps.
- Settings → Profile shows your profile as others will see it, in the banner
  layout you chose, and each layout is drawn with your own banner so the one
  in use is plain to see.
- Choose a banner from any film or show: search for it and pick from all of
  its pictures.
- Cards in your library, on your shelves and in Continue watching say who
  you watched a title with.
- Four themes, Glass, Glass Light, Dark and Light, and a glow behind the page
  in any of nine colours, or none. Pond and Pond Light become Glass and Glass
  Light, and AMOLED becomes Dark with no glow.
- Shelves come to life: each one deals out its posters as the page opens,
  fans them wider under the pointer, and carries its name into the shelf as
  you open it.
- Fewer pages, everything still there. Calendar is what is coming: Month,
  Agenda and Airing at the top. Activity is what was watched: everyone's,
  or your own Diary. Links, bookmarks, your tab bar and your menu follow
  along.

### Fixes

- Each picture at the top of Home gives way cleanly to the next.
- Today and yesterday mean the days on your calendar: something watched
  late last night says yesterday, not today.
- An anime AniList no longer shares the details of shows under Not found in
  Settings → Connections, saying why, instead of being skipped on every sync.
- More shows on Airing find their air time, and a new show is looked for
  again sooner.
- Activity counts what was watched on the day it shows: “2 episodes today”
  means two today, on Home and on the Activity page alike, and a day is
  yours, not the server’s.

## [1.8.0] — Dart Frog — 2026-11-16

Badges you earn by watching, and a Home that shows what is trending.

### Highlights

- **Badges arrive on their own.** 151 of them, for milestones and for
  moments. A triple bill, a 30-day streak, a premiere on its first night, a
  whole season in one sitting, 1,000 films. Only what you watch as it happens
  counts toward the moments; everything already in your library counts
  toward the milestones.
- **Every badge has its story.** It shows the day you earned it and what you
  were watching. Beside your name, only the highest step of each kind shows.
- **A Badges tab on every profile.** What has been earned, and every badge
  still to come, in grey. On your own, each one shows how close you are.

### Improvements

- Choose what your banner shows from Settings → Profile, for the column and
  across the top alike, each keeping its own.
- A banner across the top of a profile runs edge to edge, up under the bar,
  and fades into the page.
- Signed-in devices shows this device first, with the rest a tap away.
  Phones and tablets get their own icons, iPads included.
- The top of Home turns through what people recommend to you, what is
  trending this week, and what is new from the shows you follow. Add a
  recommendation or a trending title, or pass on it, right there.
- Remove a notification with its × or a swipe, or clear them all, with Undo.
- Watching a show with someone tells them in one line, however many episodes
  and evenings it takes: a whole season, or how many episodes.
- Recommendations and watched-with-you notifications show the title's
  picture.
- More episodes on Airing show the time they air.

### Fixes

- Frog keeps you signed in while it restarts for an update.
- The shelves menu on a title opens as a sheet on a phone, and stays inside
  the screen.
- A trailer behind a title appears only once it is playing, never with
  YouTube's play button over it.

## [1.7.2] — Chorus Frog — 2026-11-15

A few improvements and fixes.

### Fixes

- Airing this week on Home leaves out an episode once it has aired, and no
  longer shows a show's bonus clip as a second episode.

## [1.7.1] — Chorus Frog — 2026-11-15

A few improvements and fixes.

### Improvements

- Many more episodes on Airing, the calendar and Home show the time they
  air, where they used to say time TBA.
- Pick a status on Stats' Library bar to see the rest of your stats through
  it.
- Manga stats sit side by side, authors included.
- Owners can make someone else an owner from Administration.
- Swiping rating cards on a phone follows your finger smoothly.
- The browser extension can watch only the sites you allow: switch on Only
  on sites you allow in its settings.
- The browser extension leaves a film or episode you have already watched as
  it was, instead of adding it again.

### Fixes

- A tall banner opens whole, inside the screen, with a button to close it.
- Your name and handle in Settings stay readable on a light banner.
- Airing this week shows the time an episode airs when a special shares its
  day.
- The Stars choice in Settings no longer touches its edges.
- A notification shows even when its picture is slow to load.
- A device that stopped getting notifications gets them again as soon as
  Frog is opened on it.

## [1.7.0] — Chorus Frog — 2026-11-15

Add titles where they belong, tell each other what to watch, and find
everything Frog has to tell you in one place.

### Highlights

- **Choose where a title goes as you add it.** The + asks for Watchlist,
  Watching, Completed, On hold or Dropped, with the Watchlist ready for Enter.
  Settings → Watching can make it one tap again.
- **Recommend a title to someone.** Pick one or more people on your Frog, add
  a note if you like, and it lands in their Notifications under For you, ready
  to add or dismiss.
- **Notifications, in one place.** The bell shows what is new: episodes and
  films out, recommendations, badges and Frog updates. It works whether or not
  push notifications are on, and each kind can be switched off in Settings.
- **Say who you watched it with.** When you mark something watched, name the
  people on your Frog who were there, or watch a show with someone and every
  episode you tick names them. They see it in Notifications and can add it to
  their own diary with one tap.
- **Add a studio's titles in one go.** Select on a studio's page, tick what you
  want, or Select all, and add them all with one status. Undo takes them all
  back out.

### Improvements

- Adding a title says where it went, with Undo.
- Each card in Rate your library can be fixed on the spot: not watched yet,
  another status, or out of the library. Undo takes those back too.

### Fixes

- Rate your library keeps up with every tap and key, however fast, and each
  score lands on the card it was given to.
- A score that could not be saved puts its card back, so the count is always
  right.
- Switching between Finished and Everything starts the count again.

## [1.6.1] — Tomato Frog — 2026-11-14

A few improvements and fixes.

### Improvements

- Change a page's keyboard shortcut in Home and menus: press its keys, then
  the new letter.
- Pick your pinned titles by their posters.
- Watching has fewer settings. A show completes when you tick its last
  episode, search always includes animation, and dates read like "3 days ago".

### Fixes

- The browser extension knows the show and episode on more sites, newer
  shows and films included.

## [1.6.0] — Tomato Frog — 2026-11-13

Profiles of your own, and Frog in your browser.

![Your profile, with a banner standing beside it](docs/screenshots/profile-desktop-pond.jpg)

### Highlights

- **Badges.** Administrators make badges and give them to people. Up to three
  sit beside your name on your profile, and small ones on People. Tap one to
  see it large, with what it is for and the day it was given. In Settings, show
  or hide each one you hold and drag them into your order.
- **A badge editor that does the fiddly part.** Crop to a circle, take the
  background out with clean edges, touch up by hand with a steady brush, and
  pick a fill and a ring. See it at every size, on a light page and a dark
  one, before you save.
- **Your colour.** Give your profile one of ten colours, in a light, medium or
  dark shade. Everyone who opens your profile sees it in your colour, on every
  theme.
- **Banners your way.** Stand your banner as a column the height of the
  screen beside your profile, or keep it across the top in short, tall or full
  height. Tap any banner to see the whole picture.
- **Frog in your browser.** An extension for Firefox and Chrome notices what
  you watch on any site and logs it when you are nearly done, with a moment
  to undo. When it is not sure, it asks, and it remembers your answer for
  that site. Get it, and its token, in Settings → Connections.

### Improvements

- A title's page lists the studios behind it, each with its logo. Open one to
  see everything else it made.
- Pin any title in your library: find it by name, and take a pin off with
  one tap.
- Profile settings are laid out like your profile: banner, picture, name and
  about at the top, saved together, and every other choice in a row of its own.
- Theme is simpler: pick one and go.
- Appearance keeps to what changes how Frog looks; the Home hero is under
  Home and menus, beside where Frog opens.
- Settings is calmer. Navigation is a switch and a tab-bar button a page,
  score formats show each scale once, and Your data keeps merged titles and
  emptying your library out of the way until you ask.
- Trailers behind a title start sooner and show nothing but the film.

### Fixes

- A rating shows the moment you pick it, and the last one you pick is the one
  kept.
- A title's picture stays still while you change its status or rating.
- Five-star ratings read out as words to screen readers.
- Every dropdown opens whole, wherever it sits on the page.

## [1.5.1] — Goliath — 2026-11-12

A few improvements and fixes.

### Fixes

- Every episode in your library has its air time, nightly shows included.
- An episode's day is the day it airs where it is made, with its time once
  it is announced.

## [1.5.0] — Goliath — 2026-11-11

Everything on air this week, at the minute it airs.

### Highlights

- **Airing.** A new page with every show on air and every film out this
  week, not only yours, most watched first. Pick a day and see it by morning,
  afternoon and evening, with what is on next. Step back a week or up to four
  ahead, narrow it to your list, shows, anime, films, a genre or a name, and
  see at a glance what you already follow.
- **The right time, every time.** Air times now follow each episode, so a
  show that moved to a new slot shows its new one, on the day it falls on
  where you are. When nobody has announced the time yet, Frog says time TBA
  instead of guessing.
- **Your time zone, your choice.** Settings → Watching sets the zone every
  air time, day and notification follows, or leaves it to your device.
- **More like it.** View more on Because you watched and More like this
  opens a full page of picks for that title, and Because you watched turns
  to another title of yours every couple of minutes.

### Improvements

- Administration has a Database view: every table, read only, to search,
  sort and page through, with passwords, keys and sign-ins kept on the
  server.
- Settings → Your data lists every title Frog merged into another, and any
  of them can be taken apart again. One from AniList stays apart after the
  next sync.
- An anime series opened from AniList is the same title as TMDB's when TMDB
  has its first season, so it appears once in your library, with its
  history.
- Picking a bar on Stats narrows the actors, directors, studios, authors,
  days and streaks as well.
- A Netflix import finds more episodes by name, and gives more of them the
  day you watched them. A first part of a show, such as Money Heist Part 1,
  lands in its first season on its own.
- The Calendar, Stats' charts, a person's page and the import review share
  the look of the rest of Frog.
- Stars can give a title zero stars: tap the 0 before the first one.

### Fixes

- Swiping a card on the rating deck stays smooth on a phone, and the page
  around it no longer moves.
- On the rating deck, the stars, Undo and Skip sit clear of the cards.

## [1.4.3] — Wood Frog — 2026-11-11

The minute it airs.

### Highlights

- **Out the minute it airs.** Episodes now come with the time they air as
  well as the day, in your own time zone, on the calendar, on Home and on
  every show's page. Notifications arrive the moment an episode is out, or
  at midnight when only the day is known, and a film on your watchlist is
  announced on its release day.
- **Notifications worth opening.** Each one shows the title's artwork, the
  episode or film by name, and Frog's own icon.
- **One switch.** Settings → Notifications is a single switch. Nothing to
  test, no hour to choose.
- **Manga stats you can click through.** Pick a month, a genre, a rating or
  a status, and every manga chart narrows to it.

### Improvements

- Choices that hold more choices, like Move to, open as soon as you point at
  them.
- Pip wears every mascot's face, Sleepy, Starry-eyed and Delighted included.
- A name cut short shows in full when you point at it.
- Added to a phone's home screen, Frog is simply called Frog.
- A film still to come has its own bell, for its release day.

### Fixes

- The colour picker opens in full wherever its swatch sits in a list.

## [1.4.2] — Wood Frog — 2026-11-10

Right-click a title, and meet Pip.

### Highlights

- **Right-click a title.** On a computer, right-click any card; on a phone,
  hold it. Move it to another status, favourite it, put it on a shelf, mark
  the next episode watched, take it off a shelf or out of your library, or
  copy its link, without opening it. A shelf's card offers to rename, add to
  or delete the shelf the same way. Everything can be undone from the toast.
- **Meet Pip.** Frog has a mascot: a whole frog on a lily pad, who breathes,
  blinks and looks around, and wears whichever mascot you chose in Settings.
  Pip waves when you sign in, naps on an empty page, searches with you,
  hops while things load, jumps when you finish a show, and looks for the
  page that is not there. Say hello on About.

### Fixes

- Swiping sideways along a row of tabs or cards on a phone no longer starts
  a pull to refresh.

## [1.4.1] — Wood Frog — 2026-11-09

Watchlists, Stats you can click through, and a calmer Settings.

### Highlights

- **Watchlists.** A new kind of shelf for anything you want to see: search
  every film, show and anime right on it, and nothing lands in your library
  until you start it.
- **Add a list to a shelf.** Paste a list (one title a line, with its year if
  you like, or links from TMDB, IMDb, Letterboxd or AniList, or a Letterboxd
  list export) and Frog finds each title and shelves them in that order,
  saying which it could not find.
- **Stats you can click.** Pick a genre, a decade, a rating, a month, or Films
  or Episodes, and every other chart and total narrows to it. Picks combine,
  and each one clears with a tap.

### Improvements

- Activity lists every title on its own card, and shows your own watching
  beside everyone else's.
- A manga's page names its author under the title.
- Search answers as you type, everywhere you can search. Manga and anime
  characters follow a moment after you pause, and always for what is in the
  box now, never for something typed before.
- People, characters and studios with nothing to show stay out of search.
- Settings → Account leads with who you are, and lists your devices as phones
  and computers. Rating formats show themselves as you would see them.
- Settings → Connections shows AniList at a glance: its logo, one status line
  and the numbers that matter.
- Administration opens with the instance at a glance, and folds away used
  invites.
- About sits in the middle of the page and thanks our playtester.
- A new colour picker for statuses and themes, with swatches, on a computer
  and on a phone.
- Hovering shows clearly on light appearances.

### Fixes

- An AniList film TMDB also has opens as one title, and the copies that were
  made before are merged into it, with everyone's history.
- A bonus short that airs with an episode no longer shows as a second entry
  in the calendar.
- The rating chart in Stats reads clearly on every rating format.
- A manga with one chapter says "1 chapter".

## [1.4.0] — Wood Frog — 2026-11-08

Manga, read and counted like everything you watch, and a new look over all of Frog.

### Highlights

- **Manga.** Search has a Manga tab, and a manga has its own page: its
  authors, chapters and volumes, where to read it and the anime it became.
  Count chapters as you read and Frog keeps up: Reading from the first one,
  Completed at the last chapter of a finished series. The manga on your
  AniList come in with every sync, and Library has a Manga filter.
- **Reading, everywhere.** The chapters you read land in your diary and in
  Activity, a manga you are reading sits in Continue watching, and your
  profile counts your chapters. Stats has a Manga half beside Films & shows:
  chapters read by month, genres, authors, ratings and your top manga.
- **Glass.** Frog has a new look: frosted panes over a soft light, a bar that
  floats as a capsule, and a title's picture filling the screen. Choices sit on
  one track, settings are grouped the way a phone groups them, and a card says
  where it stands in your library under its name. Glass and Glass Light are
  new, and every other appearance wears its own colours on the same glass:
  Pond is a pond at night, green from top to bottom.

### Improvements

- Stars start empty and fill as you rate: tap or drag across them, the left
  half of a star for a half. Every star rating shows all five.
- A 10 point score slides like the others, in whole points.
- The rating deck deals the titles you finished. Everything still deals the
  rest.
- Cards in the rating deck follow your finger as you swipe them.
- Anything AniList syncs after the first time shows in Activity and your
  diary, on the day it came in.
- Where to read lists each service once, in its own colours.
- An author's page lists their manga as well as their anime.
- Marking titles watched in Library's edit mode can be undone, and undoing
  an unticked episode brings back every time you watched it.
- A person's page leads with their work; talk shows, reality TV and playing
  themselves sit under Appearances.
- Settings → Home can switch an older Home to the new layout in one tap.
- Ratings you gave single episodes show beside them.
- Administration counts films, shows and manga on rows of their own.
- Trakt history ticks each episode it names, on its day; a Frog backup
  brings back every time you watched a film; Letterboxd's deleted films stay
  out of an import.
- Import your MyAnimeList manga list as well as your anime.
- Rename a status and give it your own colour, in Settings → Watching.
- Choose the letter after G that takes you to each page, in Settings → Home.
- Turn on Play trailers and a title's trailer plays without sound behind
  its page.
- Each shelf can have its own poster size.
- Play, formerly GoPlay, opens its own search for a title.

### Fixes

- Manga search finds the manga you name, and nothing that only shares a
  word with it.
- Stars on Compare stay in their column on a phone.
- Switching between Trending this week and Top rated keeps the list on
  screen until the other one arrives.
- Edit mode's menus open above the bar on a phone, clear of Done.
- A white title logo keeps its edges on the Light themes.
- On a phone, a title's status menu opens above the tab bar, with every
  choice in reach.
- In search and commands, Enter opens the best match for what you typed,
  wherever the pointer happens to rest.

## [1.3.1] — Horned Frog — 2026-11-03

Rate a whole library, one card at a time.

### Highlights

- **Rate your library.** Press Rate in Library and your unrated titles come up
  as a deck of cards: the poster, what it was about, how far you got and what
  IMDb, Rotten Tomatoes, AniList and the rest made of it. Pick a score and the
  next card comes up; swipe or press Skip to leave one for later, and Undo
  takes a card back. Number keys rate, the arrows skip.

### Improvements

- On a 100 point or 10 point decimal scale you slide to your score, in the
  deck and wherever you rate, with a step either way for the last point.
- Stars are drawn as stars, half stars too.

### Fixes

- Clear removes a rating, and emptying your notes removes them.
- Every rating stays on the scale, from any tracker or AniList, so an odd
  score in an import never turns a title away.

## [1.3.0] — Horned Frog — 2026-11-03

Rewatches you can find, and scores from every site on every title.

### Improvements

- **Rewatched.** Library has a Rewatched filter, and a title you watched again
  says how many times on its card, in your library and on your profile.
  AniList's rewatch counts come in with every sync.
- AniList's start and finish dates replace the ones in Frog, so your history
  matches your list.
- An AniList entry you remove in Frog comes back on the next sync, as AniList
  has it. Choose Not in Frog in Settings to keep one out.
- Libraries and title pages appear sooner, and posters you have seen show at
  once.

### Fixes

- Anime gets the scores other sites give it, IMDb and Rotten Tomatoes
  included, not only AniList's and TMDB's.
- Titles that showed only one or two scores get the rest, within a day or the
  next time you open them.
- Rating opens clear of the tab bar on a phone, with every score in reach, and
  Clear at the top removes a rating.
- A season's year, an episode's name and a second piece of activity sit a space
  apart from what comes before them.

## [1.2.0] — Glass Frog — 2026-11-03

Profiles worth visiting, title pages that remember your history with a title,
and a Frog that feels at home on a phone.

### Highlights

- **Profiles, in full.** A profile has Overview, Library, Ratings and Compare.
  See what someone is watching and the episode they are on, everything they
  rated down to the season, and their whole library by status.
- **Compare libraries.** Put your library beside someone else's: what you both
  have with both ratings, and what only one of you has.
- **Your history with a title.** A title page says when you started and
  finished it and how often you watched it again, and adds a rewatch in one
  tap. Dates come from AniList, MyAnimeList and Frog backups too.
- **Who else watched it.** A title page shows who on this Frog has it, with
  their status and rating.
- **Activity.** Home's row of what others are watching is now Activity, and See
  all opens everything, day by day.

### Improvements

- Scores from IMDb, Rotten Tomatoes, Metacritic, Letterboxd and MyAnimeList
  appear for anime as well, each with the site's own mark.
- Episodes can be a list as well as cards. Long shows scroll through their
  seasons with arrows, and a show without stills shows its artwork instead.
- Search's trending list goes on as you scroll, with Top rated beside it.
  Studios list everything they made, page after page.
- A franchise lists its shows beside its films.
- Cast is in billing order, leads first.
- Back closes menus, sheets and search on a phone, as Esc does on a computer.
- Menus open as sheets from the bottom of a phone and always stay on screen.
- Enter puts the phone keyboard away in search.
- Streaming logos open the service itself, Rakuten TV, VRT MAX, Streamz, GoPlay
  and more among them.
- A trailer YouTube will not play here opens on YouTube in one tap.
- Because you watched moves on to another favourite every few hours.
- Stats' top films and shows scroll with arrows.
- Cards fade in and catch the light, and pages settle into place.
- Administration counts the titles this Frog knows.
- A long name shortens instead of running off the screen.

### Fixes

- Marking a show watched, or adding it as Completed, ticks every season.
- Removing a show unticks its episodes and takes it out of your diary. Undo
  brings it all back.
- Switching quickly between shows never shows one show's episodes on another.
- Back after playing trailers leaves the page.
- A title page that cannot reach TMDB for a moment opens from what Frog kept.
- AniList keeps syncing when one entry on your list no longer exists there.
- An uploaded banner and a chosen backdrop no longer sit one over the other,
  and choosing a backdrop on a phone no longer slides under your picture.
- A person with many parts in one show keeps the page in line.
- The film or show mark on a card no longer pushes your library label down.
- Search no longer lists members; People has everyone.

## [1.1.0] — Spring Peeper — 2026-11-02

See what your people are watching, how close your taste is, and get back in after forgetting a password.

### Highlights

- **Your people.** A new row on Home shows what others on this Frog have been
  watching. A binge is one card and a big import stays short. Only people with
  their profile on appear there, and your notes are never shown. Turn the row
  off in Settings → Home and menus.
- **Taste match.** Someone else's profile shows how close your taste is, once
  you have both rated five of the same titles.
- **Reset links.** An administrator can make a single-use link that sets a new
  password and signs out every device. Two-factor stays on.

### Improvements

- Change your username in Settings → Account.
- Pictures are smaller before they leave your device. Transparency stays, and
  animated GIF, WebP and PNG pictures keep moving.
- New usernames can be up to 20 characters. A flag or a family emoji counts as
  one. Existing accounts keep their names.
- Show my profile now says that your recent watching appears on other people's
  Home.

### Fixes

- Signing in stays steady under a flood of attempts, and answers in the same
  time whichever username is tried.
- A very long name wraps or shortens on every page, and search and your account
  stay on screen on a phone.

## [1.0.2] — Bullfrog — 2026-10-31

Edit your library in one go, and see someone else's from their profile.

### Highlights

- **Edit your library.** Press Edit, tick as many titles as you like and remove
  them, mark them watched, change their status, favourite them or put them on a
  shelf, all at once. It works in every view and on a phone, and a removal can
  be undone in full.
- **See someone's whole library.** A profile that is on opens its library, with
  the same filters and views as your own. Notes stay private.

### Improvements

- Cast, people and characters show the whole photo, as a small portrait card.
- Phones and tablets show no keyboard hints, and the command palette has a close
  button there. A Mac shows ⌘K.
- A title card's labels sit together in one corner, so they stay readable on the
  narrowest phone.

### Fixes

- Continue watching says what is next for every show. A show imported with
  nothing watched waits on your watchlist.
- A Netflix title with no episode name lands on the film, however TMDB
  punctuates its name.
- Undo after removing a title brings back everything about it, down to the day
  you added it.
- A page that cannot load says so and offers to try again.
- The calendar opens on the month of the next thing on it, and says Film release
  for a film that is still to come.
- Administration and People fit a narrow phone.
- The command palette finds a title you added a moment ago.
- Today is your own today just after midnight, when marking something watched.
- A letter avatar stands clear of the banner behind it, in every theme.
- Every title page opens, however a person is listed in its cast. Someone with
  two parts has one card, with both parts on it.
- The diary opens a day with the same episode watched twice, and shelves show
  titles that share a poster.

## [1.0.1] — Bullfrog — 2026-10-30

Library filters that stay where you left them, and a Netflix import of what you
really watched.

### Highlights

- **Only what you watched.** A Netflix import leaves out shows you barely
  started. They wait under Barely watched, one tap from coming back, and you
  choose how many episodes count.
- **Filters that stay.** Your library's filters live in the address, so Back
  from a title returns to the same list at the same spot, and a filtered library
  can be shared as a link.

### Improvements

- The number on each status is what choosing it shows, with your other filters
  applied.
- Sorting the library by name starts at A.
- Clear every library filter at once on a computer, as on a phone.
- All five statuses are in view in the filters on a phone.
- Every release on What's new reads the same way.
- Title pages say "Rated 12" rather than a number on its own.
- About carries this release's name, and keeps its technical detail one tap away.
- Settings lists Netflix among its imports, and its rows stay on one line on a
  phone.
- Small controls on a phone are easier to tap, in Search, People and the top bar,
  and the calendar's Month and Agenda.
- Green text is easier to read in the light themes, and Empty my library in
  every theme.

### Fixes

- Back from a title returns to your search.
- Your shelves show once on Home, in their row at the top.

## [1.0.0] — Bullfrog — 2026-10-30

Frog 1.0. A calmer home, a search you can steer, and title pages that put the
show first.

![Home in the Pond theme](docs/screenshots/home-desktop-pond.jpg)

### Highlights

- **A home with one idea per row.** What you are watching leads, with shows
  waiting on their next episode at the end of the same row. Your shelves, the
  week's new episodes and one row of recommendations follow.
- **Search you can steer.** Genre, year, score, your library and sort sit in a
  row of menus under the search bar. Films, shows, people, characters, studios
  and members each have a tab, and the count on every tab is the whole answer.
- **Title pages that put the show first.** One line of facts, the scores that
  matter, and every control in one family. Episodes are cards under a tab for
  each season, with a tick on every still.
- **Scores you can compare.** AniList, IMDb, Rotten Tomatoes and Metacritic,
  each with its mark and all as percentages. TMDB stands in when the others
  have nothing yet.
- **Logos for nearly everything.** Titles TMDB has no logo for get one from
  fanart.tv, and a new season or special borrows the logo of the show it
  belongs to.
- **A diary that reads like one.** A single column down the middle of the
  page, each day once, with the month always in view.

### Improvements

- The bar along the top holds every section, a search field and your account.
- Shelves have covers, and Home offers a new one in a single tap.
- Filters work without a name: pick a genre or a year and browse.
- Shelves, Library, Calendar, Diary, Stats, Import and Administration share
  one page heading.
- Administration lines its sections up in two even columns.
- Dark logos stay readable on dark themes.
- On a phone, search filters open as a sheet along the bottom of the screen.

### Fixes

- A genre only shows have, such as Talk, finds only shows, and one only films
  have finds only films.
- "Not in my library" together with a status finds everything with that
  status, not only what TMDB happens to list first.
- A year filter applies as soon as all four digits are in.
- Home and title pages blend into the page without a line under the artwork.

## [0.8.1] — Toad — 2026-10-30

The notes for Toad, in order, and its name on About.

### Improvements

- What's new sets out everything in Toad as highlights, improvements and fixes.
- About carries this release's name.

## [0.8.0] — Toad — 2026-10-30

A search that finds what you meant, scores from every site on one page, and your
Netflix history on the days you watched it.

![Search in the Pond theme](docs/screenshots/search-desktop-pond.jpg)

### Highlights

- **Search that finds what you meant.** The title you named comes first, and
  films, shows, people, characters and studios each have their own place.
- **Filters.** Combine genre, year, score, sort and what is in your library,
  with a name or on their own.
- **Scores from everywhere.** A title page shows IMDb, Rotten Tomatoes,
  Metacritic, Letterboxd, TMDB, AniList and more side by side, with its age
  rating.
- **Netflix import.** Bring in your viewing activity, or the ZIP from a data
  request. Every show lands on the right season, and every episode and film on
  the day you watched it. Anything unclear is set aside for you to check.
- **Shelves up front.** Your shelves sit at the top of Home, one tap away.
- **People.** Search everyone on your Frog and everyone in film and TV from one
  bar.
- **A calendar that follows what you follow.** Shows you are watching appear,
  and so do premieres on your watchlist. A watchlisted show that is already
  airing waits until you start it. Airing this week and notifications agree.
- **AniList comes in, and nothing goes back.** Your list arrives in Frog within
  minutes, matched with care, with a full page for anything TMDB does not have
  yet. Frog never changes anything on your AniList.
- **Rate seasons.** Every season gets a rating of its own once it has finished
  airing.

### Improvements

- Keep notes on any film or show you track, right on its page.
- Add titles to a hand-picked shelf straight from your library.
- Long imports are quick to review: rows of one show sit together, chips sort
  what needs a look, and close matches can be kept or left out in one go.
- Anime kept from AniList get their title logo where TMDB has one, and studios
  get theirs. Search shows each studio once.
- Title and search pages open faster, and Home and the largest shelf open in a
  moment.
- The library's name filter ignores accents and capitals, so "pokemon" finds
  Pokémon.
- Every control on a phone is large enough to tap comfortably, and secondary
  text is easier to read in every theme.
- Removing your picture or banner, deleting a saved theme and resetting your
  settings can all be undone.
- Unmarking a whole season can be undone, and an undone episode goes back on
  the day you watched it.
- Joining with an invite link looks like signing in.
- Administration shows when each person last signed in, the last backup and
  update, and notifies administrators when one fails.
- Settings is shorter: custom CSS, corner radius, glass blur, grid spacing and
  the settings file are gone.

### Fixes

- Each account on a shared device keeps its own settings.
- Pages that are not there say so, with the way home.
- Up next follows your latest episode rather than the first one you skipped.
- A completed season stays completed when the next one is announced.
- A Frog backup brings back the episodes you watched, one Trakt episode counts
  as one episode, and Letterboxd lists stay out of your library.
- A smart shelf keeps a rating rule such as "at least 8.5" when you edit it.
- The library's status counts stay put while you filter.
- Copies of a saved theme each get a name of their own.
- Renaming a shelf starts with the name ready to type over; Escape cancels.
- Changing the date of a film in the diary talks about the film and starts on
  the day it is filed under.

## [0.7.0] — Treefrog — 2026-10-28

One search for everything, AniList that looks after itself, and trailers that
play.

![Search in the Pond theme](docs/screenshots/search-desktop-pond.jpg)

### Highlights

- **Search everything.** Films and shows, people, characters, studios and the
  members of your Frog, all from one search, each with a tab of its own. A few
  letters of something you track are enough to find it.
- **Studios.** Every studio has a page with what it made, films and shows
  together. The studios on Stats open it.
- **AniList on its own.** Far more of your list lands on the right film, show
  and season by itself, later seasons included, and changes made on AniList
  reach Frog within minutes. Anything left over waits out of the way while
  Frog keeps looking.
- **Finish a show in one go.** Marking a show completed ticks every aired
  episode, asks when you watched them, and lets you pick the specials you saw.
- **Start again.** Empty your library from Settings, Your data, and keep your
  account, settings and devices.
- **Your profile, framed.** Drag your banner to choose which part shows, and
  frame your profile picture in its circle when you add it.

### Improvements

- Trailers play inside Frog, in a row you can scroll, each with the title's
  own artwork.
- Streaming logos open the service itself, already searching for the title.
- A person's page lists each title once with every role, and keeps talk shows
  and award nights in a row of their own.
- Crew shows each person once, with all of their jobs.
- Shows list their whole cast, from every season, wherever the latest season
  lists nobody, as with a lot of anime.
- Three posters across on a phone, in the library and everywhere else.
- Settings that turn something on or off are switches.
- Choosing a date style in Settings changes every date in Frog.
- With Complete automatically off, a show stays as it is when you tick its
  last episode.
- Episodes without a picture of their own show the show's artwork, faded, and
  titles without a poster show a backdrop instead.
- Search leads with titles that have artwork; the few with none at all get a
  card of their own with their name on it.
- Title pages in a poster's colours keep their buttons easy to read in the
  light themes.
- The diary reads as one column on a wide screen.
- Your search stays in the address, so Back returns to your results and a
  search can be shared.
- People is in the More menu on a phone.
- Four new mascots to choose from: Starry-eyed, Bow, Delighted and Sprout.
- Actors, directors and studios sit side by side on Stats.
- Rows with nothing more to show have no scroll arrows.

### Fixes

- The ratings chart on Stats puts every rating under its own score, and
  watch time under an hour reads in minutes.
- Your profile picture sits in front of your banner, and on a phone the banner
  buttons stay clear of it.
- Escape closes the More menu.
- Your name on your profile sits clear of your banner.
- Notices on a narrow window sit above the tab bar.
- If TMDB is briefly out of reach, AniList tries again on its own.
- A sign-in that doesn't match says so in plain words.

## [0.6.0] — Leapfrog — 2026-10-27

AniList and Frog keep each other up to date, profiles become your own, and
Settings is easier to find your way around.

![Settings in the Pond theme](docs/screenshots/settings-desktop-pond.jpg)

### Highlights

- **AniList, both ways.** Connect your AniList account in Settings and the two
  stay the same: episodes you tick, statuses and scores, whichever side you
  change them on. Every season lands where TMDB numbers it, and anything Frog
  cannot place for certain waits for you to choose.
- **A profile of your own.** A picture, a banner, your name, a few lines about
  you and up to four pinned titles, with your totals, streak and favourite
  genres alongside.
- **Settings, grouped.** Account, Appearance, Home and menus, Watching,
  Connections and Your data, each a tap away on a phone.

### Improvements

- Administrators can delete an account, with a few seconds to take it back.
- Stats and profiles count exactly the titles in your library.
- Finished films and shows brought in without a date count as watched.
- AniList lives in Settings under Connections rather than in Import.

## [0.5.0] — Ribbit — 2026-10-27

Frog is for more than one person now. Everyone gets their own library, and
nobody else can see it.

![Home in the Pond theme](docs/screenshots/home-desktop-pond.jpg)

### Highlights

- **An account each.** Your library, ratings, episodes, diary, notes,
  favourites, shelves, settings and notifications are yours. Nobody else on
  the same Frog can see them or change them, and nothing is visible to anyone
  without an account.
- **Invitations.** There is no sign-up page. An administrator makes a link
  that works once and expires; whoever opens it picks a name and a password.
- **Your account, your devices.** Change your password, turn on two-factor
  sign-in, see every device you are signed in on and sign out of any of them,
  take a copy of everything you have, or delete your account for good.
- **Profiles, if you want one.** Let others on your Frog see what you are
  watching, your favourites and your totals. Off until you turn it on, and
  never visible outside your Frog.
- **Administration.** Invitations, who is here, roles, switching an account
  off, the space Frog uses and when it was last backed up.
- **Keep in step with AniList.** Link a public AniList list in Settings and
  new titles and progress come across whenever Frog opens. Your own ratings,
  pauses and drops stay as you left them.

### Improvements

- The top bar keeps search and your account in reach on every screen size.
- New-episode alerts go out at the hour you chose, read in your own time zone.
- Frog updates itself: new versions arrive on their own, usually within the
  hour.

### Fixes

- Checking for updates and importing from AniList reach the internet again.
- Invitation links open the page for joining, and Administration appears in
  the menu for owners and administrators.
- Each signed-in device has its own clearly named sign-out, so it is obvious
  which one you are ending.

## [0.4.5] — Lily Pad — 2026-10-26

Groundwork for running Frog on a server. Nothing changes on screen.

## [0.4.4] — Lily Pad — 2026-10-26

Groundwork for running Frog on a server. Nothing changes on screen.

## [0.4.3] — Lily Pad — 2026-10-26

New-episode alerts arrive at the hour you picked, in your own time.

### Fixes

- New-episode alerts go out at the hour you chose, read in your own time zone
  rather than the server's.
- Each signed-in device has its own clearly named sign-out, so it is obvious
  which one you are ending.

## [0.4.2] — Lily Pad — 2026-10-26

Your own corner of a shared Frog: your account, your devices, and a profile
when you want one.

### Highlights

- **Your account.** Change your password, see every device you are signed in
  on and sign out of any of them, switch account from the menu at the top
  right, or delete your account.
- **Profiles.** Turn on your profile to let others on your Frog see what you
  are watching, your favourites and your totals. It is off until you turn it
  on, and nobody outside your Frog can see it.
- **Who is here.** Administration lists every account. Change a role, switch
  an account off, and see the space Frog uses and when it was last backed up.

### Improvements

- The top bar keeps search and your account in reach on every screen size.

### Fixes

- Invitation links open the page for joining, and Administration is in the
  menu for owners and administrators.

## [0.4.1] — Lily Pad — 2026-10-26

Frog holds more than one person now, and everybody's library is their own.

![Home in the Pond theme](docs/screenshots/home-desktop-pond.jpg)

### Highlights

- **An account each.** Your library, ratings, episodes, diary, notes,
  favourites, shelves, settings and notifications belong to you. Nobody else
  on the same Frog can see them or change them.
- **Invitations.** There is no sign-up page. An administrator makes a link
  that works once and stops working after that; whoever opens it picks a name
  and a password.
- **Administration.** One page for making invitations, seeing which are still
  open, which were used and by whom, and withdrawing any nobody took.

### Improvements

- About credits the people who make Frog.

### Fixes

- About shows the name of the release you are running.

## [0.4.0] — Lily Pad — 2026-10-26

Your year in numbers, shelves of your own, and a nudge when a new episode is
out.

![Home in the Pond theme](docs/screenshots/home-desktop-pond.jpg)

### Highlights

- **Your stats, in full.** Time watched, streaks, genres, decades, how you
  rate, and the actors, directors and studios you watch most, for all time or
  for any year.
- **Year in review.** A card of your year in film and TV, ready to share from
  your phone or save as an image.
- **New-episode alerts.** Turn on notifications in Settings and Frog tells you
  when a show you follow has a new episode out. Mute any show with the bell on
  its page. Needs Frog opened over HTTPS, such as through Tailscale Serve.
- **Shelves.** Hand-pick titles into shelves and drag them into your own
  order, or make a smart shelf that fills itself, such as shows in progress
  rated 8 or more.
- **Because you watched.** Home suggests titles like the ones you rated
  highest, leaving out anything already in your library.
- **Import from AniList and MyAnimeList.** Enter an AniList username or choose
  a MyAnimeList export. Each season on your list lands on the right season on
  TMDB, parts and long-running seasons included, with the episodes you have
  seen already ticked. Anything Frog is unsure of asks you first.
- **When did you watch this?** Marking a season or a whole show asks: today,
  on release, on a date you pick, or you don't know. Undated episodes count
  towards your progress and stay out of the diary.
- **A tidier diary.** A day of one show is one entry, such as "S04E08–E16 ·
  9 episodes", that opens to show each episode. Change the date of any entry.
- **Two-factor sign-in.** Turn it on in Settings → Security, scan the code
  with any authenticator app, and keep ten recovery codes for a lost phone.
- **Choose your tabs.** On phones, pick four tabs and find the rest under More.
  Reorder or hide pages in Settings → Navigation.

### Improvements

- Import and export live in Settings → Your data, in the Library menu and on
  an empty library.
- Each status has its own colour, everywhere it appears.
- The calendar shows what is on inside each day, with a legend, and the chosen
  day opens beside the month.
- Home's hero reads clearly on light themes and says Start watching for a show
  you have not begun.
- Data saver loads smaller images.
- Calendar and Diary can be your start page.
- Mark a whole show watched from its page.
- Sign-in remembers this device unless you untick Keep me signed in.
- Add any title to a shelf from its page.
- A film you mark as watched appears in your diary and stats.
- Stats and Shelves open offline, like the rest of the app.

### Fixes

- Frog opens and works offline once installed, signed in.
- The command palette's search field sits on one line.
- Season headers fit on narrow phones.
- Every dropdown uses Frog's own menu.
- With nothing in progress, Home's hero shows your newest addition as
  Recently added.

## [0.3.0] — Tadpole — 2026-10-24

Import your library from elsewhere, plan the week ahead, and read back
everything you have watched.

![Home in the Pond theme](docs/screenshots/home-desktop-pond.jpg)

### Highlights

- **Import from Letterboxd, Trakt, IMDb, TV Time and Frog backups.** A guided
  importer reads the export, finds each title on TMDB and shows you the
  matches before anything is written. Anything uncertain is flagged so you can
  choose the right one, and you decide whether the file or your library wins.
- **Export your library.** A full JSON backup or a CSV, from the Import page or
  the command palette.
- **Calendar.** A month view and an agenda of every episode and release you
  follow, with the days you have already watched marked off.
- **Diary.** Everything you have watched, newest first, grouped by month, with
  rewatches and episode ratings in line.
- **About page.** Version, credits and licences in one place.

### Improvements

- Frog ships its own typefaces, so text looks the same on every device.
- Every icon comes from one set, drawn at the same weight throughout.
- Dropdown menus match the rest of the app on every platform.
- Removing a title or unticking an episode offers an Undo.
- The command palette searches your library first, then pages, then actions
  such as Import and Export, and only then the wider TMDB catalogue. Results
  are grouped under headings.
- Home no longer repeats the same show in the hero and the row beneath it.
- A show whose next episode has not aired reads as Caught up, with the date
  the next one arrives.
- Several episodes of one show in the same week appear as a single entry.
- Pages show a skeleton while they load.
- Empty states say what to do next.
- Trailer artwork is drawn locally; nothing is requested from YouTube until
  you press play.
- Search ranks popular titles above obscure ones and labels each result Film
  or Show.
- The episode grid shows TMDB scores underneath your own ratings.
- The mobile tab bar includes Stats.

### Fixes

- Offline mode reports why it is unavailable rather than failing quietly. It
  needs a secure connection, which Tailscale Serve provides.
- Content no longer blanks out while scrolling. Background blur is off by
  default and adjustable in Settings.
- A row holding a single title keeps the normal card size.
- Release notes show complete entries, including keyboard shortcuts.
- The command palette input sits on one line.
- Counts read correctly in the singular.

## [0.2.0] — Ripple — 2026-10-24

A face, a home screen and a great deal to adjust.

### Highlights

- **Frog has a mascot.** A round green face with big eyes and pink cheeks,
  readable down to 16 pixels, used as the app icon and the favicon. Four
  variants to choose from: Classic, Sleepy, Popcorn and 3D glasses.
- **The Pond theme.** Built from the mascot's colours, alongside Pond Light,
  Dark and AMOLED.
- **A home screen.** Separate from the library and opening on whatever you are
  in the middle of, with what to continue, what airs this week and what you
  added recently.
- **A command palette.** Everything within reach on
  <kbd>Ctrl</kbd>+<kbd>K</kbd>.
- **A theme editor.** Live preview, and themes you can save, duplicate, export
  and import.

### Improvements

- Continue watching uses wide artwork with the show logo, the next episode and
  a progress bar.
- Settings are stored on the server, so a phone and a laptop agree.
- Font, text size, corner radius, animation level, card style, poster size,
  grid spacing, card details, hero style, home row order, landing page,
  default status, half stars, date format and custom CSS are all adjustable.
- Spoiler protection blurs stills for episodes you have not watched.
- Search engines are asked not to index the instance.
- Remember this device on the sign-in screen, and sign-in is rate limited.
- A release notes page, with a marker in the navigation after an update.

### Fixes

- The stats page loads.
- Internal faults show a readable message and keep the detail in the log.
- Libraries containing a title you had never watched load correctly.
- Each page sets its own browser tab title.
- Episodes without artwork keep the row layout intact.
- Episodes that have not aired cannot be ticked or rated, and marking a season
  watched skips them.

## [0.1.0] — Spawn — 2026-10-24

The first release.

### Highlights

- **Track films and shows.** Everything on TMDB, with five statuses, ratings,
  favourites and notes.
- **Episode tracking.** One at a time or a season at once, with per-episode
  ratings and notes.
- **Title pages.** Coloured from their own artwork, with cast, crew, seasons,
  trailers, franchise order and where to stream.
- **Install it on a phone.** What you have opened stays available offline.

### Improvements

- Five rating formats, from 100 points to three smileys.
- A library wall with filters, sorting and search.
- Person pages that highlight what you have already seen.
- Runs as a single container, or directly with one script.

[2.0.1]: https://github.com/Frog-Movie-Tv/Frog/releases/tag/v2.0.1
[2.0.0]: https://github.com/Frog-Movie-Tv/Frog/releases/tag/v2.0.0
[1.11.1]: https://github.com/Frog-Movie-Tv/Frog/releases/tag/v1.11.1
[1.11.0]: https://github.com/Frog-Movie-Tv/Frog/releases/tag/v1.11.0
[1.10.1]: https://github.com/Frog-Movie-Tv/Frog/releases/tag/v1.10.1
[1.10.0]: https://github.com/Frog-Movie-Tv/Frog/releases/tag/v1.10.0
[1.9.1]: https://github.com/Frog-Movie-Tv/Frog/releases/tag/v1.9.1
[1.9.0]: https://github.com/Frog-Movie-Tv/Frog/releases/tag/v1.9.0
[1.8.0]: https://github.com/Frog-Movie-Tv/Frog/releases/tag/v1.8.0
[1.7.2]: https://github.com/Frog-Movie-Tv/Frog/releases/tag/v1.7.2
[1.7.1]: https://github.com/Frog-Movie-Tv/Frog/releases/tag/v1.7.1
[1.7.0]: https://github.com/Frog-Movie-Tv/Frog/releases/tag/v1.7.0
[1.6.1]: https://github.com/Frog-Movie-Tv/Frog/releases/tag/v1.6.1
[1.6.0]: https://github.com/Frog-Movie-Tv/Frog/releases/tag/v1.6.0
[1.5.1]: https://github.com/Frog-Movie-Tv/Frog/releases/tag/v1.5.1
[1.5.0]: https://github.com/Frog-Movie-Tv/Frog/releases/tag/v1.5.0
[1.4.3]: https://github.com/Frog-Movie-Tv/Frog/releases/tag/v1.4.3
[1.4.2]: https://github.com/Frog-Movie-Tv/Frog/releases/tag/v1.4.2
[1.4.1]: https://github.com/Frog-Movie-Tv/Frog/releases/tag/v1.4.1
[1.4.0]: https://github.com/Frog-Movie-Tv/Frog/releases/tag/v1.4.0
[1.3.1]: https://github.com/Frog-Movie-Tv/Frog/releases/tag/v1.3.1
[1.3.0]: https://github.com/Frog-Movie-Tv/Frog/releases/tag/v1.3.0
[1.2.0]: https://github.com/Frog-Movie-Tv/Frog/releases/tag/v1.2.0
[1.1.0]: https://github.com/Frog-Movie-Tv/Frog/releases/tag/v1.1.0
[1.0.2]: https://github.com/Frog-Movie-Tv/Frog/releases/tag/v1.0.2
[1.0.1]: https://github.com/Frog-Movie-Tv/Frog/releases/tag/v1.0.1
[1.0.0]: https://github.com/Frog-Movie-Tv/Frog/releases/tag/v1.0.0
[0.8.1]: https://github.com/Frog-Movie-Tv/Frog/releases/tag/v0.8.1
[0.8.0]: https://github.com/Frog-Movie-Tv/Frog/releases/tag/v0.8.0
[0.7.0]: https://github.com/Frog-Movie-Tv/Frog/releases/tag/v0.7.0
[0.6.0]: https://github.com/Frog-Movie-Tv/Frog/releases/tag/v0.6.0
[0.5.0]: https://github.com/Frog-Movie-Tv/Frog/releases/tag/v0.5.0
[0.4.5]: https://github.com/Frog-Movie-Tv/Frog/releases/tag/v0.4.5
[0.4.4]: https://github.com/Frog-Movie-Tv/Frog/releases/tag/v0.4.4
[0.4.3]: https://github.com/Frog-Movie-Tv/Frog/releases/tag/v0.4.3
[0.4.2]: https://github.com/Frog-Movie-Tv/Frog/releases/tag/v0.4.2
[0.4.1]: https://github.com/Frog-Movie-Tv/Frog/releases/tag/v0.4.1
[0.4.0]: https://github.com/Frog-Movie-Tv/Frog/releases/tag/v0.4.0
[0.3.0]: https://github.com/Frog-Movie-Tv/Frog/releases/tag/v0.3.0
[0.2.0]: https://github.com/Frog-Movie-Tv/Frog/releases/tag/v0.2.0
[0.1.0]: https://github.com/Frog-Movie-Tv/Frog/releases/tag/v0.1.0

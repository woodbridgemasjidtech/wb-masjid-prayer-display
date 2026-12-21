MASJID PRAYER TIMES TV
======================

What this is
------------
A full-screen prayer times page for the masjid's prayer times TV. It is a
separate site and repository from the flyer slideshow
(wb-masjid-tv-display) and does not change it.

The times come straight from the masjid portal. When the times are
changed and approved in the portal (Prayer times page), this TV shows the
new times within about 5 minutes, with nobody touching it.

FILES
  index.html   The display page (you normally never touch this).
  config.json  The portal address and screen settings. You edit this.
  logo.png     The Woodbridge Masjid logo.
  _headers     Tells the TV not to keep old copies of the page.

PUT IT ONLINE (its own Netlify site)
  1. In Netlify: Add new site > Import an existing project > GitHub >
     wb-masjid-prayer-display.
  2. Leave the base directory, build command and publish directory empty.
     netlify.toml in this repository sets them.
  3. Deploy. Rename the link under Site configuration > Change site name,
     for example wb-masjid-prayer-times.
  4. Open that link on the prayer times TV.
  The flyer TV site stays exactly as it is.

WHAT IT SHOWS
  - Today's adhan and iqamah for each prayer, and sunrise
  - A live clock, today's date and the Hijri date
  - The next prayer highlighted, with a countdown to its iqamah
  - This week's Jumu'ah times (on Friday, Jumu'ah replaces Dhuhr)
  - Suhoor and iftar in Ramadan
  - "Tomorrow 6:30 AM" under any iqamah that changes tomorrow

AROUND EACH IQAMAH (Fajr, Dhuhr, Asr, Maghrib, Isha)
  1. One minute before the iqamah, the whole screen becomes a large
     countdown to the iqamah.
  2. At the iqamah it shows "Salah in Progress" on a dark, calm screen:
     10 minutes for Fajr and Isha, 8 minutes for Dhuhr, Asr and Maghrib.
  3. Then it shows the adhkar after salah for 8 minutes, a few at a time:
     Arabic, English meaning, how many times to say it, and the hadith
     or Qur'an reference. Fajr and Maghrib get one extra page.
  4. Then it goes back to the prayer times.
  Jumu'ah is not included, because its time is the khutbah and the
  khutbah length varies.
  To see the whole sequence without waiting, add ?preview=isha (or fajr,
  dhuhr, asr, maghrib) to the link. It starts one minute later.

SETTINGS IN config.json
  "portalUrl"       The portal's address. Change it if the portal moves,
                    for example to https://portal.woodbridgemasjid.com
  "refreshMinutes"  How often to ask the portal for new times (5).
  "salahMinutes"    How long "Salah in Progress" shows for each prayer.
  "adhkarMinutes"   How long the adhkar after salah show (8).
  "screenMargin"    Shrinks everything by this percent on each side if the
                    TV cuts off the edges (4). Use 0 if the TV's picture
                    size is set to "Direct" or "Just scan". For one TV only,
                    add ?margin=5 to the end of its link.

IF THE PORTAL CANNOT BE REACHED
  The TV keeps showing the times it last received (it saves a week ahead).
  It never shows old times as today's: if it has nothing for today it shows
  "Loading today's prayer times" until the portal answers.

SAMPLE TIMES
  While the portal is still the demo, a line at the bottom says "Sample
  times from the portal demo, not yet approved". It goes away by itself
  once the portal goes live.

TROUBLESHOOTING
  Add ?info=1 to the link to see the page version, screen size, margin,
  and when the prayer times were last loaded. The page checks for a new
  version every 5 minutes and reloads itself.

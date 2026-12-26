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

OR PUT IT ONLINE ON CLOUDFLARE (Workers)
  1. In Cloudflare: Workers & Pages > Create > Import a repository >
     wb-masjid-prayer-display.
  2. Leave the build command empty. The deploy command is
     npx wrangler deploy  (the default). wrangler.jsonc in this
     repository tells Cloudflare to publish the page files as they are.
  3. Deploy, then open the workers.dev link on the prayer times TV.

WHAT IT SHOWS
  - Today's adhan and iqamah for each prayer
  - Sunrise and sunset, on their own line above the prayers. The portal
    does not send a sunset time, so sunset is the Maghrib adhan time.
  - A live clock, today's date and the Hijri date
  - The next prayer highlighted, with a countdown to its iqamah
  - This week's Jumu'ah times (on Friday, Jumu'ah replaces Dhuhr
    from the start of the day)
  - Suhoor and iftar in Ramadan
  - A live sky behind the times (see THE LIVE SKY)
  - "Tomorrow 6:30 AM" under any iqamah that changes tomorrow

THE LIVE SKY
  The background follows the day's own times from the portal: first light
  at the Fajr adhan, the sun comes up at sunrise beside the Sunrise time,
  passes over the date, and goes down at sunset beside the Sunset time.
  The sky is fully dark at the Isha adhan. At night the moon takes the
  same path, shaped for that day of the Hijri month. It is a drawing, not
  the real position of the moon, and it does not follow the weather.
  To watch a whole day and night in one minute, add ?sky=demo to the
  link. Only the background speeds up; the times and clock stay real.
  Do not leave ?sky=demo on the TV.

AT SUNRISE
  1. From sunrise, a large banner says "Shurooq in Progress" for 15
     minutes, with a countdown to Ishraq.
  2. Then it says "Ishraq time now" for 15 minutes.
  3. Then the prayer times come back.
  The clock and date stay on screen, and the next iqamah is on the banner.
  To see it without waiting, add ?preview=sunrise to the link. It plays
  over and over in under a minute. Do not leave it on the TV.

AROUND EACH IQAMAH (Fajr, Dhuhr, Asr, Maghrib, Isha)
  1. One minute before the iqamah, the whole screen becomes a large
     countdown to the iqamah.
  2. At the iqamah it shows "Salah in Progress" on a dark, calm screen:
     10 minutes for Fajr and Isha, 8 minutes for Dhuhr, Asr and Maghrib.
  3. Then it shows the adhkar after salah for 8 minutes, a few at a time:
     Arabic, English meaning, how many times to say it, and the hadith
     or Qur'an reference. Fajr and Maghrib get one extra page.
  4. Then it goes back to the prayer times.
  Jumu'ah has its own screen instead (see DURING THE KHUTBAH).
  To see the whole sequence without waiting, add ?preview=isha (or fajr,
  dhuhr, asr, maghrib) to the link. It starts one minute later.

DURING THE KHUTBAH
  When each khutbah starts, the screen goes dim and still and says
  "Khutbah in Progress, Please keep silence". It stays for 40 minutes, to
  cover the khutbah and the salah, and then the prayer times come back.
  To see Friday on any day, add ?preview=jumuah to the link. It shows
  Friday morning for 20 seconds, then the khutbah starting. Do not leave
  it on the TV.

SETTINGS IN config.json
  "portalUrl"       The portal's address. Change it if the portal moves,
                    for example to https://portal.woodbridgemasjid.com
  "refreshMinutes"  How often to ask the portal for new times (5).
  "salahMinutes"    How long "Salah in Progress" shows for each prayer.
  "adhkarMinutes"   How long the adhkar after salah show (8).
  "shurooqMinutes"  How long "Shurooq in Progress" shows from sunrise (15).
  "ishraqMinutes"   How long "Ishraq time now" shows after that (15).
                    Use 0 to leave it out.
  "khutbahMinutes"  How long the khutbah screen shows each time (40).
                    Use 0 to leave it out.
  "screenMargin"    Shrinks everything by this percent on each side if the
                    TV cuts off the edges (4). Use 0 if the TV's picture
                    size is set to "Direct" or "Just scan". For one TV only,
                    add ?margin=5 to the end of its link.

IF THE PORTAL CANNOT BE REACHED
  The TV keeps showing the times it last received (it saves a week ahead).
  It never shows old times as today's: if it has nothing for today it shows
  "Loading today's prayer times" until the portal answers.

SAMPLE TIMES
  While the portal is still the demo it sends sample times. The TV shows
  them like any other times, with no notice on the screen, so check them
  in the portal.

TROUBLESHOOTING
  Add ?info=1 to the link to see the page version, screen size, margin,
  and when the prayer times were last loaded. The page checks for a new
  version every 5 minutes and reloads itself.

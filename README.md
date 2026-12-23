# Virtual Pipe Organ

A free browser pipe organ laid out as a real console: two stop jambs with 240+ drawknobs between them, 5 manuals with thumb pistons, expression shoes, a crescendo pedal, toe studs and a 32-note pedalboard. It also has couplers, tremulants, 8 piston memory levels, rooms, temperaments, WAV recording, Web MIDI and a hymn trainer.

The interface speaks English, German, Dutch, French, Spanish and Japanese (stop names stay as written on the console). Settings has a **large stop knobs (projector)** option for classrooms; on touch screens the buttons and pistons are enlarged.

**Play:** https://virtualpipeorgan.github.io/organ/

Single file (`index.html`), no dependencies. MIDI has three modes, set in Settings:
- **By channel:** ch1 Pedal, ch2 Choir, ch3 Great, ch4 Swell, ch5 Solo, ch6 Echo.
- **One keyboard:** any channel plays the selected manual.
- **Split:** below middle C plays the pedal.

A MIDI pedalboard whose device name contains "pedal" (such as the ORGANPEDAL-32, notes 36–67) always plays the Pedal in one-keyboard and split modes.

Controllers: CC11 expression, CC64 sustain, CC7 volume, CC123 all notes off (that channel only); program change 0–9 selects generals.

## Hymn trainer
Pick a hymn on the music desk:
- **Listen:** the organ plays the melody on the Great.
- **Learn:** each note falls onto its key and waits for you.
- **Play:** notes keep time and are scored Perfect, Good or Miss, with a streak counter, up to 3 stars and a saved best score. Extra wrong keys count against the score.

You can play the tunes on any manual or on MIDI. On phones the keyboard follows the melody, and all manuals slide together from the grip rail.

The melodies are public-domain tunes taken from the MusicXML scores on [Hymnary.org](https://hymnary.org/) and the ABC scores of the [Open Hymnal](https://openhymnal.org/), each of which states that it is public domain. Only the melody is used, not any hymnal's harmonisation.

## Guide and teachers' pack
- [How the organ works](https://virtualpipeorgan.github.io/organ/guide.html): stops, footage, families of tone and hymn registration, each with a ▶ link that opens the organ with those stops.
- [Organ stops list](https://virtualpipeorgan.github.io/organ/organ-stops.html): every stop name on the console explained in plain words, each with a link to try it.
- [Teachers' pack](https://virtualpipeorgan.github.io/organ/teach.html): three 30-minute lessons (ages 9+). A link such as `#h=old_hundredth_bourgeois,tallis_canon` limits the hymn list to those tunes for a class.
- The guide and the teachers' pack also exist in German, Dutch, French, Spanish and Japanese (`guide.de.html`, `teach.fr.html`, …).

## Privacy
No accounts, no cookies, no adverts. Visits are counted with Cloudflare Web Analytics. A few actions (opening a page, the channel a visit came from, start, first note, hymn trainer, challenge, demo, recording, opening Pro, following a payment link) are counted by name only, at most once per visit, as daily totals. Settings, pistons and scores stay in your browser.

## Pro and payments (owner)
- Pro is sold through Stripe Payment Links, with Stripe as merchant of record. The products are Pro at US$12 once, Pro at US$3 a month, and a church licence at US$39.
- The links live in the `SHOP` block at the start of the UI script. After paying, Stripe sends the buyer back to the site with the checkout session id; the licence worker (a Cloudflare Worker at `SHOP.licence`; its source is not in this repository) confirms the payment with Stripe and unlocks Pro for that buyer. Settings → Pro then offers a licence link for the buyer's other devices, and a monthly licence is re-checked once a week.
- `codes` holds SHA-256 hashes of older shared unlock codes, kept so earlier buyers stay unlocked.
- Pro adds piston memory levels 2–8 and saving/loading registration files. Recording and everything else stay free.

New purchases are checked with Stripe by the licence worker. The page itself is public source, so the unlock in the browser still works partly on trust.

`?reset` in the URL clears saved settings.

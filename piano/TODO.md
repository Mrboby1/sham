# Piano Notes: to-do list

Sham's requests in the order they were asked. New requests are added at the bottom of "To do".
Live app: https://mrboby1.github.io/sham/piano/

## To do

1. **Song recognition** (paused on 2026-11-08, "save for later"): recognise the piece being played,
   show its name and continue it. The code is kept in `melody.js`.
2. **Find the classical piece Sham played** and add it to the library. This needs its notes
   ("Copy the notes I played" button) or its name.
3. **Add the 5 pieces that failed to convert**: Chopin Nocturne Op. 9 No. 2, Chopin Minute Waltz,
   Vivaldi Spring, Schumann Traumerei, Joplin Maple Leaf Rag.
4. **Repeats**: play repeated sections twice, as written in the score (now they are played once).
5. **Left hand in play-along**: the left-hand part in red, with its own fingering, so both hands
   can be practised.
6. **Check the fingering on real playing**: Sham reports anything that feels awkward and I fix it.
7. **Falling notes** ("piano keys" view): bars drop onto the keys showing which key comes next and
   how long to hold it, coloured and numbered by finger. *(done 2026-11-08, first version)*
8. **Projector "AR" mode**: project the app onto the real piano so the keys to play light up on the
   physical keyboard. This needs a projector and a full-screen mode that can be lined up with the real keys.
9. **Smooth falling notes at tempo**: notes flow down continuously at the piece's speed, with a
   speed % control and play/pause, and wait when the next note reaches the keys. *(done 2026-11-08)*
10. **Remove the black bar over the keys**: the hand's palm bar hid the tops of the keys. Take it out,
    keep everything else. *(done 2026-11-09)*
11. **Clear "play this key now"**: the key to play now is filled with its finger's colour, with no
    black frame, so it is obvious which exact key it is. *(done 2026-11-09)*
12. **Play-along must move on when the right key is played**: with the pedal or legato, ringing
    notes hid the new one, and a key struck twice in a row wasn't heard the second time. Now each of
    the next keys is followed on its own and a fresh strike of the right key moves on, while wrong
    notes are still ignored. *(done 2026-11-09)*
13. **News "closest to reality" website** (separate project, not the piano app): read news on the same
    story from many sources with different points of view, extract what they agree on (the most likely
    version of reality), and from that write a thesis of what may come next.
    Focus (Sham, 2026-11-09): political events that move money. The news is only the means; the goal
    is to predict what comes next as accurately as possible.
    *(first version live 2026-11-09: https://mrboby1.github.io/sham/news/. Code in sham/news; lead.sham
    updates it every morning, see news/DAILY.md)*
14. **Michael Burry's Palantir short**: how relevant is it today, is it too late to join, is it a
    wrong bet? *(answered in Telegram 2026-11-09)*
15. **Signal: direct market calls** per asset, e.g. "European defence stocks ▼", with how likely and by when. *(done 2026-11-09)*
16. **Signal: trade ideas**: who suffers most directly from each event, and put ideas with an entry
    price, a price target and a stop. Each is scored afterwards on real prices. *(done 2026-11-09)*
17. **Opening a trading account** with the least paperwork. *(answered in Telegram 2026-11-09:
    an Israeli broker app for simple stock trading; Interactive Brokers for puts)*
18. **Add Bach's Toccata and Fugue in D minor** (BWV 565) to the songs. *(done 2026-11-09)*
19. **Add the chords of "Moody Wind" by Anthony Lazaro**: a chord-by-chord song (Songs → Anthony Lazaro):
    the whole chord lights up, right hand + left-hand root, and it moves on when the chord is heard. *(done 2026-11-09)*
20. **"Moody Wind" as notes (the melody), not chords** (Sham, 2026-11-09). No sheet music or MIDI of the
    melody exists online (only chord charts). Needs an audio of the melody from Sham (a voice note of it
    played or sung, or the song file) to transcribe, or Sham records it with "Record my own".
21. **6 facts about the Egyptian revolution** (2011). *(answered in Telegram 2026-11-09)*
22. **Add "הילדה הכי יפה בגן" ("The prettiest girl in the kindergarten", Yehudit Ravitz)** (Sham, 2026-11-10).
    A protected song: it can't go in the public library on the site, only into Sham's own songs.
    Plan: Sham plays it in "Record my own", or sends a voice note that I turn into notes and add to Sham's
    songs with a private link (needs a small "add this song" link feature; the same route serves #20).
    *(Private songs built 2026-11-10: private.json is encrypted and only opens on a phone that used the
    key link once. Waiting for the notes: the sheet music is sold on pianostudio.co.il, ₪22.70.)*
23. **Block the site for everyone but Sham** (Sham, 2026-11-10). *(dropped by Sham the same minute;
    the private songs above do the job for protected songs)*
24. **"Recognise the sound": an ear-training tab** (Sham, 2026-11-10). A deck of cards, turned over one by
    one; each card is one of three games: (1) play the note shown on the staff, (2) the app plays a note
    and you play it back, (3) the app plays a short melody and you repeat it. A separate tab on the site.
   *(done 2026-11-10, first version: the "Ear" tab, ear.html. 12 cards per deck, Easy/Medium/Hard, the
   three games can be switched on and off, answers by mic or by tapping the keys)*
25. **Ear tab: "how do I know which octave the note is?"** (Sham, 2026-11-10). Read cards on Easy and
    Medium accept the note in any octave and then name the exact key; Hard still asks for the exact key.
    Middle Do (Do4) is marked on the keys, and each card says where its clef sits relative to middle Do.
    *(done 2026-11-10)*
26. **"Play back" cards: say if what I played is too high or too low** (Sham, 2026-11-10). Since any
    octave counts, it's measured from the nearest octave of the right note, e.g. "Too high: go down 2 half-steps".
    *(done 2026-11-10)*
27. **Louder sound on the website** (Sham, 2026-11-10). *(done 2026-11-10: notes about 3x louder on the
    Piano tab and 2.5x on the Ear tab, with a soft limiter so chords don't crackle)*
28. **Ear tab, round 2** (Sham, 2026-11-10): (a) the deck never ends, no 12-card limit; (b) a usable
    sideways/wide layout; (c) high/low shown only as a ▲ or ▼ arrow (which way to go); (d) the Piano/Ear
    tabs always on screen. *(done 2026-11-10: the Ear page fits one screen with no scrolling. Sideways, all
    settings sit in one top row and the card gets the full width. On the Piano page the header with the
    tabs sticks to the top while scrolling.)*
29. **Can't reach the Ear tab from the Piano page held upright** (Sham, 2026-11-10): the "Tuned to your
    piano" badge squeezed the tabs until "Ear" was cut off. *(done 2026-11-10: the tabs keep their full
    size and the badge moves to its own line)*
30. **"Improve the site as you see fit"** (Sham, 2026-11-10, while away): beginner exercises, beginner
    songs, separate difficulty levels for songs and exercises; "remember I have both hands".
    Restore point before the changes: git tag `restore-2026-11-10` in the publish repo.
    *(done 2026-11-10: the Songs list has Songs / Exercises and All / Beginner / Middle / Advanced, with a
    coloured dot per level. 20 exercises (five-finger positions, hands separately and together, first
    chords, scales, arpeggio, Hanon, chromatic) and 14 easy songs with rhythm, 3 of them for both hands; 9 exercises are for both hands.
    Play-along now follows both hands: notes played together are one step, and the hand picture turns
    into a left hand for the left hand's notes. Source: tools/make_lessons.js -> lessons.json)*
31. **Michael Burry buying Alibaba (and JD.com?), Chinese tech; and shorting NVDA** (Sham, 2026-11-10):
    check the facts, what to do right now, and the risk. *(answered in Telegram 2026-11-10: Burry sold all his
    Alibaba in Q2 and moved it into JD; don't short NVDA stock right after a 10% scandal drop with earnings
    next week; at most a small put spread, and JD only after its Nov 12 earnings or in halves)*
32. **GameStop calls?** (Sham, 2026-11-10): Ryan Cohen owns about 9% and runs it alone; about $9B cash including
    4,710 bitcoin; if US stocks crash, GameStop's cash lets it profit. Do calls make sense, and how long could it take?
    *(answered in Telegram 2026-11-10: about half of the "cash" is now $4.9B of eBay shares plus bitcoin, which fall
    in a crash; calls lose in a crash and expire before a 2-5 year payoff; shares or small Jan 2028 calls instead)*
33. **Big market moves expected tomorrow (Nov 11)?** (Sham, 2026-11-10): any reason for a big jump somewhere.
    *(answered in Telegram 2026-11-10: nothing scheduled (Veterans Day, bonds closed, small earnings); the jump
    risks are headlines: a US-Iran ceasefire or news on the Nvidia/Huang investigation; JD Thursday, NVDA next week)*
34. **NVDA calls two weeks out?** (Sham, 2026-11-10).
    *(answered in Telegram 2026-11-10: earnings Nov 17 after the close fall inside the 2 weeks; calls are expensive
    (panic + earnings) and lose that extra price after earnings; if at all, a Nov 27 call spread 170/190, about 1% of the account)*
35. **What does the Signal forecast say about all this?** (Sham, 2026-11-10). *(answered in Telegram 2026-11-10:
    NVDA 55% to lag the S&P by Nov 30, puts only on a bounce to 200-210 (not triggered yet); chips 55% up; Trump-Xi
    meeting 88% = tailwind for JD; no GameStop forecast; no track record yet. Corrected my earlier "NVDA call came true")*
36. **A list of actions: what to do with which stock** (Sham, 2026-11-10). *(sent in Telegram 2026-11-10: buy JD after
    Nov 12 earnings, GME shares, optional NVDA Nov 27 170/190 call spread, Signal's puts-on-a-bounce for NVDA, PLTR,
    CCL, LHA, LDO; don't short NVDA stock, skip Alibaba and short-dated GME calls)*
37. **Two AIs debate each item on the action list (#36) and how to act; a third judges their mistakes and
    gives the decision** (Sham, 2026-11-10). *(done 2026-11-10: bull and bear debated 2 rounds with web checks, the judge
    decided: JD 1% now + up to 2% after earnings Nov 17; GME 1%; skip NVDA calls, PLTR, Lufthansa, Leonardo;
    NVDA put spread only after earnings at $200-210; CCL put spread 0.5%. Caught: JD date was wrong, Cohen ~$97M not $200M,
    GameStop's BTC is pledged, the 5 put bets were one correlated bet)*

38. **Spark Meitav (sparkmeitav.ordernet.co.il): where do I get an API key?** (Sham, 2026-11-11).
    *(answered in Telegram 2026-11-11: no official API or key; Spark logs in with username + password and uses a
    temporary token. Unofficial tools: ordernet (PyPI), spark-ordernet-mcp (read-only), ordernet-api (npm).
    Offered to set up the read-only one; waiting for Sham)*

39. **A bot of ours connected to Sham's Meitav account that executes orders** (Sham, 2026-11-11): find out how.
    *(answered in Telegram 2026-11-11: Meitav has no API and its terms ban scraping/reverse engineering; Spark has an
    undocumented SendOrder call that no public tool uses; US stocks at Meitav run on ViewTrade, not Spark. Suggested
    Interactive Brokers' official API (paper account first, limits, every order confirmed on Telegram) or a Meitav
    "semi-bot" that prepares orders for Sham to click. Waiting for Sham's choice)*

40. **"Let's get on a call"** (Sham, 2026-11-11). *(answered in Telegram 2026-11-11: bots can't take calls; voice notes
    back and forth instead, or call Gabi. "How do we get on a call?": a real call would need a phone bridge (e.g.
    Twilio number + Deepgram + a synthetic voice), a project with costs that needs Gabi's OK.
    "What about Discord?": possible and free; a bot in a voice channel + Deepgram + a synthetic voice, a few seconds'
    delay, about a day to build. Asked Gabi to approve)*

41. **Set up Discord voice calls with lead.sham** (Sham, 2026-11-11, "Ok let's set up"): a Discord bot in a voice
    channel; Deepgram hears (speech to text) and speaks (Deepgram's voice), and lead.sham answers. Code in sham/voice.
    *(built 2026-11-11: sham/voice/discord (server.mjs, README.md); hearing and the voice tested with Deepgram.
    Waiting for: the bot token (save-token.ps1), the bot added to a Discord server, Sham's and Gabi's Discord ids in
    access.json, and Gabi restarting with start-sham-trader.ps1 -Voice. English voice only. lead.gibbs did the Discord setup the same day:
    bot lead.sham#1572, server "Sham Trader" (voice channel General), token saved encrypted, Gabi allowed; the bridge
    logs in fine. Left: Sham joins the server (invite sent in Telegram) and Gabi restarts lead.sham with -Voice)*

42. **Postal code (מיקוד) for Golda Meir 32, Holon** (Sham, 2026-11-11). *(answered in Telegram 2026-11-11: 5845431, from the
    Israel Post zip lookup)*

43. **Interactive Brokers sign-up: what goes in the tax number (TIN) field?** (Sham, 2026-11-11). *(answered in
    Telegram 2026-11-11: no Tax Authority login needed; an Israeli's TIN is the Teudat Zehut number. Tick "I have a
    Tax Identification Number", type the ID, leave the "no TIN" reasons empty, tax country Israel)*

44. **Pivot the piano app: whistle a tune and it turns it into piano notes** (Sham, 2026-11-11). *(done 2026-11-11:
    the Whistle page is now the home page (index.html; whistle.js, whistle-core.js, test_whistle.js). Whistle or hum
    live, or upload a recording; it finds your own tuning, cleans the pitch line into notes, moves them down into the
    piano's middle (octave - / +), plays them back, copies them, and saves them to your songs with a link to practise on
    the Piano page. The old Piano page moved to piano.html; Piano and Ear stay as tabs)*

45. **Whistle page: the Stop button doesn't work** (Sham, 2026-11-11). *(fixed 2026-11-11: a second tap while the
    iPhone was still asking for the mic started a second microphone that Stop didn't stop. Now "Starting…", and any tap
    cancels)*

46. **Whistle page: notes come out all wrong; tell loudness apart from notes** (Sham, 2026-11-11, with a whistled
    Toccata in D minor as the test recording). *(fixed 2026-11-11: quiet notes are no longer thrown away; louder/softer
    never makes a new note, only a stop of the tone does; fast slides between notes are left out; each note's pitch is
    the median of the whole note; the whistler's tuning is followed as it drifts. New Key ♭/♯ control to move the tune
    into the key you meant. On Sham's recording: E F C♯ D comes out exactly; ornaments and fast runs are still rough)*

47. **Whistle page: save each note's real length, not all the same length** (Sham, 2026-11-11). *(done 2026-11-11:
    saved whistles keep when each note started and how long it was held (beats/durs at 60 bpm); the Piano page plays and
    draws them with those lengths. The note list shows each note's length as a bar. Tunes saved before this have no
    lengths: save them again)*

48. **Whistle page still misreads: record a voice note while whistling and decipher that instead of live** (Sham,
    2026-11-11). *(done 2026-11-11: the mic is also recorded; on Stop the whole recording is analysed offline, the same
    way as an uploaded file, and replaces the live preview. New "My whistle" button plays the recording back to compare.
    Tried shorter analysis windows for fast runs: no clear gain on Sham's Toccata, kept the 43 ms window)*

49. **Piano practice: the falling tiles confuse me, only highlight the note to play next** (Sham, 2026-11-11).
    *(done 2026-11-11: falling tiles and their Pause/Speed bar turned off (SHOW_ROLL = false in app.js), and the keyboard
    lights only the next key (all keys of a chord). The finger hand and the "next" chips above the keys stay)*

50. **Ear is too simple: add a bunch of exercises to each category; don't repeat exercises unless I choose to** (Sham,
    2026-11-12). *(done 2026-11-12: ear-exercises.js. Read: treble, bass, ledger lines, sharps, two notes, phrase, chord.
    Play back: one note, low notes, from Do, the higher one, the lower one, two notes, chord. Melody: steps, jumps,
    scale run, black keys, name that tune (20 public-domain openings). Done exercises are remembered per level on the
    phone and never dealt again; "Do again" on a card repeats it, "Start over" forgets them. Easy has ~300, Medium
    thousands)*

51. **Add the Habanera (Carmen, Bizet) to the songs** (Sham, 2026-11-12, after Sham played it and asked me to name it).
    *(done 2026-11-12: vocal melody + the habanera bass line, typed in (not on Mutopia); public domain)*

52. **Two sets of notes for each song: right hand / left hand** (Sham, 2026-11-12). *(done 2026-11-12:
    tools/make_hands.py takes the left hand from each piece's MIDI (lowest part, lowest note per onset; the Toccata
    uses the left-hand manual; Canon in D gets Pachelbel's ground bass). All 19 pieces in songs.json have one. While
    practising: Right / Left / Both buttons (remembered); Both = every key starting at the same moment is one step,
    with fingering for each hand. Traditional tunes (melody.js) and My songs are still one hand)*

53. **Bring the falling tiles back, coloured by the finger that plays them** (Sham, 2026-11-12). *(done 2026-11-12:
    tiles on again, each in its finger colour with the finger number (pink thumb, orange index, green middle, blue
    ring, purple little), and a "Falling tiles" on/off button next to Right / Left / Both (remembered). The
    keyboard still lights only the next key)*
54. **Swipe the falling tiles up to go back to notes I missed** (Sham, 2026-11-12). *(done 2026-11-12: drag the
    waterfall up to rewind, down to skip ahead; the tiles follow the finger, and the note left on the "now" line
    becomes the next one to play, lit on the keyboard)*
55. **Add the Turkish March** (Sham, 2026-11-12). *(done 2026-11-12: it was already in the library as "Rondo alla
    Turca" (Mozart, right + left hand). Pieces now show their other names, "Rondo alla Turca (Turkish March)",
    and search finds them by those names too: Turkish March, Für Elise, A Little Night Music, Sonata facile,
    Cradle Song, Peer Gynt, La primavera, Dreaming)*
56. **Raise the play line so the note just played stays visible as a reference** (Sham, 2026-11-12). *(done
    2026-11-12: the "now" line sits about a quarter of the waterfall above the keys; the last note played stays
    below it, clearer than older ones, so you can see where the hand was before the next jump)*
57. **A trading bot working before market open** (Sham, 2026-11-15; next open Mon 2026-11-16, 16:30 Israel).
    *(asked in Telegram 2026-11-15: fake or real money; is the IBKR account approved; SPY 0DTE like the existing
    paper bot or Signal's stock ideas. Warned the SPY strategy lost money over 59 days of testing. 2026-11-15 16:00:
    Sham's IBKR account is open, sending a ₪2,000 deposit. Warned about 0DTE risk at that size and the US 3-day-trades
    rule under $25k; proposed a week on IBKR paper first. Waiting for: paper first? SPY 0DTE or Signal's ideas? 2026-11-16: Sham asked where to get an API key.
    Explained IBKR has none: the bot connects to IB Gateway on this PC (Linux Mint) after Sham logs in; make a
    paper account in Client Portal first. Asked whether to install IB Gateway. Sham: "install" -> IB Gateway 10.50
    in ~/Jts/ibgateway/stable, ib_async 2.1.0 in sham-venv. Sham: no paper, going live. Logged in live (port 4001);
    read-only check OK (funded, no positions, cash account). Bot NOT trading; waiting for strategy
    choice (SPY 0DTE or Signal's ideas) and Sham's "go". 2026-11-16 16:37: Sham: "let the bot try his strategies,
    don't limit him" -> `sham live` started in PAPER mode ($10k fake, SIA on), log data/logs/live-2026-11-16.log;
    trades reported to Telegram. Real-money hookup to IBKR only after paper results and an explicit OK. 2026-11-17 11:11: Sham:
    "real money", no fixed strategy, "let the bot assess how to make the most money the fastest". A lead.sham on
    Gabi's Windows PC (which lacks the Linux setup) answered from stale notes; corrected. Needs lead.sham back on the
    Linux PC; real trades also need Read-Only API unticked. Proposed: Sham approves each trade, ₪200 cap, ₪300 day stop)*
58. **Easy songs with both hands, and arpeggios, to practise joining the hands** (Sham, 2026-11-15). *(done
    2026-11-15: a "(both hands)" version of every easy song (11 now): the left hand plays one bass note per bar and
    stays in one place (C / F / G, or G / C / D under low tunes). New exercises: 11-13 Arpeggios C, F, G, Am (right,
    left, hands together) and C major arpeggio 2 octaves (left hand; hands together). Two-hand steps now remember
    which keys are the left hand's, so a left hand reaching middle C and above is labelled right)*
59. **Sheet music in my face: hide everything above the falling tiles, and hide the URL bar** (Sham, 2026-11-15,
    with a screenshot). *(done 2026-11-15: "Sheet view" while practising (on by default, remembered): the header,
    buttons, speed and title are hidden; a slim bar keeps the song and progress, Listen, Full screen (where the
    browser allows it) and Controls (brings everything back). The staff returns as a page of the coming notes with
    finger numbers, the last played on the left. The URL bar: Safari on iPhone doesn't let a page hide it; Add to
    Home Screen opens the app without it)*
60. **Scroll down to hide the controls and make what's below bigger; no text** (Sham, 2026-11-15, with a
    screenshot). *(done 2026-11-15: sideways, the page is one screen plus the controls tall and snaps; scrolling
    down leaves the staff and keys (or sheet, tiles and keys while practising) filling the whole screen. The help
    texts are gone sideways (Tap Listen…, Middle C…, Left/Right, the Tune column, "Notes you play appear here"))*
61. **A chord practice mode: random chords one after another, no checking** (Sham, 2026-11-15). *(done 2026-11-15:
    new Chords tab (chords.html): a big chord name, its notes spelled properly, "Next:" preview, and the keys on a
    C3-C6 keyboard in finger colours with numbers (left hand: the root in red). Moves on every 2-15 seconds or on a
    tap; never the same chord twice in a row. Choose Major, Minor, Dim, Sus4, Sus2, 7, Maj7, m7; white-key roots or
    all 12; inversions (right hand) on/off; C D E or Do Re Mi; sound on/off. Settings hide while it runs)*
62. **Stop checking notes by ear; tiles keep falling until the next sound** (Sham, 2026-11-15: "I'm encountering too
    many errors"). *(done 2026-11-15: "Any sound moves on" (on by default, button next to Sheet view): while
    practising, every fresh sound the mic hears moves the piece one step, whatever note it was; the tiles fall to
    the line and wait for the next sound. Turn it off for the old right-note checking. Tested with a simulated mic:
    10 sounds = 10 steps)*
63. **Make the piano keyboard picture smaller, more room on the page** (Sham, 2026-11-15). *(done 2026-11-15:
    sideways the keys take 28% of the screen (24% while practising, was 34-55%); upright 150px (was 190px); the
    Chords page keyboard 20-23% (was 26-30%). The staff, sheet and falling tiles get the room)*

## Done

- Whistle to Notes home page: whistle, hum or upload a recording, get clean piano notes, play, save and practise them

- 88-key keyboard, listening through the mic, note names (C D E / Do Re Mi), grand staff
- Widescreen layout with all 88 keys always on screen
- Classical library: 18 complete pieces + 12 traditional tunes + "Record my own"
- Lock onto a piece, clear with the lowest key (A0)
- "Tune to my piano" (room noise + this piano's tuning)
- Songs tab and play-following: only the right note moves on, wrong notes are ignored
- Left-hand notes shown in red
- 4 next keys numbered (finger or play order)
- Finger numbers for every note, worked out per piece
- Floating hand over the keyboard, a colour per finger, black frame on the key to play now
64. **NVDA earnings tool: get the result as soon as it's posted, read it, buy or sell** (Sham, 2026-11-16; NVDA
    reports Tue 2026-11-17 after the close, ~23:20 Israel). *(planned: watch NVIDIA press releases + SEC filings, parse
    revenue / EPS / guidance vs consensus + first after-hours move, then a limit order: NVDA shares on a beat, an
    inverse NVDA fund on a miss, nothing if mixed. Asked Sham: real or paper and how much; automatic or ask first;
    untick Read-Only API for real money)*
65. **The bot follows up on each exit: was selling a good or bad decision?** (Sham, 2026-11-16). *(done 2026-11-16:
    bot/exit_review.py checks the sold option at +5/+15/+30/+60 min and at the end of the day, logs REVIEW lines
    (GOOD EXIT / SOLD TOO EARLY / ABOUT THE SAME, with what holding would have made) and saves data/exit_reviews.json.
    Also: paper bot on a $100 all-in mission today (`sham live --sizing all_in`); `sham reset --cash` now works)*
66. **Crypto day-trading bot: BTC/USD or SOL/USD at 10x, short 10-minute plays when it sees a good chance**
    (Sham, 2026-11-21). *(asked first: warned 10x = liquidated by a ~9% move, fees/funding hurt short trades, most
    leveraged short-term traders lose. Proposed steps: 1) backtest on 1-2 years of 1-minute data with fees, stop if no
    edge; 2) two weeks paper; 3) small real money (~$100) with stop-losses and a daily loss limit, on crypto perps
    (Bybit / OKX / Hyperliquid API). Sham OK'd step 1 on 2026-11-22. Backtest done 2026-11-22 (sham/crypto/backtest.py, Binance 1m perps, Nov 2024-Oct 2026, 10x, 0.05% taker fee, 0.02% slippage, funding, liquidation; train year 1, test year 2): 6 strategy types x 22 settings x 9 stop/target pairs x BTC+SOL = 396 runs. 0 made money in the test year, 1 made money in the train year (SOL fade after 8-sigma shock, +0.02%/trade, 109 trades) and lost 29% in the test year. Even before fees, no setup beat ~0.01% per trade, while costs are ~0.12% per trade (=1.2% of margin at 10x). Random entries lost ~80% a year at 10% margin per trade. Verdict: no edge; stopped at step 1 as planned. Asked Sham whether to stop or try slower trades)*
67. **"Big Short" plays: high-reward bets on an AI-bubble crash** (Sham, 2026-11-22). *(sent ideas with Friday prices
    from Yahoo: far-out long-dated puts, e.g. NVDA ($125.5) $75 put June 2027 ~$385 (3x at -50%, 9x at $40), $90 put
    ~$700; ORCL ($101) and CRWV ($39.5) puts as the AI-debt angle. Warned: likely total loss of premium, ~1 contract max
    with ~$550, needs IBKR options permission. Asked if Sham wants one picked with an exact order to place themselves. Sham then asked "maybe crypto": sent IBIT (BTC ETF, BTC ~$61k) June 2027 calls ($50 ~$96, $66 ~$29) and puts ($21 ~$91), MSTR $40 put ~$457. Asked which direction Sham believes in)*
68. **Price quote + execution steps for a facade stone job (Haifa client, via WhatsApp screenshots)** (Sham,
    2026-11-27). *(done: fire-damaged corner, up to 10 stones 30x100 to replace by rope access. Sent summary + quote
    ~₪7,500 + VAT (labour ~₪5,000, stones ~₪1,500, anchors/adhesive ~₪500, travel ~₪500) and a ready-to-send Russian
    quote with 7 steps; questions to ask: floor/roof access, cracked vs stained, close-up photo)*
69. **Price quote for a balcony concrete repair (from a video)** (Sham, 2026-11-28). *(done: balcony overhang with
    spalled concrete, exposed rusted rebar, long crack. Sent quote ~₪3,500 + VAT (range ₪2,800-4,500): labour ~₪2,500,
    materials ~₪600, paint ~₪400; 8 steps from chipping out to finding the water leak; engineer first if the steel is badly
    corroded)*
70. **Check a gold 4h breakout rule from a post** (Sham, 2026-12-01). *(done: buy the next candle when a 4h close beats the
    last high, stop 1.5×ATR, target 4× stop, 1% risk. Tested on 2y of 4h gold futures (Jul 2024-Nov 2026): 88 trades, 26% wins,
    +0.27R avg, +24% at 1% risk, max DD 10.5%. But random long entries with the same stop/target averaged +0.36R: the profit
    comes from gold's bull run (+53%), not the signal. The "since 2003" test is mostly a test of gold going 350→3,600)*
71. **Where to learn a mentalist name-guessing trick** (Sham, 2026-12-01). *(done: center tear (Corinda's 13 Steps,
    YouTube), WikiTest / Inject apps, Penguin Magic; free binary name-cards method. Follow-up: the effect they mean (write on a card, they say the name, card shows it) = swami / nail writer or Boon writer. Then: written BEFORE they named it = psychological force + outs, multi-out card, card switch, or pre-show info)*
72. **Quote for a pink 5-storey building: 5 circled balcony-edge defects + white "after" mockup** (Sham, 2026-12-01,
    2 photos, no text). *(done: read as "fix the spots and repaint the front white". A) spot repairs only ~₪4,000 + VAT;
    B) repairs + repaint front facade ~250 m² white, rope access ~₪19,000 + VAT (range ₪15-24k). 7 steps; asked: front only
    or all sides, close-ups of the spots, roof access. Offered a Hebrew client version. Follow-up: with a boom lift (במת הרמה) ~₪29,500 + VAT (₪25-34k): lift ~₪12k for 7 days incl. transport. Then sent a ready-to-send Hebrew client quote at Sham's price ₪63,000 + VAT (30/40/30 payments, 2y warranty, 30-day validity))*
73. **Why haven't bridged funds arrived (BNB tx 0xfd3b…057f, "wormhole")** (Sham, 2026-12-03). *(checked: not Wormhole,
    MetaMask mobile bridge via Bridgers, 1.07 BNB → ~8.397 SOL to FjKkm7…xjnD8, sent 10:20 UTC. At 10:30 Bridgers status
    "wait_exchange_push" (deposit received, payout pending, ETA 10 min). Order 2chhy0hr_qgr9_cima_91ry_wb9p8mc14p9l. Told: wait
    up to 1h, then MetaMask/Bridgers support. Completed 10:37 UTC (receive_complete), told Sham with solscan link)*
74. **Is the Unfoun phone (theunfoun.com) real + competitors** (Sham, 2026-12-03). *(done: domain registered 2026-10-23
    but claims 7,200+ customers, no independent reviews, fake countdown = dropshipping store; phone looks like a rebadged
    Qin F22 Pro. Advised card/PayPal if buying; alternatives: Qin F22 Pro on AliExpress, Mudita Kompakt, Light Phone III,
    Nokia 2780 Flip. Follow-up: needs MetaMask/WhatsApp/Waze → Qin F22 Pro global (Play Store) or Minimal Phone; not Mudita, Light, Nokia; free option Olauncher)*
75. **Why is BTC down** (Sham, 2026-12-03). *(done: $52.8k, -11.8% 24h, lowest since Aug 2024. Causes per CNBC/FXStreet/
    Bitcoin Magazine: NSA post-quantum warning, Fed hike bets, ~$6.2B Nov ETF outflows, whale selling + long liquidations.
    "What's the move?": no chasing shorts, no leverage, DCA in 3-4 weekly parts through next week's Fed if long-term bullish,
    short/puts only on a failed bounce to ~$57-60k; plan for their 8.4 SOL (~$537 at $64) at -20%. Then "if P=NP we're all fucked": explained P=NP vs quantum/Shor, timeline, BTC can upgrade, exposed old addresses)*
76. **BTC limit-buy entry range + MetaMask perps → USDC** (Sham, 2026-12-03). *(done: BTC $51.4k. Supports $49-50k (Aug 2024
    low), weak $45k, $42-44k (early-2024 base); resistances $54-55k, $57-58k, $60-62k. Example ladder 40% $50k / 30% $46k /
    30% $42.5k, reassess on a daily close < $42k. Perps: close positions → Perps → balance → Withdraw, $1 fee, arrives as
    USDC on Arbitrum; needs ~$1 ETH on Arbitrum for gas)*
77. **Last 16h in tech/AI re cryptography** (Sham, 2026-12-03). *(done: NSA "Immediate Actions to Push Toward Post-Quantum"
    advisory after private AI-company disclosures; joint Big Tech statement urging NIST PQC adoption; BTC -11%; Coinbase's
    Lindell skeptical; Quantum X Labs hype PR. Background: Anthropic 30 Nov theoretical quantum attack on ML-KEM/ML-DSA,
    "galactic" inefficiency, not RSA. Follow-up "who is NSA": explained role, SHA-256, Dual_EC caveat)*
78. **Why is the Discord bot off + what is a quantum computer** (Sham, 2026-12-03). *(Discord: voice bridge only loads
    with start-sham-trader.ps1 -Voice; the 00:55 restart ran without it. Gabi asked whether to make -Voice default (pending).
    Quantum: plain-language explainer sent)*
79. **BTC 4x long position screenshot** (Sham, 2026-12-03, MetaMask perps). *(long 0.0494 BTC @ $52,988, margin $710,
    liq $40,323, +$60 at $54,258. Advised auto-close: SL $49,300 (~-$180), TP $57.5k (~+$220) or split $57.5k/$60k
    (~+$290); move SL to entry once > $56k; Fed next week. Follow-up: $100 hedge short liq at $57k = ~16x, but Hyperliquid
    nets per coin per account (would just shrink the long); hedge only via 2nd account or ETH short at <=5x; recommended stop instead. "What else is the play": manage existing exposure (stop $49.3k, half TP $57-58k, spot limit
    buys $50k/$46k/$42.5k, watch daily close > $58k vs < $50k, Fed + NSA headlines), no new leverage)*
80. **Find the Anthropic quantum/cryptography paper** (Sham, 2026-12-03). *(done: github.com/anthropics/formal-math
    lattices/papers, 4 PDFs from 30 Nov; main = 01 "Galactic quasi-polynomial quantum algorithms for integral and module
    lattices"; rebuttal arXiv 2612.02416; Tenable FAQ. Follow-up "new decryption algo?": no, theoretical quantum algorithm,
    galactic constants, no usable tool. Then "what is a lattice": plain explainer; public/private key via LWE toy example mod 97 (s=3))*
81. **Comedy venue tonight in Tel Aviv** (Sham, 2026-12-03, asked 21:14 local). *(done via Tickchak: 21:30 "Osim Tzchok"
    marathon (Comedy Bar), 21:30 Reshef Levi (Beit Tzioni Amerika); 21:00 Erez Birnbaum (Stand Up Factory), Udi Kagan
    (Beit HaChayal) already started. English: Shabbos Night Live Sat 5 Dec, Comedy Bar English open mic Sun 21:30. Follow-up: marathon ₪95, Daniel Frisch 1, ~1.5-2h (estimate), late entry
    usually between sets; repeats Thu 10 Dec)*
82. **Find a crypto funded-trader account (prop firm)** (Sham, 2026-12-03). *(done: HyroTrader (Bybit prices, 80-90%),
    Breakout (Kraken/Payward-owned), Crypto Fund Trader (since 2022); explained challenge model, fail rates, simulated
    payouts, drawdown limits vs their current sizing; suggested smallest challenge at Breakout/HyroTrader)*
83. **Sham (Dec 4, 13:43 UTC):** "How do I know what time it is". Answered: 15:43 Israel / 08:43 NY / 13:43 UTC, check the phone clock; US stocks open 16:30 and close 23:00 Israel time, crypto 24/7. Asked whether they meant a market session or timezone.
84. **Sham (Dec 4, 23:43 UTC):** "Bitcoin at 40k what did I miss?" Checked Binance: low $42,000 at ~23:00 UTC, now ~$45.8k. Explained: first break < $50k since 2024, AI/quantum encryption fear after NSA "recent discoveries" statement, weak payrolls, AI-stock slide, ETF outflows, possible Fed hike, StanChart target cut to $60k, liquidation cascade 48k -> 42k. Flagged their 4x long (#79, liq $40,323): out at ~-$180 if the $49.3k stop was set, else ~-$355 and liq ~12% away; told them to check now and add a stop ~$43.5k or halve it, don't add margin.
85. **Sham (Dec 4, 23:45 UTC):** "When they increase the lending rates, expect markets to lose money?" Explained: usually yes for risk assets (pricier borrowing, higher safe yields, stronger dollar, leverage unwinds), but surprise is what matters: expected hikes get priced in early (sell the rumor, buy the news); bigger hike or hawkish tone means another drop, pause or dovish tone means relief. Next week's Fed: watch the chair's tone; avoid high leverage into the decision.
86. **Sham (Dec 5, 02:33-02:50 UTC):** $200k prop-firm account to long BTC for months; then "long hugely on the bottom" with small funds (4,000 ILS bank, $1,000 crypto: $800 BNB + $200 USDC). Answered the prop part (msg 516: fee ~$999-1,399, 4-5% daily / 6-10% max loss, ~1 BTC max size, spot usually better for multi-month). The "long hugely" follow-up (msgs 517-520) got no reply because the session was restarted. *(open)*
87. **Sham (Dec 6, 21:34 UTC):** "Tell me about bitcoin quant safe transaction tested today". Reply was cut off mid-send. *(not answered in full)*
88. **Sham (Dec 7, 11:14 UTC):** "Are we at a strong confirmation the bear bottom is behind us? BTC". Answered (msg 558): not confirmed. Low $40.8k Dec 5, higher low $42.9k, now ~$47.7k; thin weekend volume, still below breakdown zone $50.8-53k, Fed this week. Confirm = daily close > $51-53k holding 2-3 days on rising volume; invalidation = lose $42.9k.
89. **Sham (Dec 7, 11:32 UTC):** "We could see another opportunity after the weekend spike is adjusted". Agreed (msg 560): pullback zones $46-46.5k / $44-45k / $42.9k (must hold), laddered limits, stop < $42.5k; a daily close > $51k = confirmation, buy strength instead. Fed this week.
90. **Sham (Dec 7, 11:33 UTC):** "Is there a chance this doesn't go back but instead jumps to 50". Answered (msg 562): yes, only ~5% away, short squeeze possible; signs = Monday US session holds > $47k, dips bought, rising volume. Hedge both ways: 1/3 size now, rest on limits at $46k / $44.5k, add on daily close > $51k; stop < $42.5k.
91. **Sham (Dec 8, 07:20 UTC):** "Which chesterfield tabaco has a chocolate scent". Answered (msg 564): no known chocolate Chesterfield (flavored cigarettes banned in most places); chocolate notes come from cocoa in regular blends, chocolate pipe tobaccos (Cornell & Diehl Chocolate Cavendish, Sutliff Chocolate Supreme) or other brands' cigarillos/RYO; asked for a photo of the pack.
92. **Sham (Dec 8, 07:45 UTC):** "Fed will lower rates, what might happen then". Answered (msg 566): cuts usually bullish (cheaper money, weaker dollar, lower yields); 3 scenarios: surprise cut = strong pump toward $51-53k, expected cut = spike then sell-the-news dip, cut on weak economy = recession-fear drop first. Chair's tone matters; 5-10% swings around the decision, no high leverage, stop < $42.5k.
93. **Sham (Dec 8, 07:47 UTC):** "Why are you still bearish?" Answered (msg 568): not bearish, cautiously bullish; agreed on direction, cautious only about big leverage before a reclaim of $51-53k.
94. **Sham (Dec 8, 07:54 UTC):** photo, asked where it was taken from metadata. Not answered.
95. **Sham (Dec 8, 08:25 UTC):** "What if we followed CVD on bitcoin?" Computed Binance spot CVD (4h, from taker-buy volume): crash Dec 4-5 CVD +5.7k -> -1.8k BTC; bounce Dec 6-8 price 44k -> 47.6k while CVD fell +0.5k -> -6.6k (divergence: fading bounce or limit-buyer absorption). Use: price holds + CVD turns up = long; break < $46k with falling CVD = buy $44-45k. Offered alerts when it flips. *(waiting on Sham)*
96. **Sham (Dec 8, 08:27 UTC):** "Can you be on top of that and signal me" (CVD alerts). Built sham/tools/cvd_watch.py: polls Binance spot 1h candles every 5 min, fires once and exits on a 12h CVD regime flip (+/-300 BTC hysteresis) or an hourly close into a new zone (<42.5k stop / 42.5-46k dip-buy / 46-51k range / >51k breakout); state in tools/cvd_state.json. Runs as a background task; lead.sham relays each signal to Telegram and re-arms. Start: regime=sell, zone=46-51k, close $47.6k. Told Sham (msg 573). *(active)*
97. **Sham (Dec 8, 08:32 UTC):** Reel screenshot of a bar's power-bank rental station, "find me where this is manufactured". Answered (msg 575): generic Shenzhen-made 8-slot shared power-bank kiosk; suppliers on Alibaba (Shenzhen Wocharge ~$230, Bajie/Guangzhou Zubajie, EMCC, Woshi, Lesiyuan; generic $200 -> $138 at 200+); extra costs: power banks, software/payment backend, SIM, venue revenue share; warned about "passive income" reels. Offered a cost/break-even per station. *(waiting on Sham)*
98. **Sham (Dec 8, 08:41 UTC):** Options strategy: VWAP (anchor session, source OHLC4) + EMA9; VWAP crosses above EMA9 = puts, the other cross = calls; SL on a candle breaking through EMA9 or -30% premium. Asked (msg 577) to confirm the cross direction (both rules said "above"), the underlying (SPY/QQQ/stock/BTC), the timeframe, and the take-profit; offered a 60-day intraday backtest on the underlying, then live signals. *(waiting on Sham)*
99. **Sham (Dec 8, 08:43 UTC):** confirmed VWAP x EMA9 options rules (VWAP crosses above EMA9 = puts, below = calls; SL candle through EMA9 or -30%). Backtested on the underlying with sham/tools/vwap_ema9_bt.py (Yahoo chart API via curl; yfinance fails TLS here), 60 days Sep 14-Dec 7: SPY 5m 116 tr 36% win +2.9%; SPY 15m 68 tr 37% +2.2%; QQQ 5m 130 tr 34% -0.3%; QQQ 15m 65 tr 42% +4.0%. Wins ~2.4x losses, puts positive on all 4, calls negative on 3/4, ~90% exits by the EMA9 stop. Warned option spread/theta could erase the edge; suggested 15m, maybe puts only, paper-trade 2-3 weeks. Offered live QQQ 15m signals (msg 579). *(waiting on Sham)*
100. **Sham (Dec 8, 08:46 UTC):** "Try on bitcoin" (VWAP x EMA9). Binance BTCUSDT, 61 days Oct 9-Dec 8, session = UTC day. Gross: 5m 377 tr 32% -6.5%; 15m 229 tr 30% +8.1% (all from puts +17%, calls -9%, downtrend 60k->47k); 1h 112 tr 32% -18.3%. After 0.045%/side fees: -40% / -12% / -28%. Verdict (msg 581): don't trade it on BTC (too many fake crosses, fees, 24/7 market weakens session VWAP); offered trend-filtered variants. *(waiting on Sham)*
101. **Sham (Dec 8, 08:58 UTC):** "Bitcoin jumped up, did the notification not go through?" Watcher healthy; the move was $47.4k -> $47,982 high (~+1%), still in the 46-51k zone, 12h CVD not past +300. Explained (msg 583); offered a fast-move alert (+/-1.5% in 1h) or round-number levels ($48k/$49k/$50k). *(waiting on Sham)*
102. **Sham (Dec 8, 12:11 UTC):** "Tell me what's new". Answered (msg 585): BTC $47.9k (+1%), ETH $1,458; BTC ETFs +$214M Mon after -$536M Fri and a record -$6.2B November; options still fearful; FOMC Wed Dec 9: markets price a HIKE (~95% for +0.25% as of Dec 4), not a cut, so a pause or soft tone = bullish surprise; US CPI Thu; Deutsche Bank "Tinkerbell effect" note; watcher still in range, CVD ~flat.
103. **Sham (Dec 8, 12:13 UTC):** "So the cvd has been climbing". Checked 1h Binance spot CVD: Dec 7 15:00-24:00 steady selling (-316 -> -2,825 BTC); since 02:00 Dec 8 up ~+290 BTC while price went $46.8k -> $47.9k. Answered (msg 587): selling stopped, buying mild, price and CVD now aligned (healthier than yesterday's divergence); 12h CVD ~+250, near the watcher's +300 buy flip.
104. **Sham (Dec 8, 18:28 UTC):** "What's with the alert ???" No alert had fired: low hourly close $46,286 (dip zone starts at $46k), 12h CVD -618. Upgraded cvd_watch.py to also fire on any hourly close across a round $1k level; restarted. Told Sham (msg 590). A first run fired on a stale baseline (17:00 close $46,924 < $47k); not relayed, baseline reset to 46.

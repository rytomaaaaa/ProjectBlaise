# Blaise — the study assistant that checks its own work

**PUBLIC RELEASE v10.0.1 · Mac** (Windows: v10.0.0)

![Blaise checking work on paper: a photo of a worked equation on the board, with the wrong line boxed in red](images/check-my-work.png)

Blaise is a voice assistant for students that lives on your PC. Say *"Blaise"* and talk, or type.

## New in 10.0.1 (Mac)

- **Signing in works on the Mac.** With 9.0.2, many Macs couldn't reach Blaise's server, so signing in and signing up ended in "Internal Server Error". That's fixed.
- **Blaise 10 for Mac.** Everything new in 10.0.0 is on the Mac too (Apple silicon).

## New in 10.0.0

- **Courses by grade and where you live.** Pick grade 9-12, IB or college, and your province, state or UK nation. Blaise teaches your course lesson by lesson on the Teaching Board and ticks each lesson off. There are 164 courses and 3,707 lessons, every one written out step by step, with the maths in each step checked by code.
- **College as a cheap online school.** 100 college courses in 10 subjects: mathematics (Calc 1-4, Linear Algebra, Real Analysis, Abstract Algebra, Topology, Complex Analysis, Number Theory and more), computer science, AI and machine learning, physics (up to Quantum Mechanics and General Relativity), astronomy and earth science, chemistry (General, Organic, Physical), biology, medicine and health (Anatomy and Physiology, Pathology, Pharmacology, Immunology), psychology and society, and philosophy. Each course says what to take first and what it leads to.
- **Integration Techniques: Become an Integral Master.** 25 lessons from substitution and integration by parts to Feynman's trick, series and the gamma function, ending in a gauntlet of unusual integrals where the skill is picking the right technique.
- **Your answers are marked by code.** Every "your turn" answer in a lesson is checked by code, and help grows with each miss: a hint, then the worked example again, then smaller steps on the board. Every try goes into your learner record, so Daily 10 can bring back what you found hard.
- **Steadier everywhere.** Fixes from a read-through of every file in Blaise.
- **Terms of use version 6.** A new Courses section: courses are for learning, not a qualification or credit, and the medicine, anatomy, pharmacology and psychology courses teach the science and aren't medical advice. You'll be asked to agree to the new version once.

## New in 9.0.2

- **Study from your own files.** PDFs in the study library are read page by page with page numbers, scanned PDFs too, so answers can say which page they come from. Each file has **Study it**, **Oral exam**, **Ask about it** and **Remove** buttons, and "How to use your files" explains them.
- **Ask for help the way you'd say it.** "Teach me X" opens the right tool for 22 subjects, and "I don't understand X" explains it simply or offers to look it up for you.
- **A piano course.** "Teach me piano" gives 16 short lessons in 3 units (basics, chords and scales), starting from middle C, with Blaise listening while you play.
- **Sheet music plays like the page.** Pedal marks, slurs, breaths and pauses, held notes, louder and softer passages and a gradual slow-down are read from your PDF and played.
- **Privacy and terms version 5.** If a PDF is a scan, its pages are sent as pictures to the vision model to read the words (not in Private mode). You'll be asked to agree to the new version once.

## New in 9.0.1

- **"Can my PC run it?" works fully again.** The processor and graphics benchmark table it compares your parts against was left out of the downloads since 8.0.0; it's back.
- **The sheet-music PDF reader has its training.** What it learned from 757 pieces was missing from the 9.0.0 download, so PDFs read a little less well than they should; now it's included.
- **Blaise 9 for Mac.** Oral exam, Low-energy mode, read aloud and the new Sheet music, on a Mac too (Apple silicon).

## New in 9.0.0

- **Oral exam.** Say "give me an oral exam on photosynthesis" - or on a unit of your course, or a file in your study library - and Blaise examines you out loud: three or five questions, no hints while you answer, and one follow-up on whatever you left out. At the end the board shows a grade out of 16 on accuracy, key ideas, reasoning and use of terms, each with a short reason, and every answer marked under its own question. What you missed goes into your Daily 10 and your course map.
- **Low-energy mode.** On a hard day, say "I'm tired today". The home screen shrinks to one small step (ten minutes on your weakest exam idea, or the next short thing on your list) and a "Not today" button that makes it a rest day - never counted as missed. Nothing is brought up unasked except an exam within three days, the Daily 10 is five questions, and answers are shorter. After two days away, the morning briefing gently offers it. Turn it on for every day in Settings.
- **Read aloud and easier reading.** A speaker button by the tabs reads whatever is open aloud with the voices already on your PC, lighting each part as it goes. Settings > Easier to read makes text bigger with more space between letters, words and lines.
- **Sheet music you can trust.** A PDF reading now plays as a labelled draft. "Find an exact copy" looks for the same piece on the Mutopia Project, asks before downloading, checks it's your music, and plays that instead. Or fix it bar by bar - your printed bar is shown above Blaise's reading - and save it as a MusicXML file that opens in MuseScore, Sibelius or Dorico. Bars are numbered the way your edition prints them, and the PDF reader was trained on 757 pieces.
- **Wait for me, Falling notes and new instruments.** Falling notes drop onto a lit keyboard; "Wait for me" stops at each note until Blaise hears you play it on your piano. Play a piece as piano, guitar, violin, flute, organ or harpsichord (recorded violin, flute, organ and harpsichord from Versilian Studios' free CC0 libraries), and files that name their instruments play with them. The piano now plays with touch and pedal, and trills, mordents and turns are played as written.
- **Scans read better.** A photographed page is sent to be read without the short-answer wrapper: half the pitches right instead of a third, fewer failures, and about three times faster. Photos are still checked before they play.
- **New terms and privacy policy (version 4).** They cover oral exams, low-energy mode, read aloud, and Sheet music's exact copies, fixes and saved files. You'll be asked to read and accept them once after updating.

## New in 8.1.0

- **Printed sheet music, read exactly.** Open a PDF that a music program made - MuseScore, Dorico, LilyPond, Sibelius and others - and Blaise now reads it from the printed notes themselves: the staff lines, the note shapes the music font names, stems, beams, dots, ties, clefs, key and time signatures. Pitches, rhythms and both hands come out the way they were printed, and the piece plays straight away. On five Chopin preludes, 99% of pitches came out right, and 98-99% of notes were fully right (pitch and timing) in four of them.
- **Only the tricky bars to check.** When a bar is hard to time (several voices, or triplets printed once and then implied), its notes are shown in amber next to your page, so you check just those bars instead of the whole piece. Titles come from the page too ("Prelude (Op. 28, No. 6)").
- **Scans and photos as before.** A scanned PDF or a photo of a page has no printed notes inside, so Blaise still reads it by picture and asks you to check it before anything plays.
- **New terms, privacy, refund and cookie policies.** Version 3 of each (30 November 2026) covers Premium and plans, My PC, Sheet music, study duels, the shared board library and phone calls. You'll be asked to read and accept them once after updating.

## New in 8.0.0

- **My PC, in 3D.** Blaise builds a 3D model of your own computer from what Windows reports: your real processor, motherboard, graphics card, every memory stick in its slot (and the empty ones), and each drive. Hover a part for its name, click it to learn what it does and what yours is, and pull the whole thing apart. The processor, graphics card and memory glow with how busy they are. Parts Windows never reports - the case, power supply, cooler and fans - are drawn see-through and labelled "typical", so nothing is made up.
- **What's running?** Every program using your PC, in plain words and biggest first - "Microsoft Defender: Windows' antivirus, scanning files as they're opened" - with its memory and processor use. Point at one and the part it uses most lights up.
- **Why is it slow?** Blaise watches for ten seconds before blaming anything, then names the cause (memory full, the drive or processor flat out, a part running hot) with the programs behind it. Any fix - closing a program, clearing old temporary files - is a button that says exactly what will happen and asks first. Windows, your antivirus and the program you're in are never offered.
- **Can my PC run it?** Ask about a game or app. Blaise reads its official requirements (from Steam, or the publisher's page for Minecraft, Fortnite, Valorant, League of Legends and Roblox), compares them part by part with your PC, and tells you whether it runs well, runs on lower settings, or which part falls short - with the source linked. No requirements found means no made-up numbers.
- **The PC lab.** Build a PC from a shelf of parts - each one is checked as it goes in (socket, memory type, slots, case size, power supply watts) with a plain reason when it doesn't fit, and a bottleneck check when it's done. Or start from a copy of your own PC and try an upgrade without touching the real one. Practise a job first: adding memory, an NVMe drive, a graphics card or cleaning the dust, step by step on your own model.
- **Sheet music.** Open a PDF, a photo of a page, or a MusicXML, MIDI, MuseScore or ABC file, and Blaise plays it on a real grand piano with the playing bar lit and the keys shown. Slow it to 50% or 75%, play one hand while the other plays quietly underneath, or loop a bar. Tempo and time changes are followed exactly. A page read from a PDF or a photo is always shown next to what Blaise read, so you can fix a note before anything plays.
- **Practise with me.** Blaise listens through your microphone while you play, follows along, rings wrong and missed notes on the page and underlines rushed or dragged bars - then the hard bars come back in tomorrow's Daily 10, and your practice shows on your My week card.
- **Hum it.** Hum or sing a tune and Blaise writes it down: the notes, the rhythm and the key. Fix a note, save it, print it as a PDF, or open it in the player.

## New in 7.0.0

- **Teach it back.** After a lesson on the Teaching Board, say "let me explain it" and teach it to Blaise as if he were the student. As you talk, your explanation goes on the board step by step: what's right gets a tick, what's wrong is crossed out with the fix, what's vague is marked, and what you left out shows as a dashed gap. He asks one question about the biggest gap, and the shaky ideas come back in tomorrow's Daily 10. Explaining something yourself is one of the best-proven ways to learn it.
- **Exam countdown.** Tell Blaise when your exam is ("my chemistry exam is on 12 December"). The countdown is on your home screen with how many of the course's ideas are solid, the Daily 10 leans toward that course's weak ideas in the last month, and each week Blaise offers a timed mock paper with his help switched off - because only work you do on your own predicts the exam.
- **My week in Blaise.** Ask for your week and get a picture to save or share: your Daily 10 streak, answers right on your own, what you remembered days later and ideas solid - every number from your own answers, nothing estimated.
- **Waking up.** If "Blaise, wake up" nearly worked, say it again straight away: the second try needs less. Or press **Ctrl+Alt+Enter** anywhere to talk, with no wake word at all (Ctrl+Alt+K if another program uses it).
- **No more searching in circles.** A piano, a chess board, a Rubik's cube or a 3D animal goes straight on the board, and if Blaise can't do something he says so plainly. The maths models that answer fastest go first, and a service that keeps failing is rested instead of tried again and again.
- **Your study library takes far more.** Old Word (.doc) and PowerPoint (.ppt) files, Excel and OpenDocument spreadsheets, ePub books, notebooks, code and subtitle files, locked PDFs that open without a password, and big scanned PDFs, up to 60 MB. PDFs made on a Mac or with several fonts now read properly, and anything Blaise can't read gets a plain "do this instead".
- **What went wrong lately.** Settings > About lists anything that quietly didn't work - a file that wouldn't go in, a tool that broke or took too long, the voice not starting. It never keeps what you said or what's in your files, and "Send to us" sends it only when you press it.
- **A calmer, clearer look.** The top bar says what Blaise is doing and how to start, the empty chat offers three ways to begin, home tiles all read the same way (a label, one number, one action), answer cards share one quiet heading style, and buttons say what they do. Buttons that did nothing useful are gone.

## New in 6.5.1

- **3D models on the board.** Ask for something in 3D - a horse, a fox, a fire truck, a burger, a sofa - and it's on the board straight away to turn round and zoom. Animals walk, gallop and eat. There are 384 free models (animals, vehicles, food and furniture), and each one downloads only the first time you ask for it, so the app stays the same size.
- **The right 3D tool.** A 3D heart, brain or skeleton opens the Anatomy body, DNA opens Biomolecules and a molecule opens Chemistry. Anything without a model gets a real photo, and Blaise says plainly that it's a photo.
- **Piano, chess and the cube work first time,** and vectors and the graph they sit on are drawn as one picture.
- **The part you don't get.** Say "I don't get this bit" or tap the board, and that part is broken into smaller steps on the same board. Lessons draw each part straight away, so Blaise starts talking sooner.

## New in 6.5.0

- **Blaise draws while he explains.** Ask him to explain, teach or solve something and it goes on a board line by line, in step with what he's saying - arrows, graphs, worked steps, timelines, probability trees, cause and effect, energy bars, particles, and real pictures with their parts labelled.
- **Checked before it's drawn.** Every number, sum, probability and energy total on the board is worked out by Blaise's own maths first, so what you see and what he says are right. A line that's wrong is never drawn.
- **It's a conversation.** Start talking and the board waits for you. Tap anything on it to ask about that bit. Follow-ups like "and uphill?" build on the same board.
- **Models for anything.** A 3D Rubik's cube that turns as he says each move, a piano keyboard that shows the notes and fingers for any scale or chord, and a chess board that only ever plays legal moves.
- **Fast.** Popular questions are instant, and new ones start drawing in about a second.
- **Lessons and "Explain this" use the board,** and the Physics studio has new scenes for adding vectors and motion graphs.

## New in 6.4.3

- **One clear first step.** Getting your free Gemini key now starts with one big "Get my free key" button. It opens Google AI Studio; there are just three short steps.
- **Blaise shows he's waiting.** While you copy your key in Google, a line in Blaise says he's waiting for it. When you come back he picks the key up by himself and checks it with Google. If you came back without copying it, he tells you which button to press.
- **Pasting is one click away.** "Paste a key myself" opens the box, and a pasted key is checked straight away - no button to press.
- **Help for the common snags.** "Having trouble?" covers the Google page not opening, nothing happening after copying, the free service not being available in your country, the free daily limits, and where your key is kept.
- **Fix:** a copied key that didn't work no longer stops Blaise watching - copy a new one and he tries again.

## New in 6.4.2

- **No more popping up out of nowhere.** Blaise used to open by himself, for example with the morning briefing at 7:30 or late at night. Now what he wants to tell you on his own is a quiet notification, and he says it the next time you talk to him. If you liked the old way, turn on "Let Blaise open and talk on his own" in Settings.
- **Quiet hours.** From 10 pm to 8 am he says nothing on his own at all. Alarms, timers and phone calls still ring. You can switch quiet hours off in Settings.
- **More like a real conversation.** When people are talking around him, Blaise answers only when you're talking to him, and stays quiet when you're talking to someone else. "Answer only when I'm talking to Blaise" in Settings turns this off.

## New in 6.4.1

- **The Physics Lab shows what it teaches.** In Collision, the rolling ball used to stop before it reached the other one, because floor friction acted like sliding friction. Now it rolls, and the hit swaps the speeds. The free-fall balls start with their bottoms level, so without air they really do land together. Each Predict first answer comes when the thing happens, with the landing times and speeds from the board.
- **Know how high you drop it.** There's a height ruler up the side, and balls snap to 0.5 m (hold Shift to place one freely). While you place a ball, a guide line shows its height. "Drop from __ m" drops at an exact height, and every ball shows where it was dropped from and its time to land.
- **Smoother and clearer.** Motion moves in even steps, balls are shaded with shadows, fading trails and velocity arrows, and the room fills the whole canvas. "Explain this" and "Ask Blaise" tell Blaise everything on the bench.
- **Explanations that match.** An explanation appears on screen straight away, and Blaise reads that same text out loud instead of making up his own. The quick cloud models go first, so you no longer wait for a slow model on your computer.
- **Tabs.** The × sits at the tab's edge, switching tabs no longer flickers, and the lit tab's glow isn't cut off.

## New in 6.4.0

- **A physics studio.** Every physics simulation fills its tab, with a tool rail. Record runs into a notebook and Blaise fits the graph: line, power, quadratic or exponential, or plot against √x, x² or 1/x. A pendulum gives you g with its uncertainty. There's a stopwatch on simulation time, a live motion graph, the ghost of your last run, and real-lab mode (three tries with measurement error and error bars). Challenge mode gives you a target to hit with the sliders. Prediction comes first: say what you think, then run it.
- **An anatomy practical.** Name the glowing part (small typos are fine), click the part asked for, or say where it is: above or below, left or right. You see it from a different side each time. Show only one part or hide it. Guided tours follow a bite of food, a breath of air, blood's round trip and nerve signals, one stop at a time, then test you on those parts.
- **Chemistry you do.** "Balance it yourself": you set the numbers and the atom counts follow, with a hint when you're stuck. "Limiting reagent": predict what runs out, then mix. In Equilibrium, every change holds still until you predict which way the position shifts from Q and K, with a Q-vs-K gauge. The periodic table has warmer colours and a molecule search.
- **DNA labs.** Mutate a gene and predict silent, missense, nonsense or frameshift before seeing the two proteins. Gel electrophoresis: a crime scene or a paternity case, where you predict the match and then run the gel. PCR: choose the primers (there are traps), predict the copies, and watch them double and level off.
- **Mistakes come back.** What you get wrong in the labs goes into your learner record and returns in the Daily 10.
- **Easier everywhere.** Settings open on what you change most and save as you go, with Undo. The tab strip fits any number of tabs. Flash cards show how many are due, lessons sit on the board, and course units show a progress bar. Work it out names the rule a wrong line broke. Graphs offer starters. Ctrl+K has "New note". Text help coaches you before rewriting and keeps a draft history.
- **Warm colours throughout.** Cold white text is now the warm cream of Blaise's theme.
- **Fixes.** Picture reading falls back to another model when Gemini is busy. Updates download quietly and say "Restart to update". Restart works from folders with spaces in their names.

## New in 6.3.2

- **Blaise looks at the pictures you send.** A picture sent in chat or dropped on the window arrived fine, but Blaise tried to search it for words, found none and couldn't say what was in it. Now he looks at it: a photo or screenshot of a maths question is read, then solved.
- **Found wherever it went.** Pictures you send are found in your study library as well as in Pictures, Desktop, Downloads and Documents, and BMP, TIFF, AVIF and JFIF pictures open too. (iPhone HEIC photos that this PC can't open get a message to send them as JPEG.)
- **Busy is not the end.** When Google's picture model is busy, Blaise tries another one before asking you to try again in a minute.

## New in 6.3.1

- **Any picture works.** Phone photos over 3 MB used to be refused, and so were GIF, BMP, TIFF and AVIF files. Now Blaise turns them the right way up and makes them a smaller JPEG, whether you attach them in chat, add them to your study library or put them in a study kit's picture cards. The graph's "picture of an equation" button takes any picture too. iPhone HEIC photos that this PC can't open get a clear message: send it as a JPEG.
- **Practice problems are made again.** Asking for practice problems always ran out of time before the maths model finished. Blaise now waits for it and makes three by default, each answer still checked by calculation.
- **Side by side lines up.** The labels over each half sit just under the tabs - never on top of them - with even 4px gaps above and below, and a tab's card starts 4px under the tabs.
- **A cleaner card editor.** Pointing at "Add or delete cards" no longer lights up a box around the whole section.

## New in 6.3.0

- **Your course as a map.** Pick AP Calculus AB, AP Biology, GCSE Maths (AQA) or A-level Chemistry (AQA) and the Courses tab shows every unit, with each idea coloured by your own answers: not started, learning, slipping, familiar or mastered (right on your own on three different days). It says what to study next - or "Fix this first" when something is slipping - and Teach me or Quick check hands it straight to Blaise. Say "I'm taking AP Calculus" or "show my course map".
- **Blaise finds the gap.** Get a problem wrong and Blaise checks the idea underneath it: a slip on the chain rule is often a gap in derivatives, and another chain-rule explanation won't fix that. A new lesson starts with a two-minute refresher when the idea underneath is shaky.
- **The Daily 10.** Ten quick questions a day, picked for you and mixed together: flash cards due today, questions from your study kits, mistakes from a day or more ago, yesterday's lesson from memory, the idea underneath what you're stuck on, and one problem to do on your own. Answer first, then see it, then say honestly whether you had it - only answers on your own count. Cards go back into your deck's schedule, and a streak counts the days you finish. Say "start my Daily 10", or yes when the morning briefing offers it.
- **More ideas Blaise knows.** 25 new ideas in Blaise's map of how things connect - implicit differentiation, related rates, L'Hopital's rule, osmosis, meiosis, standard form, bonding and more - each linked to what it builds on.

## New in 6.2.0

- **Lessons like a course.** Say "teach me derivatives" and the lesson runs on the board: what you'll be able to do by the end, the words you'll meet, each part shown, worked through and then tried by you, a recap - and a quick quiz booked in your study tasks a few days later, when it's half forgotten.
- **Study kits.** Turn a file, a web page or just a topic into a whole kit in about a minute: notes, flash cards you check before they join your deck, a quiz that explains every wrong answer, a written test marked out of 10 with what earns full marks, fill in the blank, a two-voice podcast, Match, a brain dump, a map from memory and picture cards from your own diagrams.
- **Each subject learned its own way.** Sciences fix the common misconceptions, maths and physics make you choose the method before you solve, history, English and economics get exam questions by command word and an essay coach that never writes it for you, and languages get the most useful words first and spoken sessions where you fix your own mistakes.
- **A tutor that holds the line.** After a worked answer, Blaise gives you one like it to do on your own, and only that counts. The help fades as you get better and steps back when you slip. Choose how he teaches: step by step, show me, keep it simple, ask me questions, exam ready or a real-world story.
- **Memory that lasts.** An idea counts as mastered only when you've got it right on three different days. Podcasts, audio summaries and lectures end with three questions from memory, and flash cards you keep missing or mixing up get rewritten or a "what's the difference?" card.
- **Proof it works.** My progress now leads with the number that predicts the exam - how much you get right on your own, days after you last studied it - and how often "sure" really meant right. And Blaise no longer answers a "hmm" or an "uh".

## New in 6.1.1

- **Much lighter.** Sitting open and idle, Blaise used to keep two or three processor cores busy. Now it's about a fifth of one. Small animations no longer redraw the whole window 144 times a second, the system strip reads your PC without starting PowerShell every few seconds, and Settings opens in under a second.
- **Long chats stay quick.** Replies used to leave thousands of animated letters behind, so the chat got slower the longer you used it. Hearing you talk and the capsule at the top of the screen now cost a fraction of what they did.
- **A resting eye.** The eye on the home screen stays still while Blaise is idle, and only turns while he's thinking or speaking.
- **New loading beads.** Three still, sand-coloured beads show everywhere Blaise is working on something.
- **The math board fits.** Long equations break at "=" the way you'd write them by hand, and nothing runs off the edge any more. Fractions in the step text are full size.
- **Definite integrals are checked.** Blaise works out the value itself, makes sure the answer matches where the working ends, and never shows an answer that its own steps contradict.

## New in 6.1.0

- **Boss battle.** Your next exam becomes a boss. Its health bar is your weakest topics, and its questions are your own mistakes and the flash cards you keep forgetting. Say or type each answer: a right one knocks a chunk off, a wrong one costs one of three hearts and shows where it went wrong. Beat it and those topics count as stronger. Say "start a boss battle", or find it in Tools > Study.
- **Study duel.** Race a friend on the same questions. Pick a deck and read them the 4-letter code, or type theirs. The same question shows on both screens at once, and whoever answers right first gets the point. First to 5 wins, and what you both missed goes into a "missed in duels" deck for each of you.
- **Fixes for the Mac.** The words in the island are a proper size again, and a few Windows-only parts (the hand tracker's window, storage clean-up) no longer trip up the Mac version.

## New in 6.0.3

- **The pointer light matches the button you see**, instead of drawing a box of a different size.
- **Settings groups are cards:** a closed group shows a two-letter tile like the Tools ones, what's inside and how many sections.
- **Two-step sign-in can be set up again:** its QR code shows properly.
- **Dots and loaders with some depth:** warm beads that rise and glow, spinners with a glowing tail, and live and
  camera lights set in a ring.

## New in 6.0.2

- **Hard maths answers sooner:** reading a problem on your screen takes a second or two instead of about 17, and for a
  hard one Blaise says straight away that he's working it out on the board, then tells you the checked answer.
- **More reliable hard answers:** the free reasoning models get room to finish, a used-up daily allowance is remembered
  after a restart, and an answer that can't be checked has to match the value Blaise worked out by calculation.
- **A clean answer box:** the final answer only, never the brain thinking out loud.
- **Learning mode that teaches:** "have a go first" holds more reliably, and a new Tutor level gives hints and questions
  first and a quick check after every answer.
- **Fixes:** no grey window after clicking the eye while minimized; the voice test isn't answered as if you were
  talking to Blaise.

## New in 6.0.1

- **Logic puzzles are checked by brute force too:** knights and knaves, line-ups that fit the rules, the fewest river
  crossings. Blaise writes a small program that tries every possibility.
- **A second check when it matters:** if the checking program and Blaise's reasoning disagree, a model from a
  different AI company writes a second program, so one buggy program can't mislead him.

## New in 6.0: a much smarter brain

- **Two minds on every hard question.** Each one is worked out separately, at the same time, by models from different
  AI companies when you've added more keys (Gemini, Groq, NVIDIA, OpenRouter, Claude, OpenAI...). When they disagree, a
  referee finds the step that went wrong.
- **A program checks the maths.** For a counting, probability or number puzzle, Blaise writes a tiny program that works
  the answer out by brute force and runs it safely on your PC. What AI models usually get wrong - letters in a word,
  which decimal is bigger, weekdays, huge powers - is worked out by code instead.
- **University and postgraduate maths, computed exactly:** topology (homology, fundamental groups), group theory, Galois
  groups, residues, ODEs, number theory, Groebner bases, Jordan forms, recurrences, Markov chains, Laplace and Fourier.
- **Connecting ideas.** *"What if I take the area under this curve?"*, *"is a t-distribution a kind of normal
  distribution?"*, *"if I double the speed, what happens to the energy?"* - Blaise links it to what you were just
  talking about and puts the chain on the board with a picture. He knows 267 ideas, from school maths to quantum
  mechanics, the common mix-ups, and what tells close ideas apart.
- **Worksheet boards**, more exact calculators (statistics, chemistry, physics, biology, money), and sound from your own
  computer is no longer answered as if you'd said it.

## From 5.0: he sees your work, and you get good at it

- **Check my work with the camera.** Hold your page up and say *"check my work"*. Blaise reads exactly what's written,
  says which part he couldn't read instead of guessing, and shows the photo with the first mistake boxed, and why. The
  camera is off until you turn it on, and a light shows while it's on.
- **Get good at this kind.** Under every worked answer: how to spot this kind of question, the plan as steps that work
  on any of them, and three new questions with less help each time, from the first step done for you to one that looks
  different. Every answer is checked by calculation, and one comes back a few days later to check it stuck.
- **Blaise at the top of the screen.** One small capsule with his eye in it shows what he's doing, what he's saying and
  the box you type in. Slide it along the top edge, or bring back the floating eye in Settings.
- **Hand gestures.** Say *"gesture mode"*: point, pinch to click, drag, scroll, swipe, and move windows with your hand
  in front of the webcam. Your hand is tracked on your PC; nothing about it is sent anywhere.
- **Steadier.** Blaise closes much less often, the eye is easier to drag, and making PDFs works with the newest Edge.

![The capsule at the top of the screen: searching YouTube, then Blaise's words](images/capsule.png)

## See it

| Get good at this kind | A worked answer, step by step and checked |
|---|---|
| ![Under a worked integral: how to spot it, the plan, and three questions with less help each time](images/get-good.png) | ![A worked integral on the board: numbered steps down one line and the answer in one card, marked as checked](images/board.png) |

**A graphing calculator built in.** Ask for a graph by voice or type it, in 2D or 3D, with limits, integrals and visual
proofs:

![A cubic and its derivative on Blaise's graph, with the turning points marked](images/graph.png)

*Screenshots show Blaise's real window with demo content.*

## From 4.1: a calmer look

- A home screen on one centre line, a chat that reads like a log, a calmer blackboard, virus scans with Windows Defender,
  storage clean-up that only removes what you say yes to, and searchable Settings.

## From 4.0: your whole course, run for you

- **Course Autopilot.** Connect Canvas, Google Classroom or Teams and say *"plan my courses"*. Every exam and big
  assignment becomes a goal with steps timed to its date.
- **Every answer checked.** Maths, units and chemistry are worked out exactly. Before Blaise says your answer is right
  or wrong, he checks it.
- **Blaise in your pocket.** On a call from your phone, tap *Snap a problem* and photograph a worksheet. It goes straight
  to your PC, encrypted like your voice.
- **A tutor over your shoulder.** *"Sit with me while I do my homework"*: he speaks up for a clear mistake and offers a
  small nudge when you're stuck, never the answer.
- **My progress.** What you really remember, goals reached on time and what you got done this week, all from your own
  records.

## Also in Blaise

- **Maths, solved and checked.** Full working on the board, from algebra to differential equations, and every answer
  is checked by calculation before you see it.
- **It sees what you're working on.** *"Look at this"* reads the window you're in. *"Check my work"* finds your first
  mistake and gives a hint, not the answer.
- **Study like the research says.** Flash cards with spaced reviews (bring your Anki decks and Quizlet sets), practice
  that brings your mistakes back, an exam predictor, and Physics, Chemistry and Bio labs.
- **Your room and your day.** Calendar, tasks, alarms, a morning briefing, Spotify and smart lights.

## Download

1. Open **[Releases](../../releases/latest)** and download **Blaise-5.0.0-Setup.exe** (about 160 MB).
2. Run it. Because Blaise isn't code-signed yet, Windows may show **"Windows protected your PC"**. Click
   **More info → Run anyway**. Updates after that are different: every update is checked against Blaise's own
   signature before it installs.
3. Create your Blaise account, then get your **free Gemini key** in about 30 seconds: press *Get my free key*, press
   *Create API key* in Google AI Studio, and copy it. Blaise fills it in by himself.

Installed copies update themselves.

## What you need

- Windows 11 64-bit (Windows 10 should work; tell us if it doesn't)
- A microphone, and an internet connection
- A Google account (for the free Gemini key)
- Optional: a phone, to call Blaise and snap problems

## Privacy, in short

- Your voice goes to Google Gemini while Blaise is awake, with **your own key**. Before that, Blaise only listens for
  its name, on your PC.
- Your notes, grades, files and voiceprint stay on your PC (the voiceprint is encrypted and never leaves it).
- Blaise only looks at your screen when you ask. Calls and photos from your phone are encrypted end to end. Full
  details: the privacy policy inside the app (Settings → About).

## Feedback

Blaise can make mistakes. Please tell us what breaks and what you'd love: thumbs up/down in the chat, *Send crash
reports* in Settings, open an **[issue](../../issues)**, or email **rytomaaaaa@projectblaise.com** (also for privacy
requests and security problems; please report those privately).

*Older beta versions (1.x): [Blaise-Downloads](https://github.com/rytomaaaaa/Blaise-Downloads).*

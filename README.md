# For-Later-Project-Ideas
All the various ideas for coding projects I've had; Sequestering them here prevents me from opening yet another Repo &amp; Diluting my coding powers even further!

You may have noticed that two categories dominate this list:

1. Video Game Mods. The argument for Video game mod being low priority is easy. Unless I go buck-wild on advertising and get thousands of downloads, video game mods are hard to put on a Resume.

2. GitHub UI Nit-picks. Whenever I encounter a GitHub UI annoyance, I'm on GitHub. https://github.com/ikyman/For-Later-Project-Ideas is never far away!

Importantly, given my coding knowledge, all of these project ideas are possibilities! If anyone reading this list has a project they want done, let me know! Public demand is a powerful enough motivator for me to up the priority level on a requested project!

# A "Package-Manager"-like program for .MDs.
.MDs instructing the AI what to do and how to do it are a common aspect of Coding nowadays.
They guide the AI, helping any proposed changes remain grounded. 
Writing these .MDs is inconvient, though. I have to Prompt the AI multiple times, cross-check annoyances across multiple prompts, and then write the MD Myself.
Would it not be easier to have a central repository of Best Practices .Mds, and then Pull them as needed?
Ideally, this could cross-check with my package manager. This could see what libraries I'm using, which can then suggests .MDs tailored for using that library.
Before Working on This Project: I believe Gleb Bahmutov ( https://github.com/bahmutov ) either has worked on something similar or has worked on something similar. 

# Minecraft Mod: Grillager
Add a new Type of Illiger-type Mob to Minecraft: The Grillager. This mob shall: 
A. Have a funny name.
B. Be based in the nether, and
C. Attack the player with Red-hot iron Bars. These Iron bars shall be a problem for the player: In addition to being the main damage-dealer for this mob, the Grillager can also block most damage by using levitated iron bars as a shield.
I envision the Grillager Shot-gun-blasting the player. Shot-gun blasts with multiple projectiles doesn't do much in Minecraft, owing to post-damage immunity. 

# Minecraft Mod: Zombie Illagers
Is it not odd that Villagers can be zombified, but not Illagers?
This Mod would add a handful of Zombie Illagers.
These can be cured. Curing a Zombie Illager either nets their Illager Counterpart (Big improvment) or a "Redeemed Illager".
These are illagers who opt to abandon their former ways and return to respectible society. They can fight mobs (with a special emphasis on zombies), and can be traded with!
Redeemed Illagers are unreliable, though; they might switch sides yet again upon raids and/or spotting fellow illagers.
This chance can be reduced by leveling up trade, village population growth, proximity to an iron golem, killing other zombie illagers, or remaining redeemed during a raid.
Different types of illagers have different chances to choose the path of rightiousness. Vindicators & Pillagers (the grunts) are easier to convert than Evokers & Illusioners (the elite).

Zombie villagers remember enough to attack Non-Zombie Illagers. Regular zombies ignore illagers to avoid too much Mob-on-mob violence.
Witches can also cure Zombie Illagers. Zombie illagers cured by witches are always hostile when cured.

# Yet another Game Mod: Henry Stickmin Collection Bio Journal is downright terrible.
I was playing the Henry Stickman collection as a breather from my previous activity: Complaining about UI. 
Unfortunantly, this turned out to not be a break at all. The Bio section is a UX experience so bad that, if I saw it on a website, I would condemn that website with great pussiance.

Policeman-turned-military Rupert Prince is one of the the most prolific characters in the Henry Stickmin collection, appearing in 4 games.

I want to see how his profile changes over time: finding him in EtP, StD, and ItA is easy enough. Then we come to CtM:
<img width="358" height="454" alt="image" src="https://github.com/user-attachments/assets/d8216a3c-904b-41a7-9c34-7554b01b7432" />

Oh, dear. That's 11 pages to flip through. Ain't nobody got time for that!

Here are my UX suggestions:
Filtering. Filter by Faction, Filter by # of games appeared in, filter by Difficulty stars. 
Also filter by "When I last saw this character"; If I want the bio of someone I saw on-screen only 2 seconds ago, I demand his/her bio with a minimum of fuss!

Sorting! Sort by name, as well as faction, # of games, and difficulty stars.

When switching games within the Bio section, switch to the same person, if possible.

~~I don't know what the Henry Stickmin collection is programmed in~~, nor do I know how to mod it. But if this was React, the suggestions made shouldn't take too long.
(Correction: The AppData Folder for the Henry Stikmin collection is "com.innersloth.henry.HenryFlash". Aha! I recognize this long reverse-url naming Scheme! Java! )

Oh, and one more thing: After 100%-ing the game, there's a small multiverse/Marvel-style after-end-credits scene.
I, a normal, tried to right-click on any person I saw. Nothing happened. No Easter-Egg bios! Ridiculous.


# Station-Neutral Amtrak Schedual Search.
From Washington D.C, I want to take a trip to Richmond, Virginia. 
Quite fortunently, Amtrak has a Trip-planner for things like these: https://www.amtrak.com/home.html 
Unfortunantly, Amtrak Assumes too great a specificity. There are two different Richmond stations, meaning I have to query twice.
This gets worse. I am visiting family on a weekend trip. I am ambivalent between arriving at Richmond between Late Friday and early Saturday. 
There is no way to select a date range, meaning I have to query twice again for this time discrepancy.

At least I'm not going from Richmond to Boston. Boston has 3 train stations. I would have to make 2(# of Richmond train stations) * 3 (# of Boston Train stations) * 2(departure ambivilance) *2 (return trip departure ambivilance) = 24 seperate queries! 

If I make this Amtrak API-accessing app, It should support connections. If I want to go from Sandpoint, Idaho to Memphis, Tennessee via train, that should be doable!
Multiple cities would also be nice. If I want to go on a grand trip, touring the cities of Mobile, Alabama; Dodge City, Kansas; Lincoln, Nebraska; and Detroit Michigan, that requires multiple stops!
Integration with a City's subway system would be a cherry on top. It might be a requirement, too, for taking into account connections in cities with multiple train stations.  

# Yet another Video Game Mod, this time adding Explosions to Mudrunner. Explosions and better winches.
The game Mudrunner has the Fuel Truck. I Parked a fuel truck in the middle on the road and switched to a different truck. I then rammed the Fuel truck at top speed, as one does.
The ramming truck was smashed up, and required repairs to start moving again. The rammed fuel truck, on the other hand, walked this crash off.
Come on! This is a fuel truck! I wanted a Kaboom!
Hence Mudrunner's addition to the "For-Later-Project-Ideas-The-List-That-Is-Rapidly-Turning-Into-A-Potential-Video-Game-Mod-List" List. Explosions! If you're careless enough, you might end up with too few trucks or fuel stations to complete the level. On the plus side, you get to see the Driver ragdoll-ing.

The winch controls could be improved, too. To get to the winch, I have to open up advanced Mode. Advanced mode disables my engine. If I'm stuck and want to use a combination of winch+engine to get myself free, that requires an extra key-press over allowing me to start driving immediatly.

# C-Plus-Plus Database Setup 
Not every project is public. On one of my not-public projects, I needed to store data in a database. This was in C++.
I had a seperate executable for Database Setup. 

This Database Setup was _Heavily_ Django-inspired. The Database Setup executable itself served as a conductor for running various migrations needed to ensure the database is up and running and ready to interact with the rest of the code.

The entire idea behind this list of "For Later project Ideas" was that I have too many projects already. With so many already-existing Projects, the inevitable happened.
I have a second project written in C++ that will use the libpqxx library for interacting with the database. 

Let me review my options: I can type manually something that would be simular-to-but-not-quite what I have already. This will give my carpal tunnel syndrome.
Option 2 is to copy-paste my Database setup from my ooh-so-secret project into my less-secret-but-Ill-eventually-make-it-public project. This is a trawdy move. 
This leaves only option #3: Create another project, this time for setting up the database for any C++ projects that use libpqxx! 

# Chrome Extension: Writing Github Readmes. I want a linebreak, stupido!

I recognise This Github Readme looks unorganized. It looks like I have no idea what a linebreak is nor how to use one.
I do use linebreaks! I use the "Enter Key" to break sentances into lines: see? Each point is one or two sentances, and takes 1 line.
<img width="1411" height="142" alt="image" src="https://github.com/user-attachments/assets/6ad3deed-5532-4d28-b029-1a2959f48a13" />
The issue is that these single-linebreaks gets smushed together when displaying the .MD. Tapping "Enter" twice is gangly and awkward, why can't I create a chrome extension that automatically does it for me?
A chrome extension for ensuring my linebreaks that I broke the line with are indeed linebreaks.

# "Update Readme.md" What a useless message!
Scene: The THINKER has finished wighting a request for a C++ Database Setup app. The thinker hits "commit". 
THINKER: "At last! Let me confirm my changes, for I am done."
But No! Plot twist! The commit name for the "C-Plus-Plus Database Setup" is "Update Readme.md". "Update readme.md"? What got updated? That's a rotten name!
Changing a commit name is possible with "git commit --amend". Unfortunantly, that command isn't available on GitHub.com . This Repo is pretty much only a readme. I don't have a local branch. I cannot use the terminal to run "git commit --amend". I would like to be able to run this git commit --amend from the browser! The browser already knows what commit, repo, & user is being refered to, after all.

A secondary consideration is why the default name was "Update Readme.md" in the first place. I had a header line! Why not use the New # Header line for the default name if one is added?

# My "Pygame Buttons for a user interface" From the Map-Resizer.
Aaah! A Tie-in! Video games plus "Things I've done before". I once wanted to resize a Video Game Map.
More accurately, I wanted the map re-sized. I refused to do it myself. I made a program to do this for me. 
Not only would I refuse to re-size the map myself, I refused to Re-size this map without a good UI. 
I was using Pygame for the front-end of the program. Unfortunantly, Pygame doesn't have any built-in objects for things like buttons.
Long story short, I wound up (with the help of a little bit of AI) writing a collection of UI Elements, including Buttons, checkboxes, and textareas. 

[I later Wrote a tutorial on using Various Front-end Framework](https://github.com/ikyman/A-Gio-Exposition-for-Pygame-Tkinter-Folk/tree/main )s (2/3rds done at the time of this writing.). The trilingual program written used buttons. Gee Willakers! I have buttons in Pygame. I Copy-pasted a Pared-down version of the UI collection.

Copy-Pasting was fine in this particular context. This was a tutorial on how to use Pygame, after all. "Import an outside library to learn how clicking works" is wildly unhelpful. I was obligated to explain the guts!

What prompts this addition to the list is this: I may want to once again add a button or a textarea to a Pygame Program. When that happens, I will refuse to write the button once again. Repo the UI Interactable collection, & hook it to my pip!

[I have competition in this realm](https://github.com/AustL/PygameWidgets)! I have two options here: Option 1: The way of the most serene stream: There already is a Widget Library. It has many stars, I'm sure it's entirely adequite. Could use a Builder pattern, though.
Option 2: The way of the steadfast ox: A coup! Seize the Realm of Pygame Widgets! I already have a half-tutorial I can repurpose for ease-of-adoption purposes. I could also blow people away if I make a video series! It'll juice up my view & subscriber count, too. 
That of corse, begs the question on how that programming tutorial will even look like.

# Emojis In GitHub:
I recently Wanted to add an Emoji to a comment on one of my commits.
I did the obvious: I searched for the Emoji button.
There was no Emoji Button.
I managed to manage by opening Discord, typing all my emojis there, & Copy-Pasting. 
How does Github not have these on-hand? This certainly goes on my "Annoyances that I could fix using my computer science knowledge, but don't want to on account of having too many projects already". 

# A "Bar"? That's A Ladder! 
I made a MOC. This MOC was quite neat-o. I therefore resolved to capture that form in an easily digestible digital form. I shall make an MLCAD Model!

Turning an IRL-Model into a LDRAW Model means I double the duty of finding parts for that model: I already fished out the IRL piece from my Lego Collection.
Now, too, I have to crawl through the very expansive list of parts in the LDraw Parts catalogue to somehow isolate the corresponding part. Woe upon me if my Personal name for a part differs from LDraw's name for that part!

What shifted my Irk-dom into overdrive is this: I already had a photograph. I have the physical model in my hands! I know what part I want! Right there! In front of my Eyes!

[HEY!](https://www.youtube.com/watch?v=2GlbODa0HFo)

I can Build a Machine Vision program`*`! This Program takes in a photo of a Lego Model. The Program returns an estimated list of parts needed to build said model.

`*` Then Again, Maybe I can't. On the one hand, finding training data should be easy: I can use Official Lego Sets, which have their lists of parts listed. 
On the other hand, there are a [billion ways to combine 6 Lego 2-by-4 bricks. ](https://web.math.ku.dk/~eilers/lego.html). With Lego, output sets add up FAST.
What would the output Vector be? What would be the output of this Optimized Linear Algebra jumble?
A Vector, where V_i = the likelihood of the piece associated with position i is in the photographed model?
That would lead the output Vector too big! Historically, my forays in machine learning can be summarized as "Wait 10 minutes: Enough time to get bored but not enough time to render switching activities worth it. Model Fails. Rinse and Repeat". Make 6 tweaks, re-run model training 6 times, and BOOM! An entire hour! Wasted! Completely wasted! With no redemption!  

# "Hey! I've got a fun Game! Like, Y'know, A Joke."

AutoAudioAuxilery (GitHub Link: Currently Non-Existant) Provides the Filler word Detection.
https://github.com/shiranD/interruption_detection provides interruption detection, and I ASSUME it provides speaker Identification, too.

Bolt those two programs together. Now all I need is a word-counter to assign per person.
A word counter, and an end-of-sentence detection, if the end-of-sentence-detection isn't already handled by AutoAudioAuxilery.

The aim: Slap a microphone in the middle of a table. Feed the recording into this program. 
This program then generates a list of Persons, along with a whole load of data about that person's speaking patterns.

The game is this: With said anonymized list of persons, would it be possible to assign each conversationalist to each anonamous portrait?

Issues: 1. AutoAudioAuxilery isn't done. Nor is it started, unless you count the Audacity & Excel files + an empty CMakeLists as "Starting a Project".
2. I have never used the interruption_detection program, nor do I know how it works. 
3. I have read the book "How to Win Friends and influence people". Igniting an argument over who interrupts or overuses the word "Like" the most isn't in Carnegie's list of recommendations.
4. Games have to have a win condition: Being right. The program therefore has to ID each speaker. Another Module to bolt on! [That means more work](https://www.youtube.com/watch?v=liuNSRIcfSQ)!
There are two methods of identifying people. Identifing people without visuals nor context relies on the good will of third persons. Furthermore, I might forget that people can have more than one name, and my app accidentally splits the one person "Harold Odie" into 4 different dossiers for "Harry", "Harold", "Odie", and "Garf". 
I could also identify people by triangulating their position by via two speakers. This can be defeated by the inconvenient human behavior called "Moving".
5. AutoAudioAuxilery 's .aup has a section titled "Token Female Representation". This "Token Female Representation" section is 50% male anyways. 
I would be pleasantly surprised if AutoAudioAuxilery can handle women without additional .aups. Using anything derived from AutoAudioAuxilery with more than 2 people runs the almost certain risk of running into a woman, a situation it would be wholly unprepared for. 

# Excel could Excel with Excellent Colouration!
For my [Egyptian Senet Issue](https://github.com/ikyman/Non-AI-Chess-AI/issues/11) in https://github.com/ikyman/Non-AI-Chess-AI , I put together a silly graph.
<img width="945" height="514" alt="image" src="https://github.com/user-attachments/assets/52392e48-7517-4303-8c6c-90b0ce0d066d" />

I want you to imagine: Imagine I didn't leave the graph unlabeled. Imagine I instead gave it a title: "Senet Interest over time".
Now imagine that my computer didn't try to correct "Senet"(Ancient Egyptian board game) to "Senate"(Collection of Boring Ancients). 

Ancient Egypt? Graph Colour Palette solved! Yellow and Blue! 
Then what? After having my colour palatte chosen for me via the Ancient Egypt theme, I had to manually pick them out myself! With my fingers and mouse!

This shouldn't be tremendously difficult: Thanks to CMYA, Colours are already enumerated. Take in the graph/page/file title as a word-vector encoding, output a handful of colors, & then contrast-correct to ensure the resulting graph is readable.

Ironically, I recently was reminded that I once interviewed with the "Microsoft 360 Copilot Team", the Microsoft team for implementing exactly the suggestion I laid above.

# Better Kill Ticket Distributions
I once was playing one of those "Hundreds of players Build a Minecraft Civilization" Events.
Most of these events have "Kill Tickets". Wanna Kill someone? Gotta write a little ticket explaining why this homicidal inclination is justified, lore-wise. 
This Prevents RDMs, or "Random Death by a Maniac". Also known as "Wow! Someone's back is turned! Free Stuff!"
My Guess is that Kill tickets also help with writing the script for the final Video: If an important character is killed, voila! The explanation is right there!

I so happened to want to kill someone. I wrote a kill-ticket. I waited.
Then I waited and waited and Waited some more. Staff! What is your Problem! You're too Slow! 

During this time waiting for my kill ticket, I pondered on the trials and tribulations of event staff.
What if I was staff? Would I have answered my ticket? no cap that fr sound like an "ohio" from me, blud.

At least from the Ticket-requestor side, a new kill ticket creates a new Discord channel.
Combing through 300 tiny paragraphs in 300 auto-generated Discord channels falls is drudgery.

The workflow could be improved via exporting all the data to Excel. Then I can sort by Kill Requestor and Requestor Victim.
That could speed things up a little. Sorting by Requested Victim handles the cases where a group plans a hit on someone. That's nice. Good Luck, have fun, you're all approved!

That would only marginally speed up Kill-Ticket Processing, though. Hence this App Idea.
Features: This combs through the list of accepted players. This also combs through the "Business/Faction" advertisements Channel.
If the bot is allowed on a Business/Faction server, it also scans for assigned roles for a particular player.
From this, the program can get the basic information about each player: Namely the Factions & "Importance" (Assigned), as well as any other manually-assigned tags that may be pertinent to the event.

This little information (Plus a good UI), should speed up kill-ticket processing quite a bit. Large numbers of kill tickets across two factions? The Buck gets passed on from here! It's not up to the staff to prevent two countries from hating each other. Mass approved! Doubly-so if the National Leaders themselves put hits on the other sides.
One person with many kill tickets but little "Official" Position? Probibally deserved it, Mass approve, 7 tickets processed in around a second. Horray!
Mutual Kill Tickets (ActionSolo Requests to kill BumbledBe, BumbledBe Requests to kill ActionSolo)? Reading both of their explanations at the same time WOULD help me come to the same decision. 
What would also be helpful is knowing if anyone related to either ActionSolo or BumbledBe has any opinions on which of the two should die. 

I can have filtering, too. Someone posting a hit on someone of the same faction _is_ fratricide! That certainly is the sort of tricky situations which require a more wholistic Birds-eye view.

This app might be formed around a "WorkQuenue". Epic had "WorkQuenues" For similar processing.

# Acrostic Puzzle Quote Validator.
7:47PM: "Today I shall make an Acrostic Puzzle", I said.
The Quintessential Acrostic Puzzle is a quote. The cossword-esque puzzle itself contains the quote, while the first letters of each clue spells out the speaker of said quote.

After agonizing for hours over which quote and which quote-maker to use I finally settled on "You think you just fell out of a coconut tree? You exist in the context of all in which you live and what came before you." -Kamala Harris. Great! Quote found. Now it's time to start writing all the clues!

Unfortunately, no. You think you just fell out of a coconut tree? You exist in the context of all in which you live and what came before you." -Kamala Harris can't comport with an Acrostic.
The first hint has to start with "K", meaning "K" has to be a letter in the quote. Does "Coconut" have a K in it? No!

In theory, I could design the puzzle so that the first letter of every clue is omitted from the quote. Doable, but this reduces crossover, thereby making the puzzle harder.

Back to the drawing board! I'm going to have to find another Quote! "Eat My Shorts" (Bart Simpson)? No, that also doesn't work.
Why should I be the one to cross-check the acrostic Koshur-levels? 

Here's my Proposal: I input a Quote-maker. The computer automatically Queries WikiQuote for Quotes by said person. If every letter of the Quote-makers name is found within the quote, Voila! A Quote for my Acrostic! Now I can get to the fun part, writing clues!

Wikiquote also stores quotes by movies. Nice! I can also quote movies in my acrostics. 

Additional QOL Factors: For Non-English Speakers, allow for some synonym-subbing.
"If we find them in the toilet, we'll rub them out in the outhouse" - Putin is the version Wikiquote has. This has no 'p', and is therefore invalid. However, I have seen an alternate version, 
"If we find them in the toilet, we'll wipe them out in the outhouse" - Putin. This has a "p", and therefore comports with Acrostic puzzle etiquette. 
What words are croppable? In order for my hints to not be too long or too short, being able to keep or throw out non-essential words gives me sweet, precious freedom!

Separate "Quotes By X" from "Quotes About X".
"I felt a bit better. If Neil Armstrong felt like an imposter, maybe everyone did" - Neil Armstong is a vastly different quote than
"I felt a bit better. If Neil Armstrong felt like an imposter, maybe everyone did" - Neil Gaiman

"This isn't on Wikiquote but I Like it.": Run the Acrostic rules on user-inputted quotes. Shouldn't be too hard.
 
There have been a Dozen Acrostic-Puzzle-Helpers made so far: Why should this one be different?
Most of the existing ones on GitHub Query AI or require an API. Acquire API Access for an Acrostic? No thanks!
Most of the existing Github Acrostic Repos also focus on solving an acrostic, not making them. Perhaps that explains all the Required APIs.

# I'm in the middle of Edits! Gimme a Popup!

This has happened twice already. Twice! I was writing something in one of my Github .README s. I switch to another tab, to gather information pertinent to what I'm writing in the README.
Then, I close the tabs. Either through trigger-happiness or a wide Ctrl-W Catch-net, the initial README is closed.

This erases all of the previous changes. Now I have to write this again! I hate Writing, this redundancy is indeed foul!

My solution: Add a "You have unsaved changes" Pop-up. 

Editor's note: This issue is especially infuriating because editing a comment creates a pop-up of the exact type I want for Editing a file
<img width="433" height="136" alt="image" src="https://github.com/user-attachments/assets/ce83229a-63c3-4529-a0f4-b81942488a11" />

Which dunderhead decided that adding a comment was important enough to require a "Changes you made might not be saved" popup, yet editing a file is frivolous activity that can be abandoned with little consequence?
I'll tell you what this choice does: this leaves me expecting a pop-up on the vastly more important "editing a file". What is a Readme if not COMMENTary on a particular repo?

# Dual-Language filtering.
I recently wanted to review, to snuggle, my collection of "Terribly-written Games from Middle School". 
The only programming language I knew in Middle School was Python. Hence all of my "Terribly-written Games from Middle School" were in Python. 
I Filtered my GitHub repository by Python.
<img width="289" height="355" alt="image" src="https://github.com/user-attachments/assets/ddb29c41-11ed-48ef-ab3b-42b778819ea9" />
But wait! [Pizza Quest](https://github.com/ikyman/Pizza-Quest) I judged to be similar enough to a visual novel. I created and Empty Ren'py Project. 
Then I sent this Empty Ren'Py Project to join the Pre-Ren'Py Python code. The Ren'Py Overpowered the Python: Pizza Quest is Ren'Py now!

I'm still looking to snuggle collection of "Terribly-written Games from Middle School". I update my language filter: Python OR Ren'Py.
<img width="289" height="355" alt="image" src="https://github.com/user-attachments/assets/66b22402-8dbc-46ea-9457-1b94781bf7d4" />

However! Such filtering is Impossible! I can only filter one Language at a time! No Multi-select!

 More filtering suggestions: Whhaddya think the "Py" In "Ren'Py" stands for? There's other examples where Languages are similar enough that they should be grouped together. 
 Typescript is Javascript with Types. C++ and C have are Quasi-Siamese twins. Once I had a C/C++ project in early stages of production, so that CMake eked out a plurality over both C and C++. CMake? For Making C. 

Speaking of pluralities, GitHub's handling of Multi-Language Repositories is less than stellar. A Language that takes up 35% of a repository is significant! Yet GitHub completely ignores such substantial sections in favor of the language of absolute plurality.

This is Basic Poli-Sci, how could my Programming Platform flop like this? I could forsee myself wanting to filter over "Programmed with Java" instead of "Java Project"

Allow "None of the Above/Below" As a filtering option. https://github.com/ikyman/For-Later-Project-Ideas is entirely a Readme, and thus invisible to this Language Filtering.

# "Thanks for the info, I'll be sure to... do... something."
This happens every time whenever I appear in-person in the job search. I forget to schedule an hour next day for the inevitable follow-ups.
Ugh! I hate following Up! Following up is chewing on the cud of failure. That was the whole point of handing out resumes in the first place! You Follow up on me! 
I want said follow-ups to be as fast as possible: Then I can get it over with, and do something, anything else!

As it stands, I have my notepad on my desk. I have to phone phone numbers manually, query career pages via typeing in the url, and a whole lot of busy-work.
My notebook is quite messy: My handwriting isn't very neat, half the time I'm without a table to write on, and companies are mish-mashed across the page. 

Here's what I propose: Optical Character Recognition. Take a photo of the page and create a nice and orderly table. This table has company, Action-item, any names I acquired, plus extra notes I may have jotted down.
Thus, All I have to do is click to email/call/go to "career page" (I get shunted to the "career page" a lot. Career Page! Totally Useless at anything related to career!)
I can also click a name to get a Linkdin Query of the "Related Person". 
The table can also Track done-ness, after I do any actionable Item.

An Issue I see arising is for phone calls: The phone is my computing device with a much more convenient camera. The phone is also the device that's in use during phone calls. Try to call? Wave goodbye to your script & Notes!

Alternatively, I could grab a green crayon & shade green any "Follow-up" that is done. Don't get the links to do said action 25% faster though!

# Youtube Gini Coefficiant
I was curious about a YouTube channel's "Gini Coefficient". How much of a YouTube channel's views is due to a single very-viewed video?

The good news is that there's APIs for that: https://developers.google.com/youtube/v3/guides/implementation/videos
The bad news is that by default, I get a 403 : forbidden error for "unregistered callers".

Drat! Now my choices are to either: 
1. Type in my API Key. Isn't that a re-hash of my Google account? A .gitignored .env? *Sigh*. Is there anything else I can do? Why not
2. Make this a Chrom Extension. Ask the user to click the "Sort by popular button", jquery all the Video thumbnails, grab the view counts, and ignore any videos to unpopular to be shown. I was mostly interested channels with fewer and less frequent uploads, so this ignoring shouldn't be an issue! But this is a higgledy-piggledy solution, which requires that I ASSUME that the distribution across the top 30 videos mirrors the distribution over all videos. Nor can I filter by upload date, or add any other nice features. *Sigh* Not a fan. Why not
3. Admit that My interest level in this project has dropped to the "Maybe do in the future, but I'm busy now" tier. Aha! And so it is!

# Point of Sale: Ping your database faster!

Because it turns out that Software Programming is an utterly zero-value skill, I am currently doing a retail job. This is to avoid going broke.

Something that drove me batty at my previous job at Epic was each and every interaction with HyperSpace came paired with 1/3rd of a second of delay. 
Now at my new retail job, what do I encounter? I beep an items, and 1/3rds of a second of delay. The same delay screen! Infuriating! 
Imagine playing Mirror's edge with 1/3rds of a second of delay. It would be impossible. The envision of speed is gone!

I suspect this delay in the retail Software is due to pinging the Database. Epic's Database was gigantic. There's millions of Patients alone, let alone the other INIs! 
Removing any 1/3rd second delays in Epic is impossible. There's too many entries
For my "Don't go broke as a student job"? I suspect our inventory is at max 10,000 items. Orders can extend into infinity, but I will have doubt if they too extend into the 10-thousands.

There are a handful of little tricks one can do to speed up database operations: Aliases, Virtual Databases, etc.
I remember hearing that GoLang was designed in part for speedy Database interactions. [Citation needed]
I've only used GoLang with a SQL Database a little bit (see https://github.com/ikyman/Subdivision-Density ).
GoLang is a nice Language, though! (I guess, from 2 error messages, that the Point of sale software my establishment uses is written in C#)

This POS system should have:
1. Barcode scanner integration.
2. Key-Remapping. Video games allow for me to re-map any key I want. 
3. Fingerprint sensor? There hasn't been enough incentive for me to take the 3 keystroke movements to log off my co-workers profile and onto my own. A Fingerprint sensor cuts that down to 1 keystroke.
4. Order tracking.
5. Expiration date tracking.

I'm not high-level enough for management, but if I was, I would assume that "looking around the store to see what we have is" is below my paygrade. 
I keep track of what goes in (via orders) and what goes out (via sales, accidents (AKA accidents logged into the system), expiration, and "Extra constant for stealing, etc" )
I can keep track of how fast Items sell, I know roughly how long an order takes to be carried out, I can get the computer to JIT it for me!

An Extra bonus of this project is that I can finally find a better acronym than "[POS](https://www.mspaintadventures.com/004729)".

When I decide to move this project from "eh, do it later" to something I'd work on, another boon rears it's head:
I can send this project plan to Point-of-sale company with the threat of "Hire me or you have extra competition"

# Die! Die Die Die Die Die! Worthless insect!

Scene: Eating outside. A Wasp comes to molest your food. Very annoying!

There is a simple solution to this dilemma: Kill the wasp. Pop a Clap in his ass.

If only this was so easy! I Know that this isn't easy, because I've certainly killed such an unwelcome intruder. Yet I do not recall my wasp kill count being particularly high.

What makes this especially infuriating is that Wasps are not exactly worthy advisories. Nex time a wasp attempts to violate your sandwich, observe the pattern. It's flying in a sign wave! This should be utterly predictable! Utterly Killable! 

Alas, the wasp invokes special move: "Fourier transform shenanigans", meaning that the amplitude of this wave diminishes over time. Furthermore, this sine wave is in three dimensions. Even with the margin of error that "Surface area of Human Hands > Wasp" Gives you, Killing that darn wasp is hard!

This proposed program would be a training program for helping a user kill that Sandwich-molesting wasp. Strap two Motion-detecting Device Devices upon one's wrists. Train so that such "Forier transform shenanagins" has no power upon me. I desire death, and you shall not escape it, my little black & yellow friend.

Pop a clap in his ass. 

On the "For Later Projects Ideas" because: A. This should really be VR to truly allow the user to accurately gauge wasp distance. I have no VR.

Winter! Jack Frost can and will Exterminate the unwelcome insect without any programming or swatting effort on my part.

# Two pip-installs, both alike in dignity.

I am a 1337 Gamer. It goes without saying that I have Pip-installed Pygame.

I know (as much as anyone with 0 years of professional experience) C++, and have an interest in Finance. Money!
Once when I was searching for Open-source projects to contribute to (and perhaps not be unemployed), I chose https://github.com/lballabio/QuantLib/issues/2278 .

Thus I ended up Pip-installing both Pygame AND Quantlib. An Odd combination. How many other people have that unusual combination?

From this, spawned a temptation: Combine the two in one project... 

Pygame? Py-Game. Game! This Pygame-QuantLib project should therefore be a game.
A Day-trading game is no fun, plus it would entirely subordinate pygame to quantlib. Unfair!
Thus, in order for this game to be an equitable marriage of these two utterly incompatible libraries, I have to abstract the quantitative-finance calculations of Quantlib at least somewhat.

<img width="130" height="200" alt="image" src="https://github.com/user-attachments/assets/3d069860-e0ba-40c9-bc2e-a85dc3edf76a" />

Aah! Ren'Py! the Visual Novel Engine! Too bad visual novels have practically no user input whatsoever. That being said, a visual novel is only a short drive away from a Dating Sim, and Ren'Py is also used in dating sims. 
Could that be the QuantLib abstraction I'm looking for? A Dating Sim with a Quantum Finance Relationship-mathematical underpinning? That'll be either an enormous insult to all of [DATE-BLE_GENDER]-kind, or a quant-um leap in Dating Sim Sophistication!

# A Very fancy Tech Tree. 

Alternatively, when I decide to finally make a Civ Clone, technological progress could be another QuantLib Abstraction!

Technological Progress is uncertain. Using a framework that accounts for that uncertainty would be... Technological progress.

Wheather it's a useful step on the tech tree remains to be seen.

# Music Switch-up and playlist creation

At my "don't Go Broke" job, the playlist is decisively fixed. I have no say in what gets played.

I can see why this playlist isn't free & open to all editing. [Some songs aren't safe for work](https://www.youtube.com/watch?v=gAYL5H46QnQ). That being said, some variety would be nice! Jazz it up a 'lil bit.

Jazz? That's a separate genre. There's no need for the genre played to be the same every day of the year. 
Hence, the idea for this program. First it allows for anonymous playlist additions. Then this playlist categorizes songs sorted by the best playlist/theme for time of day and season. Most likely this will involve some kind of "Unsupervised learning."

No longer is my musical suggestion merely "Lowkey I want another song"! Now, it's a brilliant ploy to invite more foot-traffic! If it doesn't work, oh well, play it during some not-very-busy downtime.

Note that copyright is still an issue. Going to have to integrate the copyright for each and every song suggestion. I'd also want this to somehow quash the "All the roads lead to Rome" issue that AI can sometimes end up as. Hopefully the diverse song suggestions made by staff create a diverse enough set of starting positions that the ending position also winds up diverse.

# Is this Party Started?

Imagine Hyping up a party of over social event, only for too few people to show up? That's an egg on my face! 
I want to avoid such an egg on my face. I want to have at least, X, people showing up. 

Simple enough. That's either a Binomial Distribution or a Negative Binomial distribution. 

But wait! Different people have a different %age chance of showing up. P would be different. I'm sure you expected that catch: Otherwise, I would have used the Neg-Bin or Binomial, and wouldn't need a new entry to https://github.com/ikyman/For-Later-Project-Ideas at all.

There's another wrinkle: What if I'm encouraging any invitee to further invite others. Helpful for getting my total party participants up to X.
However, 1. That's one more unknown variable that'll be hard to model. I don't have enough information about that! 
2. If everyone at my bash if from the same group, then it's not really my party anymore? I'm in danger of getting Usurped!
I have to somehow pull a number or distribution per each invitee to account for the number of guests they bring.
Much like the issue of having not enough people, guest concentration also calls for inviting more people! Gotta avoid the egg on my face!

Previously, I went to a lot of software developer networking events. A common complaint I've heard is no-shows. The number of people who signed up is never accurate. 
Ordering pizza for the group is thus a fraught task! 

You would think that Meetup would help: each attendant-guest already has to create an account to log in, estimate the likelihood they show up to any given event. Aggregate all these Probabilities, and voila! The organizer has the probabilities of any given number of attendants.
Alternatively, with less stalking, I could simply ask the organizer to estimate the probabilit(ies) himself. A Visualized Binomial distribution is still better than nothing

You would think that would be the case, but another common complaint is meetup is bad and trash. 
From a meet-up organizer's perspective, there are two more issues: The first is this https://github.com/ikyman fellow.

I, not being an organizer, never had any incentive to sign-up.
Sign-ups? Accounts? No, no. Nice try, CIA! I'm not a sheeple! I always showed up technically unannounced. 
Oh well, add either a %age increase or a flat "we know this one guy often shows up but doesn't RSVP" number can fix the gaping organizational hole I've left.

There's one more factor: one which relates to both the personal get-together and any official event: The weather. 
Although it would be easier to eschew weather service integration, this is a big factor affecting how many people show up! 

# Fine. I'll jump on the bandwagon. D-melanogaster brain plays videogame.

Everyone is doing it: Plugging in a purported Fruit-fly brain into all sorts of odd situations. 

I'm skeptical that this is a real Fruit-fly brain. First of all, this is a simulated brain: A mapping of all the connections of a D-Melanogaster brain in an electronic form.
How does either doom or doomscrolling gets translated into a fruit-fly's sight-feel-smell senses? Why does a fruit-fly even want to do anything besides beeline to the nearest banana?

Sounds to me that the behavior of this "Fruit-fly" is entirely dependent on how the inputs and rewards are determined, an entirely arbitrary criterion set by the programmer.
The "Fruit Fly Brain" is a fancy label for a an architecture. 

Why then, am I putting this on the list? All the cool kids are doing it. That's it.

In any case, this is the best "fruit-fly brain does xyz" video I've found with a single search: https://www.youtube.com/watch?v=70aWzwpmp20 

# I OD-ed on Caffeine, and now I'm crashing out at the drop of a hat. Trust me, this crashout only serves to mildly delay another crashout in the works.
Alas! https://github.com/ikyman/The-OTHER-YouTube-Extension-you-never-heard-about is in development Limbo due to JavaScript's oddball importing constraints.

<img width="442" height="330" alt="image" src="https://github.com/user-attachments/assets/6b83c21e-147a-404c-b79f-adc6c1ca5e73" />

"Hmm. 'A game from 1999'? Not simply any game from 1999, but a singular time-saving wonder from 1999. I can clearly see from the title this video is referring to Age of Empires 2 (AoE2). Alright then, how does the game Age of Empires 2 respect my time over and above not only 2026 games, but other 1999 games?" 

In my opinion, the question wasn't answered. The primary argument was that modern games have all sorts of dark patterns that push players to pay. On the other hand, AoE2 is a good game, with most of its components right out of the box.
Huh? A lack of microtransactions? AoE2 doesn't have microtransaction because it's from 1999. The digital infrastructure required for microtransactions to be viable didn't exist.
You may notice two points: 
1. "Technological constraints forced a different business model for old games, one which produces better games" can be summed up in far less time than the 18 minutes. This is also a definite answer to the "Why Games from 1999 respect time more than 2026 games", as opposed to the slightly-less in-depth "How Games from 1999 respect time more than 2026 games"
2. The tech level of 1999 isn't unique to AoE2. The title said, "A Game from 1999", with a picture of an AoE2 Teutonic Knight, not "Games from 1999" or "Pre-internet games".
Perhaps an argument can be made is that AoE2 is special.  AoE2 it survives and thrives even in the modern day. AoE2 gets regular updates even in the 2020s. AoE2 could have laden with all sorts of player-peeving "innovations" during that time. That AoE2 avoided such a fate is interesting! Why?
The Video Doesn't answer. 
I Crashed out. I crashed out hard, I'm still malding about it. 
I crashed out so hard, in fact that I almost immediately headed over to AI and asked it to write a ~16 minute script for "Why a 1999 Game (AoE2) Respects Your Time More Than 2026 Games".
I then fed the AI-Generated script into a second AI instance and asked AI 2 if AI 1's Script was answered the " a 1999 Game (AoE2) Respects Your Time More Than 2026 Games" question.
AI 2 gave me the thumbs up. I was not convinced. I did not read AI 1's script. It was too long.

AI scripts... that's doable? Heck, Why don't I use AI to create an AoE2-related Script? Slam together a whole bunch-a https://github.com/ikyman/The-OTHER-YouTube-Extension-you-never-heard-about Patterns, get a Title, feed that title into a script, and Voila! The resulting Video won't be very good, but hey! Passing the slop on will sooth my system.

[If I do decide to follow the suggestion made above:
1. spin off an ikyman3-slop channel. I'm not infesting my proper channel with random AI-Written surface-level commentary, even if AI 2 (same model as AI 1) thumbs-up the script.
2. If that's going to be a series, wield the Pen Of Red Ink. A seperate series critiquing the AI-slop, as a counter-example! Get better at staying on-message, and get better at this "Smart AI Use" ]

# Three-Dimensional Sailing

Solar Sails!
From my modicum of googling, it seems as if all current solar sails work are akin to simple Square-rigging IRL sails. 
The type seen on Mediterranean warships from way back in the BCs. The kind that works under the simple "Wind goes west. Catch wind with a sail. Ship goes west" principle. 
The sort of warships that was forced to either go in the direction the wind is blowing or use oar-power.

We have more advanced sailing ships nowadays. Ships with triangle sails. Using Zig-zagging and tacking, one can move a sail-ship from where the wind is blowing to where the wind is blowing from.
I don't know how it works. The total amount of wind caught is less. Allegedly, the Bernoulli principle is what's making the ship move.

Now, SPACE! "Space wind" "solar Sails". This Is sci-fy! I have many places to go! I don't want to rely on the "Solar Wind " happening to blow in the correct direction!
Hence, a Three-dimensional Sailing Ship. Where and how would I place these "Solar Sails" on my space-yacht?

Why am I curious enough to log this down in https://github.com/ikyman/For-Later-Project-Ideas? \
1. Earth, there's gravity, constraining my sailing activity to the surface of the water. In space, I can to move in three dimensions. An extra dimension! All mine!
2. I Dunno, maybe I might get hired at Nasa? Ha! I joke. Remember the hit movie Doctor No? Remember how Dr No, Radiation super-scientist, joined SPECTRE because he got rejected by both the East and the West?
   That movie was set in the 60s! The 60s! When Hiring was much less farcicle than today!
3. 1337 Gaming. I can appreciate a good ship design. Could this Not-so-Novel propulsion spawn a new and cool-looking ship-design? Could the turning speed and speed differentials of the solar-ship be a unique and interesting game feature? Possibly. It'll be a first. That being said, in most Video-Games with water combat, a Sailing ship's mode of power doesn't constrain said ship whatsoever. Sailing ships can in any compass direction free from the quabbles of the none-existant neptune. 

# itchio game: Fe-C Phase Diagram and Martensite.

As a comment in https://github.com/ikyman/MegashooterAndOfWaterWood/issues/10 , I posted this picture:

<img width="831" height="550" alt="image" src="https://github.com/user-attachments/assets/f0f351ed-5bc5-4915-b439-8d1c488330a2" />

Megashooter was a platform & guns game. Makes sense that processing and structure (as well as data and experiments) are ignored. 

What about a videogame that takes another aspect from Materials Science? What about Structure and Processing?

Processing... There's a whole bunch of (mostly AI slop) Medieval Blacksmith Forging games out there. Why not a deep Materials Science-based Medieval Blacksmith Forging game?
I haven't played many Medieval Blacksmith Forging games. I under the hood most of them work by having a singular "How good is the forging" variable, which goes up and down depending on how good the player's strikes and timing is. Aka, abstracting away Structure and properties under a single variable. This would work if the purpose of the Medieval Blacksmith game is to cozy up to the relaxing sounds of banging hammers.

I propose differently: Under the hood, simulate the structure. That structure determines the properties. The properties, as well as the mission requirements (One-use sharp Ninja star vs multiple-use plow vs millions of cheap yet serviceable spears), determine how well a player does.

Wait! I forsee you saying! There are issues incumbent with this game:
1. This is the medieval times. There's no X-rays, no Bragg's law, nothing to tell the user anything about the underlying structure, right? False. Using the power of magic, I can manage to magic up some way to see the structure.
2. The Fe-C phase diagram. It's complicated! There are people who devote their entire life to the Iron-Carbon phase diagram! What's worse, the Iron-Carbon phase diagram only shows end, stable-states. Even if I could programming-magic the Iron-Carbon phase diagram within my game, I still would have an incomplete picture of all the possibilities Iron (and carbon) provides!
3. A by-product of this complexity is this game might trap players into local maximums: Situations were changing any of the (many) variables leads to worse outcomes, but the player is not yet at the best possible outcome!
4. A black-SMITH. Every item would have to be forged. Bang Bang Bang Bang! The crystal grains are kneaded. The end product is tougher now than it was when it came out of the oven. That, and hammering the hard-yet-brittle martensite without is a tall order!
5. How well would a shaped item work at the job? In order to keep up the facade that this is a blacksmith game, I still need banging and shaping. Once the tool/weapon is hammered and shaped, I need to judge the player's work... by running a simulation... Ding-dong diddly darn it! We're back to https://github.com/ikyman/MegashooterAndOfWaterWood/issues/10 ! This time possibly in 3-D! 

To keep this game fresh and interesting, I can't have it merely be a "Learn Fe-C, skrub" game. I'd have to branch out into other metals! 
This provides another problem:
6. I suspect the documentation on the Gold Phase diagram is quite thin. In real life gold is prohibitively expensive. Gold is also soft, and without vampires to fight, without evil wizards, and without the various other monsters, using gold for anything besides wealth, shiny, and circuits is a non-starter. How many institutions would shell out for ingot of gold and then test gold's Strength? Why bother? Steel is stronger, lighter and cheaper than gold! 

That being said... Because this is a game, I can add the "I-made-it-up-ite" to my list of potential metals. "I-made-it-up-ite"'s properties would always be correct, be axiom.

7. Are all swords made out of metal? No! What about the Aztec Obsidian Glass sword? Could it not be possible for a Glass-cast sword to be requested in this fantasy setting? That'll mean branching out into the Mat-Sci field of non-crystalline solids! A field of which I am all but ignorant about the details! 

TL:DR: There's a reason why most people abstract away the structure and most of the properties with a single "Sword quality" float. It's called "Enjoying life"

# Alian Invasion!

This was another Game Idea I had back in high school, one which I only now remembered thanks to the terrors of sword-smithing.
Could the Aztec Empire have survived? In terms of raw numbers, the Spaniards were drastically out-numbered by the Aztecs*. 
On the other hand, Espana era tener los Caballos, los Espadas ferras, los Arma y los Enfermedad.
Spain, dispite it's technological still sometimes lost: See Noche Triste.

Let us instead talk about an alien invasion: Instead of being invaded by a numerically-inferior yet technologically superior foe, a foe with horses and guns, the player is invaded by a numerically-inferior yet technologically superior foe, a foe with tripods and lazers. Remarkably simular

In this game, one plays as the Aztecs, getting invaded by the Spanish. The player starts off with a large reserve of money and men.
During the first few fights, the player receives a terrible K-D ratio. About a half of one's warriors are cut down by all the Spaniard's fancy new gizmos, while the others run away.
Then comes the smallpox, whittling down the player's capacity yet more. Even with these setbacks, all is not lost! Some of the Spanish Equipment can be scavenged and re-engineered**. Your remaining citizens are now both less vulnerable to smallpox, better prepared for round two! If one holds on for long enough, then 

Ditto for the Alian invasion. Except in the alien invasion, it's the aliens who get sick.

*The Aztec Empire is a bad example. By the time of the final Cortez-Aztec showdown, Cortez had north of a hundred thousand native allies. The Aztecs were not popular with their neighbors! Human sacrifice does that! Even if the Aztecs survive through the skin of their teeth, they'd better have more skin on their teeth than the Thlaxcala!

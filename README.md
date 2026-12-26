# The-Lighthouse-IF-GAME-
```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>The Lighthouse at Blackwater Point</title>
    <!-- Load Tailwind CSS for responsive, modern styling -->
    <script src="https://cdn.tailwindcss.com"></script>
    <style>
        /* Custom atmospheric typography and smooth transitions */
        @import url('https://fonts.googleapis.com/css2?family=Cinzel:wght@600;700&family=Inter:wght@300;400;500;600&display=swap');

        body {
            font-family: 'Inter', sans-serif;
            background-color: #0b0f19;
            background-image: radial-gradient(circle at 50% 0%, #1e293b 0%, #0b0f19 75%);
            color: #e2e8f0;
            min-height: 100vh;
        }

        .title-font {
            font-family: 'Cinzel', serif;
        }

        /* Subtle fade-in animation whenever a new page loads */
        @keyframes fadeIn {
            from { opacity: 0; transform: translateY(8px); }
            to { opacity: 1; transform: translateY(0); }
        }

        .fade-in {
            animation: fadeIn 0.45s ease-out forwards;
        }

        /* Thumb-friendly button press effect */
        .choice-btn {
            transition: transform 0.12s ease, background-color 0.2s ease, border-color 0.2s ease;
        }

        .choice-btn:active {
            transform: scale(0.98);
        }
    </style>
</head>
<body class="flex flex-col items-center justify-center p-4 sm:p-6">

    <!-- Main Game Container -->
    <main class="w-full max-w-xl bg-slate-900/90 backdrop-blur-md border border-slate-700/70 rounded-2xl shadow-2xl overflow-hidden flex flex-col">
        
        <!-- Header Bar -->
        <header class="px-5 py-4 bg-slate-950/60 border-b border-slate-800 flex items-center justify-between gap-2">
            <div>
                <h1 class="title-font text-base sm:text-lg font-bold text-amber-400 tracking-wide">
                    Blackwater Lighthouse
                </h1>
                <p id="page-indicator" class="text-xs text-slate-400 uppercase tracking-widest mt-0.5">
                    Prologue
                </p>
            </div>
            <!-- Restart Button -->
            <button id="restart-btn" onclick="goToPage('intro')" class="px-3.5 py-2 rounded-xl text-xs font-semibold bg-slate-800 hover:bg-slate-700 text-slate-200 border border-slate-700 transition active:scale-95">
                Restart
            </button>
        </header>

        <!-- Story Content Area -->
        <section id="story-container" class="p-5 sm:p-7 space-y-5 flex-1">
            <!-- Passage Title -->
            <h2 id="passage-title" class="title-font text-xl sm:text-2xl font-bold text-slate-100 leading-snug">
                Loading...
            </h2>
            
            <!-- Passage Body Text -->
            <div id="passage-text" class="text-slate-300 text-base sm:text-lg leading-relaxed space-y-4">
            </div>

            <!-- Ending Badge (hidden unless on an ending) -->
            <div id="ending-badge" class="hidden pt-2">
                <span class="inline-block px-3 py-1 rounded-full text-xs font-bold uppercase tracking-wider bg-amber-500/20 text-amber-300 border border-amber-500/40">
                    Ending Reached
                </span>
            </div>
        </section>

        <!-- Choices Area -->
        <footer class="p-5 sm:p-6 pt-0 space-y-3" id="choices-container">
            <!-- Big mobile-friendly choice buttons are injected here -->
        </footer>

    </main>

    <!-- Footer Credit -->
    <p class="mt-6 text-xs text-slate-500 text-center">
        Interactive Mystery &bull; Tap a choice to continue
    </p>

    <script>
        /**
         * Complete Story Data
         * Every page from your story is embedded right here so nothing needs to be edited separately.
         */
        const story = {
            intro: {
                indicator: "Prologue • 11:47 P.M.",
                title: "The Lighthouse at Blackwater Point",
                paragraphs: [
                    "The storm had swallowed the moon by the time Detective Arthur Blake reached Blackwater Point. Standing before the abandoned lighthouse, he checked his pocket watch. 11:47 p.m.",
                    "For seventeen years, nobody had entered the lighthouse. Yet three nights ago, the coastal police had received a mysterious distress signal from its top floor.",
                    "Arthur pushed open the enormous wooden door. It groaned loudly, sending echoes through the empty building.",
                    "\"Hello? Anyone here?\" he called. Only the wind answered.",
                    "His flashlight revealed dusty furniture, broken glass, and strange footprints leading towards a spiral staircase. Surprisingly, the footprints were fresh.",
                    "Halfway up, he noticed a small brass key lying beside a photograph of the lighthouse keeper, Edward Morris, standing beside an unknown woman. On its back, someone had written: <em>The light must never shine again.</em>",
                    "Suddenly, a loud metallic bang came from above. Arthur climbed to the lantern room. The enormous lighthouse lamp was moving, even though its power supply had been disconnected years ago. On an old desk lay a half-burnt letter: <em>\"If you are reading this, I have failed. The person responsible is still inside the lighthouse. Trust nobody, especially...\"</em>",
                    "A floorboard creaked behind him. A tall figure stood in the doorway, its face hidden beneath a dark hood.",
                    "\"You're late, Detective,\" the stranger whispered.",
                    "Arthur's radio produced only static. The figure pointed towards the window. Across the black ocean, another lighthouse flashed three times. Then darkness.",
                    "When Arthur turned back, the doorway was empty. On the desk lay a fresh photograph showing Arthur standing inside the lighthouse—taken from behind him. Written beneath it were five terrifying words:",
                    "<strong>YOU WERE NEVER ALONE TONIGHT.</strong>"
                ],
                choices: [
                    { label: "Begin the Investigation (Page 1)", next: "p1" }
                ]
            },
            p1: {
                indicator: "Page 1 of 7",
                title: "The Empty Doorway",
                paragraphs: [
                    "The mysterious stranger has disappeared.",
                    "Arthur examines the photograph again. Suddenly, he hears a faint ticking sound coming from somewhere below.",
                    "At the same time, he notices a small red light blinking behind the lighthouse lamp.",
                    "What should he do?"
                ],
                choices: [
                    { label: "A. Investigate the ticking sound downstairs.", next: "p2" },
                    { label: "B. Examine the blinking red light behind the lamp.", next: "p3" }
                ]
            },
            p2: {
                indicator: "Page 2 of 7",
                title: "The Hidden Room",
                paragraphs: [
                    "Arthur follows the ticking sound down a narrow staircase.",
                    "Behind an old wooden cupboard, he discovers a small hidden room. Inside, there is a dusty radio, several photographs, and a locked metal box.",
                    "One photograph catches his attention. It shows Edward Morris standing with the same hooded stranger. On the back, someone has written:",
                    "<em>The truth is buried beneath the light.</em>",
                    "What should Arthur investigate?"
                ],
                choices: [
                    { label: "A. Try opening the locked metal box using the brass key.", next: "p4" },
                    { label: "B. Examine the old radio and listen for a message.", next: "p5" }
                ]
            },
            p3: {
                indicator: "Page 3 of 7",
                title: "The Blinking Light",
                paragraphs: [
                    "Arthur carefully approaches the lighthouse lamp. Behind it, he discovers a small electronic device with a blinking red light connected to a hidden recording machine.",
                    "He presses its only button. A man's voice fills the room:",
                    "<em>\"Detective Blake, if you can hear this, Edward Morris was never responsible for the disappearance. Look beneath the floor.\"</em>",
                    "Suddenly, the machine switches off. Arthur notices a loose wooden panel near his feet.",
                    "What should he do?"
                ],
                choices: [
                    { label: "A. Open the loose floor panel.", next: "p4" },
                    { label: "B. Search for another recording on the machine.", next: "p5" }
                ]
            },
            p4: {
                indicator: "Page 4 of 7",
                title: "The Secret Under the Floor",
                paragraphs: [
                    "Arthur discovers a narrow compartment beneath the floor containing an old diary, a photograph, and a sealed envelope.",
                    "The diary reveals something shocking: Edward Morris had discovered that someone was secretly using the lighthouse to send coded messages across the ocean.",
                    "The photograph shows the hooded stranger without their disguise. It is <strong>Captain Henry</strong>—the man who reported the original distress signal!",
                    "Suddenly, footsteps approach the room. Arthur has only seconds to react."
                ],
                choices: [
                    { label: "A. Hide the evidence and confront Captain Henry.", next: "p6" },
                    { label: "B. Escape through the maintenance passage with the evidence.", next: "p7" }
                ]
            },
            p5: {
                indicator: "Page 5 of 7",
                title: "The Last Transmission",
                paragraphs: [
                    "Arthur switches on the old radio. Static fills the room. Then a familiar voice speaks:",
                    "<em>\"Detective Blake, this is Edward Morris. If you're hearing this, Captain Henry has returned. Henry has been using the lighthouse to send false distress signals. He wants to frighten everyone away from the coast. But I have hidden the proof.\"</em>",
                    "Suddenly, the radio goes silent. Arthur hears footsteps approaching from the staircase. He realises that Henry must be coming."
                ],
                choices: [
                    { label: "A. Stay and prepare to confront Captain Henry.", next: "p6" },
                    { label: "B. Escape through the maintenance passage with the recording.", next: "p7" }
                ]
            },
            p6: {
                indicator: "Page 6 • Ending 1",
                title: "Ending 1 — The Final Truth",
                isEnding: true,
                paragraphs: [
                    "The door suddenly bursts open. Captain Henry enters, holding a flashlight.",
                    "\"Give me the evidence, Detective!\" he shouts.",
                    "Arthur calmly raises the photograph. \"I already know everything.\"",
                    "Henry attempts to escape, but Arthur blocks the doorway and calls for police assistance using his radio. Minutes later, officers arrive and expose Henry's secret operation.",
                    "But as Arthur leaves the lighthouse, the enormous lamp switches on by itself. Three flashes. Then darkness.",
                    "A new photograph has appeared inside his coat pocket. It shows Captain Henry standing beside another unknown person. Written underneath are the words:",
                    "<strong>HENRY WAS NOT WORKING ALONE.</strong>",
                    "<strong>THE END?</strong>"
                ],
                choices: [
                    { label: "Play Again", next: "intro" }
                ]
            },
            p7: {
                indicator: "Page 7 • Ending 2",
                title: "Ending 2 — The Lighthouse Secret",
                isEnding: true,
                paragraphs: [
                    "Arthur enters the narrow maintenance passage, carefully carrying the evidence and recording with him. After several minutes, he reaches the rocky shore.",
                    "He looks back at the lighthouse. A shadow appears behind its top window. Then the lamp flashes three times.",
                    "Arthur suddenly understands. The three flashes were not a warning. They were a signal.",
                    "He examines the recording one final time. A second voice can be heard faintly in the background:",
                    "<em>\"Henry, the detective has arrived. Begin the next operation.\"</em>",
                    "Across the distant coastline, another lighthouse flashes three times in response. Arthur puts the recording safely away and walks towards the police station. He has solved one mystery—but somewhere across the ocean, another one has just begun.",
                    "<strong>THE END.</strong>"
                ],
                choices: [
                    { label: "Play Again", next: "intro" }
                ]
            }
        };

        /**
         * Renders the selected story page to the screen.
         * @param {string} pageId - The key of the page in the `story` object.
         */
        function goToPage(pageId) {
            const page = story[pageId];
            if (!page) return;

            const container = document.getElementById('story-container');
            const indicatorEl = document.getElementById('page-indicator');
            const titleEl = document.getElementById('passage-title');
            const textEl = document.getElementById('passage-text');
            const endingBadge = document.getElementById('ending-badge');
            const choicesEl = document.getElementById('choices-container');

            // Reset fade animation
            container.classList.remove('fade-in');
            void container.offsetWidth; // trigger reflow
            container.classList.add('fade-in');

            // Update page text and indicator
            indicatorEl.textContent = page.indicator;
            titleEl.textContent = page.title;
            textEl.innerHTML = page.paragraphs.map(p => `<p>${p}</p>`).join('');

            // Show or hide Ending badge
            if (page.isEnding) {
                endingBadge.classList.remove('hidden');
            } else {
                endingBadge.classList.add('hidden');
            }

            // Build big, mobile-friendly choice buttons
            choicesEl.innerHTML = '';
            page.choices.forEach(choice => {
                const btn = document.createElement('button');
                btn.className = 'choice-btn w-full text-left px-5 py-4 rounded-xl bg-amber-500/15 hover:bg-amber-500/25 border border-amber-500/40 text-amber-100 font-medium text-base leading-snug shadow-sm cursor-pointer';
                btn.textContent = choice.label;
                btn.onclick = () => {
                    goToPage(choice.next);
                    window.scrollTo({ top: 0, behavior: 'smooth' });
                };
                choicesEl.appendChild(btn);
            });
        }

        // Start the game once the page loads
        window.onload = function() {
            goToPage('intro');
        };
    </script>
</body>
</html>

```

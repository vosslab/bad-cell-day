# Human guidance

<!-- VENDORED HEADER: START -->
Record the durable guidance Neil Voss states, or approves for preservation here, in his own words:
first person or close paraphrase, one to three lines per bullet. Material he supplies as a source
may inform [DESIGN_DECISIONS.md](DESIGN_DECISIONS.md) once it is settled, and an entry of uncertain
origin belongs there too. Rules: [REPO_STYLE.md](REPO_STYLE.md).
[PROPAGATED HEADER - ENTRIES BELOW ARE YOURS]
<!-- VENDORED HEADER: END -->

- Make durable changes in starter-repo-template; consumer copies are vendored.
- A temporary, easily removable wrapper is acceptable for the Graphify crash.
  Make the edited node count match the expected normalized count.
- I want Bad Cell Day to be a cooperative local-keyboard Canvas game with playful
  readable cartoon visuals; keep the fun ahead of biology content.
- Make the README for gamers: put a large, prominent link to the live GitHub Pages
  game at the top so players can start playing right away.
- I want five tutorial levels before the campaign and 20 levels across six stages,
  with persistent unlock progression and dual-switch bosses at levels 16, 19, and 20.
- I want the villains to do more during play. The proposed weapon system has not
  come to fruition, as far as I can tell; I want to see villain action in the first
  playable level and recurring campaign play, with increasingly clever interactions.
- Gem's short-range bubble gun could float Isp and temporarily paralyze Pac; Cana's
  long-range returning boomerang could knock Pac back and make Isp dizzy. Treat these
  as concrete direction to explore, not settled mechanics.
- Build villain attacks, movement, sabotage, and reactions into readable, meaningful,
  amusing opportunities for interaction across the campaign.
- I want the requested UI migration to use SolidJS. Keep physics and canvas
  independent, use signals for UI state, and clean up component-owned resources.
- Gameplay comes first. I want original, distinct character shapes, and a red/pink
  anatomical tissue setting with cancer imagery and a touch of body horror.
- I love shapes. Start with each character's molecular shape; Isp should be tall and
  skinny, and Pac should be fat and wide.
- I want to see Gem and Cana in level 1 and throughout the game. Gem is purple and
  bearded, with DNA obstacles; Cana is green and clean-shaven, with glucose energy.
- I want a Markdown document about the backstory, characteristics, and personality of our favorite
  villains, Gem and Cana. Describe their weapons and how they decided those weapons suited them.
- I want a one-page Hollywood pitch for a Gem and Cana love story with the tone of Grand Theft
  Auto VI, where they're forced into a life of crime. Use plain language that Hollywood producers
  and scientists can both read easily.
- Bring aspects of my student's thesis proposal into the Gem and Cana pitch.
- Set the heist among ovarian cancer cells and center it on Gem and Cana. Their love runs deep and
  stays unquestioned. Keep the heist central and let bubbles and DNA stay in the background. Drop
  the line that says the film is based on Bad Cell Day.
- Gem and Cana are drugs. Bring their effects on cancer cells into the heist. Keep glucose use
  with the cells.
- Flesh out Gem and Cana as characters in their own right, with their love story at the center of
  the pitch.
- Bring the thesis's expected outcome into the story's conclusion and overall message.
- Use Atkinson for the pitch sheet and use the space on the page to develop the story.
- For the film, make Cana the charismatic female lead and Gem her stoic male partner.
- Use Cana's effect on cancer cell proliferation in the heist. Keep the prose plain for film
  producers with a science background.
- Connect human-world objects in the pitch to cellular counterparts. Use neon-noir imagery and
  sound. Keep the Boss brief and consider the tumor's hive mind as the reveal.
- Put Neon noir in the genre line. Keep the current premise and use plain language in the story.
- Use the space for the story and leave out the separate science section.
- Use Hollywood one-page pitch guidance and write for producers with a science background.
- Update the one-page PDF along with the pitch text and keep its current look.
  Leave more space above each heading than between the heading and its paragraph.
- Level 1 should show Isp using a wall switch, then Pac restoring a powered platform.
  Let the villain story and mechanics grow through the campaign.
- I still feel the characters are a bit small in the actual game. The characters
  are really awesome and cute and should be a feature.
- Keep arrow-key game input from scrolling the page when canvas focus is lost.
- Periodically reassess the game as a whole. Treat queued suggestions as candidates, and consider
  their overlap and value before implementation.
- Give the manager a list of things to accomplish that will take overnight.
- Around 9 p.m., the old level 1 felt decently challenging and old level 2 much easier; level 2
  was just walking while level 1 had jumps. Required movement matters when judging difficulty.
- "What should the Gem and Cana interference play be like? Gem has a short range bubble gun that
  makes Isp float and Pac paralyzed; Cana has long range boomerang that pushes the Pac and spins
  Isp so Isp is dizzy? I dunno some ideas." Treat these as exploration, not fixed requirements.
- When I ask for overnight work, I mean do the work; do not stop at editing the plan.
- There is no master plan; make the game better with fresh, tangible, playable
  cooperative improvements. Treat overnight work as baseline context, not task
  completion or a cap on scope. Clarification and challenges are welcome.
- Do the authorized overnight gameplay work and read the four local game-design books to inform it.
- A fair failure is not automatically a bug. Do not add an automatic catch ledge just because
  Cana's returning boomerang can knock an idle player into a gap.
- Develop a coherent direction for the whole game and make substantial, connected
  improvements. Add genuinely different partner paths while preserving good rooms.
- I want a reusable LLM rubric for assessing the whole campaign across puzzle reasoning,
  cooperation, execution, timing, hazards, novelty, recovery, and clarity; assess puzzle and
  platforming difficulty separately.
- Judge first encounters while accounting for what prior levels taught. Record observable play
  before examining mechanics and intended solutions, to identify hindsight bias.
- Use evidence-backed reasoning steps, Isp and Pac contributions, and common mistakes to
  distinguish interesting challenge from confusion or unreliable controls.
- Use the map to assess level order, identify improvements, and guide campaign expansion.
- Sewers, factory, and garden do not feel cancer- or tumor-related to me; different organs
  make more sense as the world themes.
- Keep the anatomical cancer theme throughout the game, including organic, gross platforms;
  remember the Barnsyverse inspiration.
- Keep difficulty observation PNG captures local and ignored by Git.
- I find it odd when I can disable the villains. They are more fun when they keep attacking;
  a temporary disable can be fun.
- "I was thinking it might be fun if on level3 you could push the villains into the bile/stomach acidpit."
- I was confusing level 3 with level 4; level 4 has the moving platform.
- I expect Gem and Cana to feel physical in play: characters should be able to jump over and push them. I mostly only play the first few rooms, so prioritize making the early encounters work and read clearly.
- Focus on important issues, highest-impact risks, correctness, maintainability, validation, and
  delivery. Keep changes KISS, add configuration only for demonstrated need, and treat permanent
  tests as liabilities. "Who cares, attacks are not permanent."
- Do not fixate on preview interfaces; focus effort on gameplay decisions and the highest-impact
  risks. Use existing tools, including dedicated capture tools, when evidence needs screenshots.
- "The game should be fun and unpredictable."
- Use Luna6 for general implementation and verification subagents. Use Astra for SVG creation
  because lower models are not sufficient for art.
- Keep the preview current: rebuild `dist/` after gameplay changes and restore the preview if it
  stops. Do not repeatedly request permission for these authorized preview tasks.
- I worry that vertical DNA barriers may be overused; consider more moving-platform or scene-navigation
  play. A body map showing cleared and remaining cancer could convey the patient-rescue goal.
  These are ideas to consider, not rigid requirements.
- 2026-10-17: "are you happy with the game now? what would you improve about the game? I am not interested in more tests."
- Use the four local game-design books as practical resources while implementation and playtesting
  continue; I especially want Schell's chapters 13, 14, 16, and 28 to inform the work.
- 2026-10-19: "not sure it is mostly fine, perhaps more about tight jumps between platforms, but
  they are mostly good."
- 2026-10-19: I invoked the prune-tests workflow and authorized removing obsolete temporary work
  and older difficulty-observation folders. Keep the cleanup direct and KISS.
- Keep the completion screen's three-column cartoon direction and bold outlines. Enrich
  healthy tissue with lively color and shading, diseased tissue with mottling and irregular
  growths, and use organic restoration boundaries. Establish lung artwork quality first.
- Make lung recovery obvious at 0/6, 3/6 and 6/6: clearing sites should reveal substantial
  warm, healthy tissue with anatomical detail. Keep the established layout, palette,
  and overall cartoon style.
- Have a color range for healthy tissue and a color range for cancer tissue.
- Cancer should have less pink; pink belongs primarily to healthy tissue.
- Compare the whole body side by side before and after each region's recovery to verify
  that the change is dramatic enough at the size players see.
- The base body itself must recover after each organ, including skin, face and surrounding
  tissue. Preserve the cartoon style; make beginning, midway and fully
  treated states visibly different without indicators. Preserve layout and gameplay.
- Keep the excellent sickly-purple start, but let the skin recover to warm human flesh tones.
  At the end the patient should look like a recovered human, not a purple alien.

- Make all four games playable on mobile while preserving laptop play. For Bad Cell Day,
  support one person controlling both heroes with two independent thumbs; keep the existing
  physics, puzzles, keyboard controls and progress.

- Move completed plans to `docs/archive/`, split long files coherently, and align changelogs with
  `devel/changelog_lib.py`. Browser tests are out of scope for this cleanup; remove more legacy
  content and prune permanent tests by their value.

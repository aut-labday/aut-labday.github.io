# AUT Lab Day 2026

Website: https://aut-labday.github.io/  
Repository: `aut-labday/aut-labday.github.io`

A lightweight bilingual (German default, English toggle) static website for the joint Fraunhofer IPK OE410/OE420 and TU Berlin research day on **Thursday, 10 December 2026**.

## Event information

- Venue: **PWZ3** for talks and plenary sessions; **PWZ1/PWZ2** for posters and monitor presentations; laboratories **071/073** for demonstrations by arrangement. The workshop uses PWZ1/PWZ2.
- 09:15–10:15 departmental meeting; 10:15–10:30 break.
- 10:30–10:45 keynote: **Automatisierung und Robotik im Zeitalter der KI**, Kevin Haninger and Erik Sörqvist.
- 10:45–11:30 research talks I: ProKINext Hub (Iryna Shevchenko and Clara Bersch), KiRoPro (Adam Altenbuchner), STARK (Erik Sörqvist), CausaLINK (Clara Bersch), Digitale Prozesskette zur Inspektion (Moritz Chemnitz).
- 11:30–11:35 transition/setup; 11:35–12:05 poster, screen and demo session I.
- 12:05–13:00 lunch.
- 13:00–13:45 research talks II: TAIGER (Niklas Grambow), SteriBot (Paul Koch), Wann ist der Einsatz von KI bei der industriellen Inspektion sinnvoll? (Ferdinand Waßelewsky).
- 13:45–14:15 invited talk: **(Miss)Erfolgreich – Lektionen aus 13 Jahren Fraunhofer**, Oliver Heimann.
- 14:15–14:30 coffee break and team formation.
- **14:30–16:00: AUT Ideenwerkstatt / AUT Ideas Workshop.** Small mixed groups work on actual research questions, technical challenges or possible applications. They consider potential value, technical feasibility, a possible approach and a useful next step, then share their ideas.
- 16:00–16:05 transition/setup; **16:05–16:35** poster, screen and demo session II, with the quiz and audience voting available in parallel via QR code.
- 16:35–17:00 break / Christmas preparations; **17:00** Christmas celebration in **room 457**.
- Each research talk block lasts 45 minutes. Individual talks have no separately published time slots. The published order can be adjusted as needed.
- Posters remain displayed throughout the day; contributors may present in either or both sessions.

## Contributing

The website retains separate **Studierende / HiWis** and **WiMis / Forschende** tabs with preparation and presentation guidance. The A2 PowerPoint poster template remains available at `assets/Labday_IPK_IWF_Postervorlage_A2_mit_Steckbrief.pptx`.

Registration is closed. The registration section and its form have been removed from the website. Poster submissions and presentation preparation are coordinated directly with the organizer.

## Website maintenance

- The public website is published from `main` at the repository root using GitHub Pages.
- All HTML, CSS and JS are in `index.html`. German content lives in the HTML; English translations are in the `en` object within the inline script. The named talk titles and speakers are shared across both language versions.
- Elements with `data-i18n` should have corresponding English keys.
- The page uses no external JS dependencies, web fonts, cookies or analytics.
- Do not put private attendee information, unpublished research materials or confidential case details on the public website.
- Institutional logos are loaded remotely with text fallbacks; respect their owners' branding requirements.

## Maintenance checks

After editing `index.html`, verify JavaScript syntax, all `data-i18n` keys, the DE/EN toggle, A2 template link, times and room numbers. Avoid adding administrative planning commentary to the public page.

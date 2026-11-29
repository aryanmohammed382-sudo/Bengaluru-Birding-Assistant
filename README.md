# Bengaluru Birding Assistant

A free, static educational birding companion for Bengaluru. It includes the complete 222-species course copied from the existing Beginner-Bird-Course-Bengaluru project, plus practical tools for students and teachers.

## Main features
- Bird identification shortlist based on user-selected habitat, family, colour and visible clues. Suggestions are not automated photo/audio identifications.
- Side-by-side species comparison.
- Links to public Xeno-canto and Macaulay Library audio searches.
- Beginner field guide and ethical birdwatching guidance.
- Bengaluru birding location map searches.
- Local-device sighting form with CSV export. **Submissions are not shared**; a secure backend and moderation workflow would be needed for a school-wide database.
- Local-device birding challenges.
- Printable observation worksheet and teacher lesson outline.
- Full 222-species course in `course.html`, including the original lessons and 2,500-question practice bank.

## Deploy
Enable GitHub Pages for the `main` branch, root folder. The site is static and requires no build step, API key or paid service.

## Course source
The full course page and its supporting `data/species.js` file are preserved from the existing Beginner-Bird-Course-Bengaluru repository. The original course runs independently at `/course.html`.

## Limitations
- The identification assistant is a clue-based shortlist, not a machine-learning classifier.
- Audio and image libraries open external search pages; media rights and availability are determined by their respective providers.
- Sighting submissions and challenge progress use the visitor's browser storage only and are not synchronized between users.
- The map contains suggested public birding locations, not live observations or verified access information.

# Signal — Science Bowl Practice

A small Science Bowl practice site with joinable LAN rooms, team lobbies, a first-buzz lockout, moderator-paced word-by-word question reading, answer reveal, and scoring. The question bank uses the starter questions plus 5,225 toss-ups with extracted paired bonuses and 5,289 released bonus questions from 258 official U.S. Department of Energy High School sample packet PDFs. Toss-up and bonus pairs are matched by packet and question number. Exact and near-identical repeats of the starter questions and repeated packet questions are removed. The PDFs are stored in `packets/high-school/`, with a source manifest at `packets/high-school/manifest.json`. DOE notes that some answers may change over time.

## Answering and scoring

The player who wins the buzz selects a multiple-choice option or types a short answer. The room checks it automatically: correct answers add 4 points; an incorrect answer locks that team out for the toss-up so the other team can try. The moderator can accept or reject the submitted answer with the override button. The room creator or assigned moderator can also play from their team while moderating.

## Answer visibility

Each submitted answer is shown to the whole room. **Reveal answer** displays the key only in the moderator’s browser; **Reveal all** publishes it to the room and unlocks the next question.

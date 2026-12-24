# Signal — Science Bowl Practice

A small Science Bowl practice site with joinable LAN rooms, team lobbies, a first-buzz lockout, moderator-paced word-by-word question reading, answer reveal, and scoring. The question bank uses the starter questions plus 5,225 toss-ups with extracted paired bonuses and 5,289 released bonus questions from 258 official U.S. Department of Energy High School sample packet PDFs. Toss-up and bonus pairs are matched by packet and question number. Exact and near-identical repeats of the starter questions and repeated packet questions are removed. The PDFs are stored in `packets/high-school/`, with a source manifest at `packets/high-school/manifest.json`. DOE notes that some answers may change over time.

## Run it for devices on the same Wi-Fi

If an older copy is already running, stop it with **Control+C** first so the updated server code loads.

1. On the computer hosting the room, open Terminal and enter:

   ```sh
   cd "/Users/jingjingxu/Documents/Codex/2026-12-12/hel/outputs/science-bowl"
   python3 server.py
   ```

2. Leave Terminal running. It prints two addresses. Use the **same Wi-Fi** address (for example, `http://192.168.1.23:8000`) on the other devices. If macOS asks whether Python can accept incoming connections, allow it on your private network.
3. Create a room on the hosting computer, choose the number of toss-ups for that game, and share the five-character room code. Other players open the printed Wi-Fi address and join with that code.
4. The creator is moderator by default. In the lobby, the host can assign moderator to another player. The moderator starts each question at 150 words per minute; a buzz stops the reading. Once a toss-up finishes reading, players have 5 seconds to buzz. A buzzing player gets 3 seconds to answer a multiple-choice toss-up or 7 seconds for a short-answer toss-up. When a team answers a toss-up correctly, it receives the bonus paired with that question. Bonus answers have 20 seconds and are worth 10 points; toss-up answers are worth 4 points.

Rooms live in the server’s memory and are cleared when you stop the server. The host computer and all players need to stay on the same local network.

On each device, tap **Enable audio** once before the moderator starts reading. The browser’s built-in voice reads the question and choices while the shared display reveals them; a buzz stops the voice and reveal. Voice availability depends on the browser/device.


## Answering and scoring

The player who wins the buzz selects a multiple-choice option or types a short answer. The room checks it automatically: correct answers add 4 points; an incorrect answer locks that team out for the toss-up so the other team can try. The moderator can accept or reject the submitted answer with the override button. The room creator or assigned moderator can also play from their team while moderating.

If a player already joined before the reconnect fix, have them leave and rejoin so the server registers their team and player ID. Restarting the server clears the in-memory room; create a fresh room after restarting.

## Answer visibility

Each submitted answer is shown to the whole room. **Reveal answer** displays the key only in the moderator’s browser; **Reveal all** publishes it to the room and unlocks the next question.

## Publish for players on any network

The app can run as a single Docker web service. The included `Dockerfile` and `render.yaml` are ready for a Render deployment. Render needs access to the source code through a connected Git provider (for example, GitHub or GitLab), or through a Docker image registry. GitHub is not required; choose a provider you already use. Once connected, create a Render Blueprint from this folder and deploy. Share the resulting HTTPS URL with players; they can join from any network.

Keep the service to one instance: room and answer state is currently held in server memory. Restarting or redeploying clears active rooms, so ask players to create a new room afterward. The `starter` service plan is configured so the host can keep the app available between practice sessions.

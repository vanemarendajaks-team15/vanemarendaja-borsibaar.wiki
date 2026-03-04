# Goal
Build a live, in-room quiz: one shared screen (e.g. projector) shows questions and rankings, and participants answer on their own devices (phones/tablets). The teacher or host controls when the game moves to the next step.

# Main parts
1. Player experience

Join the game (e.g. via link or game code).
Enter a nickname.
See each question and choose one of several answers (e.g. 4 options).
Get feedback after each question (right/wrong, points).
See rankings (leaderboard) during and at the end of the game.

2. Big-screen / presenter view

Shows the same game flow as players, but on one shared display: “join” instructions → list of players → each question with options → results → leaderboard → game over.
One person (host) has a way to move the game to the next step (e.g. “Next” / “Continue”).
Optional: different layouts (e.g. more focus on question text vs. on a big image).

3. Management / control

During the game: host can advance phases (registration → question 1 → results → leaderboard → question 2 → … → game over). Optional: jump to a specific phase or adjust what’s on screen (e.g. logo, announcement, quiz view).
Before the game (optional for scope): create a quiz (add questions, set correct answers, order). If not in scope, questions can be fixed in data or config.

4. Backend / logic

Game state: current phase (e.g. waiting for players, showing question 1, showing results, showing leaderboard, game over) and current question index.
Players: join with nickname; each answer is stored with “who, which question, which option, when.”
Scoring: e.g. more points for faster correct answers, zero for wrong; totals per player for the leaderboard.
Sync: players and the big screen get the current state (e.g. by polling or real-time updates) so everyone sees the same phase and question.

5. Data you need

Game/session: current phase, current question number, total questions, maybe a join code or link.
Questions: text, answer options, which option is correct, optional image.
Players: game, nickname, total score (and optionally per-answer data for scoring).
Answers: which player chose which option for which question, and when (for scoring and stats).


# What to develop

1. Player app/screen

Join → nickname → see questions → tap answer → see result and score → see leaderboard and game over.

2. Presenter/big-screen view

Same flow as above, but as the “main” display everyone looks at; host can advance with one control (e.g. “Continue”).

3. Host control

At least: “Continue” to go to next phase. Optional: switch view (e.g. logo, announcement, quiz), jump to phase, progress indicator.

4. Server / backend

Manage game state, accept registrations, accept answers, compute scores, serve current state to players and to the big screen. Technology can be chosen later (any language/framework).

5. Optional management

Quiz editor: create games and questions (text, options, correct answer). Can be a simple admin screen or even a config file for a minimal version.


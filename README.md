# Blackjack REST API (C++)
 
A blackjack game served as a REST API, built in C++17 with [Oat++](https://oatpp.io/) by a team of four over two Agile sprints at the University of Lethbridge.
 
Sprint 1 built the game with a model–view–controller structure. Sprint 2 turned it into an HTTP API, so any client (a browser page, `curl`, a test suite) can play.
 
📝 **Write-up:** [Building a Blackjack REST API in C++ with a Team of Four](https://dev.to/japnoorkaurmanku/building-a-blackjack-rest-api-in-c-with-a-team-of-four-p28)
 
## Endpoints
 
The server listens on port `8600`.
 
| Method | Endpoint | What it does |
|---|---|---|
| GET | `/game/start` | Start a new game and deal two cards each |
| GET | `/game/hit` | Player draws a card |
| GET | `/game/stand` | Dealer draws to 17, and the game is decided |
| GET | `/game` | Current game state |
 
Example response from `/game/start`:
 
```json
{
  "playerHand": { "cards": [ { "suit": "CLUB", "rank": "SEVEN" },
                             { "suit": "SPADE", "rank": "TWO" } ] },
  "dealerHand": { "cards": [ { "suit": "DIAMOND", "rank": "QUEEN" },
                             { "suit": "HIDDEN", "rank": "HIDDEN" } ] },
  "playerScore": 9,
  "dealerScore": 0,
  "status": "in_progress"
}
```
 
The dealer's second card stays hidden on the server until the player stands, so a client can't peek at it. `status` is one of `in_progress`, `player_bust`, `player_wins`, `dealer_wins` or `tie`.
 
## Project structure
 
```
src/model/        Card, Deck, Hand, Player, CPU    game rules and state
src/view/         UI                               console view (sprint 1)
src/controller/   Game, GameController, Server     game flow and HTTP endpoints
src/dto/          CardDTO, HandDTO, GameStateDTO   JSON data model
test/             API and game-state tests
RESTClient.html   a simple browser page that plays against the API
```
 
## Running it
 
With Docker:
 
```bash
docker build -f DockerFile -t blackjack .
docker run -p 8600:8600 blackjack
```
 
The Docker build compiles and runs the test suite first, and only builds the server if every test passes.
 
Then open `RESTClient.html` in a browser, or try:
 
```bash
curl http://localhost:8600/game/start
curl http://localhost:8600/game/hit
curl http://localhost:8600/game/stand
```
 
## Team
 
| Area | Who |
|---|---|
| Card, Game, GameController | Jack |
| CPU | Jack, John |
| Deck | Japnoor |
| Hand, UI, Server | Suwinya |
| Player, game-state and endpoint tests | John |
| JSON data model (DTOs) | Jack, Japnoor |
| API tests | Suwinya |
| Makefile | everyone |
 
## Tools
 
C++17 · Oat++ · Google Test · Docker · cpplint · cppcheck
 

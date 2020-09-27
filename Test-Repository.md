# Test Cases / Requirements

### Sanity
| Req # | Requirement |
| ------ | ------ |
| S-1000 | Upon initial page load, a properly set up chessboard is present, a start button and start page instructions are also present. |
| S-1001 | Pressing start button changes instructions to move a piece, button has changed to Concede Game |
| S-1002 | Pressing Concede Game ends game for correct player |
| S-1003 | When asked to select a piece, selecting a good piece, changes the instructions to set a destation to move the piece to. Button now says 'Go Back' |
| S-1004 | When a valid destination is selected, the board is updated with the new move, the button now says 'End Turn' |
| S-1005 | When end turn button is pressed, the chess board is turned around for next player, and instructions reflect moving a piece as in S-1001 |

### Regression
| Req # | Requirement |
| ------ | ----- |
| I51-1  | When attempting a move a piece cannot do, the instruction message informs the play what the piece selected can do, and to make a valid move or choose another piece. |
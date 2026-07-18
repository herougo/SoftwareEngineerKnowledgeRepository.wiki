## Original Code

```C++
#include "controller.h"
#include "chessgame.h"
#include "textdisplay.h"
#include "graphicdisplay.h"
#include <iostream>
#include <fstream>
#include <string>
#include "declaration.h"
using namespace std;

// ctor, set everything to NULL
Controller::Controller() {
	td = new TextDisplay();  gd= NULL;
	gaming = false; file = false; filename = ""; whose_move = "white";
	white_win = 0; black_win = 0; graph_activate = false;
	game = new ChessGame;
	game->setNotification(this);
}

// dtor, delete the heap usage
void Controller::clear() {
	delete td;   delete gd;
	delete game;
}

// dtor, delete the heap usage
Controller::~Controller() {
	clear();
}

// Initial the game from standard input
void Controller::init(std::istream & in) {
	string cmd,chess,cor;
	while (true) {
		if (!(in>>cmd)) {
			cout << "Done setup" << endl;
			break;
		}
		if (cmd == "done") {
			if (!(game->isValidBoard(true))) {
				cout << "This is not a valid board." << endl;
				continue;
			}
			else {
				cout << "Done setup" << endl;
				break;
			}
		}
		// Begin initialization based on chess,x,y
		if (cmd == "+") {
			if ((!(in>>chess)) || (!(in>>cor))) {
				break;
			}
			if (chess.length() == 0 || cor.length() <= 1) {
				cerr << "Invalid arguments for + command" << endl;
				continue;
			}
			char piece = chess[0];
			char x = cor[0];
			char y = cor[1];
			if ((piece >= 'A') && (piece <= 'Z')) {
				game->setSquare(8-(y-48), x-97, piece, const_white);
			}
			else {
				game->setSquare(8-(y-48), x-97, piece-32, const_black);
			}
		}
		else if (cmd == "-") {
			if (!(in >> cor)) {
				break;
			}
			if (cor.length() <= 1) {
				cerr << "Invalid arguments for - command" << endl;
				continue;
			}
			char x = cor[0];
			char y = cor[1];
			
			game->setSquare(8-(y-48), x-97, ' ', const_white);
		}
		else if (cmd == "=") {
			if (!(in >> chess)) {
				break;
			}
			if (chess == "black") {
				whose_move = chess;
				game->setTurn(const_black);
			}
			else if (chess == "white") {
				whose_move = chess;
				game->setTurn(const_white);
			}
			else {
				cerr << "Unrecognized player received! Setup-colout failed!" << endl;
			}
		}
		else {
			cerr << "Unrecognized command received! Setup failed!" << endl;
		}
		td->print();
	}
}

// Initial the game based on input file
void Controller::fileInit(string filename) {
	fstream file(filename.c_str());
	if (!file.good()) {
		cerr << "File does not exists or unreadable! Initialization failed!" << endl;
		return;
	}
	string temp;
	for (int i=0; i < const_chess_board_length; i++) {
		getline(file, temp);
		for (int j=0; j<8; ++j) {
			if (temp[j] == '_') {
				game->setSquare(i,j, ' ', const_white);
			}
			else {
				if ((temp[j] >= 'a') && (temp[j] <= 'z')) {
					game->setSquare(i,j, temp[j]-32, const_black);
				}
				else {
					game->setSquare(i,j, temp[j], const_white);
				}
			}
		}
	}
	getline(file, temp);
	if (temp[0] == 'W') {
		whose_move = "white";
		game->setTurn(const_white);
	}
	else if (temp[0] == 'B') {
		whose_move = "black";
		game->setTurn(const_black);
	}
	else {
		cerr << "Unrecognized player input!" << endl;
	}
	td->print();
}

// Start the game, begins to read input
void Controller::play() {
	cout << "Please type command!" << endl;
	if (file == true) {
		fileInit(filename);
		file = false;
	}
	string cmd;
	while (cin >> cmd) {
		if (cmd == "setup") {
			if (gaming == true) {
				cerr << "Game is ongoing, cannot setup!" << endl;
			}
			else {
				
				init(cin);
			}
		}
		else if (cmd == "setup_normal") {
			game->setNormalBoard();
			td->print();
		}
		else if (cmd == "game") {
			gaming = true;
			string black;
			string white;
			cin >> white;
			cin >> black;
			bool valid = true;
			if (file == true) {
				valid = (game->isValidBoard(false));
				file = false;
			}
			else {
				valid = (game->isValidBoard(true));
			}
			if (!valid) {
				cout << "Invalid starting board! Continue setup!" << endl;
				continue;
			}
			
			Player* white_player;
			Player* black_player;
			if (white == "human") {
				white_player = game->createPlayer(true, const_white, 0);
			}
			else {
				white_player = game->createPlayer(false, const_white, white[8]);
			}
			if (black == "human") {
				black_player = game->createPlayer(true, const_black, 0);
			}
			else {
				black_player = game->createPlayer(false, const_white, black[8]);
			}
			
			if (!game->startGame(white_player, black_player)) {
				cerr << "This is not a valid board. A game cannot be started." << endl;
				continue;
			}
			gaming = true;
			
			while ((!cin.fail()) && game->getGameState() == "in game") {
				if (graph_activate) {
					gd->printMessage("in game");
				}
				if (game->inCheck()) {
					cout << "In check!" << endl;
					if (graph_activate) {
						gd->printMessage("In Check!");
					}
				}
				game->chooseAndMakeMove();
				// Need ChessGame to call notify in Controller!
				td->print();
				nextPlay();
			}
			nextPlay();
			
			if (game->getGameState() == "checkmate") {
				if (graph_activate) {
					gd->printMessage("Checkmate! " + whose_move + " wins!");
				}
				
				cout << "Checkmate! " << whose_move << " wins!" << endl;
				if (whose_move == "white") {
					++white_win;
				}
				else {
					++black_win;
				}
			}
			else if (game->getGameState() == "resign") {
				nextPlay();
				if (graph_activate) {
					gd->printMessage(whose_move+" wins!");
				}
				
				cout << whose_move << " wins!" << endl;
				if (whose_move == "white") {
					++white_win;
				}
				else {
					++black_win;
				}
			}
			else if (game->getGameState() == "stalemate") {
				white_win += 0.5;
				black_win += 0.5;
				if (graph_activate) {
					gd->printMessage("Stalemate!");
				}
				cout << "Stalemate!" << endl;
			}
			else if (game->getGameState() == const_draw_state) {
				white_win += 0.5;
				black_win += 0.5;
				if (graph_activate) {
					gd->printMessage("Stalemate!");
				}
				cout << "Stalemate!" << endl;
			}
			
			gaming = false;
			
			delete game;
			delete td;
			delete gd;
			
			td = new TextDisplay;
			if (graph_activate) {
				gd = new GraphicDisplay;
			}
			game = new ChessGame;
			game->setNotification(this);
		}
		else {
			cerr << "Unrecognized command input!" << endl;
		}
	} // while
	cout << "Final Score:" << endl;
	cout << "White: " << white_win << endl;
	cout << "Black: " << black_win << endl;
}

// See controller.h for documentation
void Controller::nextPlay() {
	if (whose_move == "black") {
		whose_move = "white";
	}
	else if (whose_move == "white") {
		whose_move = "black";
	}
}

// See controller.h for documentation
void Controller::notify(int row, int column, char square, char colour) {
	char board_piece = square;
	
	if (colour == const_white) {
		td->notify(row, column, board_piece);
		if (graph_activate) {
			gd->notify(column+97, 8-row, board_piece);
		}
	}
	else if (colour == const_black) {
		if (square != ' ') { board_piece += 'a' - 'A'; }
		
		td->notify(row, column, board_piece);
		if (graph_activate) {
			gd->notify(column+97, 8-row, board_piece);
		}
	}
	else {
		cerr << "Colour undefined! Notify failed!" << endl;
		return;
	}
}
```

Criticisms

- some of the functions are way too long (e.g. play)
- `gaming` seems to be useless

## Refactored Code

- broke up massive init function into handleInitCommand, which calls one of handleInitDoneCommand, handleInitRemovePieceCommand, etc
- broke up massive play function to call
  - handlePlayCommand, which routes calls one of handlePlaySetupCommand, handlePlaySetupNormalCommand, handlePlayGameCommand
    - handlePlayGameCommand calls
      - runGame calls
        - checkAndHandleGameEnd calls
          - handleCheckmate, handleResign, etc
      - allocateHeapObjects
      - deallocateHeapObjects

```C++
Player* createPlayer(std::string player_type, char colour);

class Controller : public GameNotification {
  View *td;
  ChessGame * game;
  double white_win;
  double black_win;
  bool gaming;

  void init(std::istream & in);
  void fileInit(std::string file);
  void allocateHeapObjects();
  void deallocateHeapObjects();
  void switchWhoseMove();

  // handle init commands
  void handleInitCommand(std::string cmd);
  void handleInitDoneCommand();
  // ...

  // handle game commands
  void handlePlayCommand(std::string cmd);
  void handlePlaySetupCommand();
  // ...

  void runGame();
  
  // handle end of the game
  void checkAndHandleGameEnd();
  void handleCheckmate();
  // ...

public:
  View *gd;
  bool graph_activate;
  std::string whose_move;
  std::string filename;

  Controller();
  ~Controller();
  void play();
  void notify(int row, int column, char square, char colour);
	
};


void Controller::init(...) {
  while (true) {
    if (!(in>>cmd)) {
      cout << "Done setup" << endl;
      break;
    }
    bool should_break = handleInitCommand(cmd);
    if (should_break) {
      break;
    }
  }
}

bool Controller::handleInitCommand(...) {
  // simply routes command to appropriate handler
  // replace any breaks and continues with return true
  if (cmd == "done") {
    return handleInitDoneCommand();
  } else if (cmd == "-") {
     ...
  }
  ...
}

void Controller::play() {
  cout << "Please type command!" << endl;
  if (file == true) {
    fileInit(filename);
    file = false;
  }
  string cmd;

  while (cin >> cmd) {
    bool should_break = handlePlayCommand(cmd);
    if (should_break) {
      break;
    }
  }
}

bool Controller::handlePlayCommand(string cmd) {
  // simply routes command to appropriate handler
  // replace any breaks and continues with return true
  if (cmd == "setup") {
    return handlePlaySetupCommand(cmd);
  } else if (cmd == "setup_normal") {
     ...
  }
  ...
}

bool Controller::handlePlayGameCommand() {
  // REMOVED: gaming = true;
  string black;
  string white;
  cin >> white;
  cin >> black;

  bool valid = game->isValidBoard(!file);  // file should be false always anyways (because of the top of the play method)
  file = false;
  if (!valid) {
    cout << "Invalid starting board! Continue setup!" << endl;
    return true;
  }

  runGame();
  
  deallocateHeapObjects();  // (delete game; delete td; delete gd;)
  allocateHeapObjects();

  return false;
}

void Controller::runGame() {
  // should be the only method which modifies gaming field
  // assume the game is valid when this is run
  gaming = true;

  Player* white_player = createPlayer(white, const_white);
  Player* black_player = createPlayer(black, const_black);

  // Original implementation of game->startGame returned a bool, which is always true. Weird.
  game->startGame(white_player, black_player);

  // main game loop
  while ((!cin.fail()) && game->getGameState() == "in game") {
    if (graph_activate) {
      gd->printMessage("in game");
    }
    if (game->inCheck()) {
      cout << "In check!" << endl;
      if (graph_activate) {
        gd->printMessage("In Check!");
      }
    }
    game->chooseAndMakeMove();
    // Need ChessGame to call notify in Controller!
    td->print();
    switchWhoseMove();
  }
  switchWhoseMove(); // undo last switchWhoseMove();

  checkAndHandleGameEnd();

  gaming = false;
}

void Controller::checkAndHandleGameEnd() {
  if (game->getGameState() == "checkmate") {
    handleCheckmate();
  } else if (game->getGameState() == "resign") {
    handleResign();
  } else if (game->getGameState() == "stalemate") {
    handleStalemate();
  } else if (game->getGameState() == const_draw_state) {
    handleDraw();
  }
}

void Controller::allocateHeapObjects() {
  // (should also be called in the ctor)
  td = new TextDisplay;
  if (graph_activate) {
    gd = new GraphicDisplay;
  }
  game = new ChessGame;
  game->setNotification(this);
}
```
Further Considerations (February 22, 2026)

1) Consider event-based triggering of UI updates (i.e. event handlers)
2) Maybe use an "ActionGetter" class (currently Human player class uses cin and cout)?

Note: these might be overengineering it.

Further Considerations (July 18, 2026)

3) ChessGame should not have public methods like setSquare, it should have a simple interface like (loadGameConfig, etc).
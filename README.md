# Mini-game-project-cpp
#include <iostream>
#include <limits>

using namespace std;

char board[3][3];
char currentMarker;
int currentPlayer;

void initializeBoard() {
    int counter = 1;
    for (int i = 0; i < 3; i++) {
        for (int j = 0; j < 3; j++) {
            board[i][j] = '0' + counter;
            counter++;
        }
    }
    currentPlayer = 1;
    currentMarker = 'X';
}

void drawBoard() {
    cout << "\n";
    cout << "     |     |     \n";
    cout << "  " << board[0][0] << "  |  " << board[0][1] << "  |  " << board[0][2] << "  \n";
    cout << "_____|_____|_____\n";
    cout << "     |     |     \n";
    cout << "  " << board[1][0] << "  |  " << board[1][1] << "  |  " << board[1][2] << "  \n";
    cout << "_____|_____|_____\n";
    cout << "     |     |     \n";
    cout << "  " << board[2][0] << "  |  " << board[2][1] << "  |  " << board[2][2] << "  \n";
    cout << "     |     |     \n";
    cout << "\n";
}

bool placeMarker(int slot) {
    int row = (slot - 1) / 3;
    int col = (slot - 1) % 3;

    if (slot < 1 || slot > 9 || board[row][col] == 'X' || board[row][col] == 'O') {
        return false;
    }

    board[row][col] = currentMarker;
    return true;
}

int checkWinner() {
    for (int i = 0; i < 3; i++) {
        if (board[i][0] == board[i][1] && board[i][1] == board[i][2]) return currentPlayer;
        if (board[0][i] == board[1][i] && board[1][i] == board[2][i]) return currentPlayer;
    }

    if (board[0][0] == board[1][1] && board[1][1] == board[2][2]) return currentPlayer;
    if (board[0][2] == board[1][1] && board[1][1] == board[2][0]) return currentPlayer;

    return 0;
}

void switchPlayer() {
    if (currentPlayer == 1) {
        currentPlayer = 2;
        currentMarker = 'O';
    } else {
        currentPlayer = 1;
        currentMarker = 'X';
    }
}

void clearInputBuffer() {
    cin.clear();
    cin.ignore(numeric_limits<streamsize>::max(), '\n');
}

void playGame() {
    initializeBoard();
    int playerWon = 0;
    int slot;

    cout << "=========================================\n";
    cout << "          TIC-TAC-TOE MINI GAME          \n";
    cout << "=========================================\n";

    for (int turn = 0; turn < 9; turn++) {
        drawBoard();
        cout << "Player " << currentPlayer << "'s Turn (" << currentMarker << "). Enter slot (1-9): ";
        
        while (!(cin >> slot) || !placeMarker(slot)) {
            cout << "Slot occupied or invalid entry! Choose another slot (1-9): ";
            clearInputBuffer();
        }

        playerWon = checkWinner();
        if (playerWon != 0) {
            drawBoard();
            cout << "Congratulations! Player " << playerWon << " wins this game!\n";
            return;
        }

        switchPlayer();
    }

    drawBoard();
    cout << "It's a tie game!\n";
}

int main() {
    char replayChoice;
    do {
        playGame();
        cout << "\nWould you like to play again? (y/n): ";
        cin >> replayChoice;
        clearInputBuffer();
    } while (replayChoice == 'y' || replayChoice == 'Y');

    cout << "\nThank you for playing! Goodbye.\n";
    return 0;
}
